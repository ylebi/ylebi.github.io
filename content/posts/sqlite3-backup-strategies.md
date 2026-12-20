+++
title = "How to Back Up SQLite and Test a Restore"
date = "2026-04-06"
lastmod = "2026-12-17"
description = "Make a SQLite snapshot with .backup, restore it in a temporary directory, and catch a stale backup that passes an integrity check."
summary = "Both SQLite backups pass the integrity check. Only one shows that job 42 finished."
image = "sqlite3-backup-strategies.webp"
imageAlt = "A database connected to a row of servers"
tags = ["sqlite", "devops", "backup", "shell", "databases"]
categories = ["Development"]
+++

**Correction.** If you copied `restore-db.sh` from the original version of this post, stop using it. A truncated gzip archive can pass the script's file-existence check and leave you with a zero-byte database.

The problem is the `>` in the restore command. The script redirected `gunzip` output straight into the working database. By default, [Bash opens and truncates the destination](https://www.gnu.org/software/bash/manual/html_node/Redirections.html#Redirecting-Output) before `gunzip` even starts. By the time `set -e` stops the script, the damage is done.

The old verification command could print `OK` for gzipped plain text. Piping the decompressed bytes into `sqlite3 :memory: ".dump"` asks the [SQLite shell](https://sqlite.org/cli.html#special_commands_dot_commands_) to dump a separate in-memory database. It never checks the file you meant to restore.

And if you copied the cleanup step, remove it. Leave the `-wal` and `-shm` files alone. The [write-ahead log](https://sqlite.org/wal.html#the_wal_file) can hold committed changes that haven't made it into the main database file yet. That's also why copying just the `.db` file from a running application can lose data.

## Which backup would you restore?

Say you run a job queue. A worker finished job 42 at 10:15. You have backups from 10:00 and 10:30. Both decompress cleanly, both pass SQLite's integrity check, and both contain exactly one row.

Restore the 10:00 backup and job 42 is back in the queue.

Let's reproduce that with a disposable database. The `sqlite3` shell's `.backup` command uses SQLite's [Online Backup API](https://sqlite.org/backup.html) to take a consistent snapshot. Take one while the job is queued, update the row, then take another. Keep the first ten bytes of the second archive to simulate a broken download.

Save this as `restore-drill.sh` and run `bash restore-drill.sh` with `sqlite3` and `gzip` installed. The script creates a temporary directory, restores each archive into its own subdirectory and removes the temporary files on exit.

```bash {linenos=false}
#!/usr/bin/env bash
set -eu

work=$(mktemp -d)
trap 'rm -rf -- "$work"' EXIT
cd "$work"

sql() {
  sqlite3 -batch -bail -init /dev/null -noheader -list "$@"
}

sql jobs.db "CREATE TABLE jobs (id INTEGER PRIMARY KEY, state TEXT);
             INSERT INTO jobs VALUES (42, 'queued');"
sql -readonly jobs.db ".backup earlier.db"
gzip -c earlier.db > earlier.db.gz

sql jobs.db "UPDATE jobs SET state = 'done' WHERE id = 42;"
sql -readonly jobs.db ".backup later.db"
gzip -c later.db > later.db.gz
head -c 10 later.db.gz > broken.db.gz

check_restore() {
  local name=$1 copy integrity state
  mkdir "$name" || return 1
  copy="$name/jobs.db"

  gzip -dc "$name.db.gz" > "$copy" || return 2
  [[ -s "$copy" ]] || return 1

  integrity=$(sql "$copy" 'PRAGMA integrity_check;') || return 1
  [[ "$integrity" == ok ]] || return 1

  state=$(sql "$copy" 'SELECT state FROM jobs WHERE id = 42;') || return 1
  printf '%s  integrity=%s  job 42=%s\n' "$name" "$integrity" "$state"
  if [[ "$state" == queued ]]; then return 3; fi
  [[ "$state" == done ]]
}

before=$(cksum jobs.db)
check_restore later

# The earlier snapshot must still show the job as queued.
status=0
check_restore earlier || status=$?
[[ $status == 3 ]] || exit 1

# The truncated archive must fail during decompression.
status=0
check_restore broken || status=$?
[[ $status == 2 ]] || exit 1

after=$(cksum jobs.db)
[[ "$before" == "$after" ]] || exit 1
echo "Drill passed. Source checksum unchanged."
```

The drill only passes if all three archives behave as expected.

- `later.db.gz` passes the integrity check and job 42 is `done`.
- `earlier.db.gz` also passes the integrity check. The script rejects it because job 42 is still `queued`.
- `broken.db.gz` triggers a `gzip` error. The script skips the SQLite checks for this file.

Look for `Drill passed. Source checksum unchanged.` at the end. If the earlier backup fails to open, for example, the script stops. It has to read `queued` from that row to pass the test.

## What the checks tell you

Even if the output looks complete, check the [exit status of `gzip`](https://www.gnu.org/software/gzip/manual/html_node/Invoking-gzip.html). In a separate test with Apple gzip 487.40.2, cutting one byte off the end of the archive left all 8,192 bytes of the database intact after decompression. `gzip` still exited with status 1.

The script also rejects an empty file. SQLite can return `ok` for a zero-byte database. [`PRAGMA integrity_check`](https://sqlite.org/pragma.html#pragma_integrity_check) checks the structure of the database and its indexes. Read the result and require `ok`. If your schema uses foreign keys, also run [`PRAGMA foreign_key_check`](https://sqlite.org/pragma.html#pragma_foreign_key_check) on the restored copy and require the query to succeed and return zero rows.

SQLite has no way to know that the worker finished job 42. You have to supply that part of the test.

## Pick a write you can confirm independently

Say your worker logs a job ID **after** it commits the update. Find a completion in that log from before the snapshot started, then query the job in the restored copy. Pick a job that finished five minutes after the backup and you'll reject a perfectly good snapshot.

For a real drill, fetch the archive from wherever you store your backups. Keep the original database and its companion files together. Decompress into a fresh directory and run the checks there. The script above deletes its test files on exit, so keep your recovery copy outside the drill.

One row tells you whether that particular change survived. Before you let a worker anywhere near the restored database, compare the pending jobs with the completion log. If job 42 charged a customer, you don't want to run it twice.
