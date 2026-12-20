+++
title = "How to Keep Unsaved Neovim Edits When OpenCode Changes a File"
date = "2026-04-13"
lastmod = "2026-12-19"
summary = "Neovim shows W12. Your edit is in the buffer and OpenCode’s edit is on disk. Keep both."
description = "Recover from Neovim’s W12 warning. Save your unsaved buffer separately, compare it with OpenCode’s changes and merge one line without losing the next."
image = "opencode-with-neovim.webp"
imageAlt = "Code in an editor pane beside a conversation with a coding agent."
tags = [
  "opencode",
  "neovim",
  "ai",
  "developer-tools",
  "productivity",
]
categories = [
  "Development",
]
+++

**Updated December 19, 2026.** With `autoread` enabled, Neovim [automatically reloads a file](https://neovim.io/doc/user/editing/#timestamp) when it detects a change on disk and the buffer has no unsaved edits. If both versions have changed, you need to resolve the conflict.

If you're looking at [W12](https://neovim.io/doc/user/message/#W12) right now, choose **OK** to keep your unsaved text in Neovim. Both “Load” choices replace it with the file on disk. If you're already at a prompt asking whether to overwrite the changed file, answer `n`.

Pause OpenCode and any autosave or formatting tools. Copy the file on disk to a fresh, private location from another terminal. In Neovim, use [`:saveas`](https://neovim.io/doc/user/editing/#%3Asaveas) with a different, unused filename to save the buffer. This changes the name of the file you're editing. Verify both copies before you continue. A second `:checktime` can be quiet even while the two versions still disagree.

## Two edits, one file

I keep Neovim in the top pane of iTerm2 and OpenCode in a smaller pane below it. I can see the commands and [permission prompts](/posts/opencode-guardrails-permissions/). What I can't see in a terminal `git diff` is the line I've typed in Neovim and haven't saved.

Say you're changing the retry count in a client config. You've asked OpenCode to increase the timeout. You want both changes.

Open Bash in two panes. The bottom shell will stand in for OpenCode so you can control exactly when the file changes. This exercise ran on macOS with Neovim 0.11.6 and 0.13.0.

In the **bottom pane**, create a temporary directory and a two-line config.

```bash {linenos=false}
lab=$(mktemp -d) &&
  printf 'retries=2\ntimeout_ms=5\n' > "$lab/client.conf" &&
  printf 'cd %q && nvim --clean client.conf\n' "$lab"
```

Run the command it prints in the **top pane**. If it didn't print a command, stop here. Keep the bottom shell open for the rest of the exercise.

In Neovim, press Esc, type `:set autoread` and press Enter. Leave the buffer untouched. In the bottom pane, change the timeout.

```bash {linenos=false}
printf 'retries=2\ntimeout_ms=50\n' > "${lab:?}/client.conf"
```

Run `:checktime` in Neovim. You should see `timeout_ms=50`. Neovim 0.13.0 [watches the filesystem](https://github.com/neovim/neovim/blob/v0.13.0/runtime/doc/news.txt#L279-L280), so you may see the new value before you type anything.

## Leave one change unsaved

In Neovim, change the retry count on line one. Don't save.

```vim {linenos=false}
:1s/retries=2/retries=4/
```

In the bottom pane, increase the timeout again and keep a copy of the disk version.

```bash {linenos=false}
printf 'retries=2\ntimeout_ms=500\n' > "${lab:?}/client.conf" &&
  cp "$lab/client.conf" "$lab/disk.conf"
```

If W12 hasn't appeared yet, run `:checktime`. Choose **OK**. Check that Neovim still shows `retries=4` and `timeout_ms=50`. On disk, the retry count is still 2 and the timeout is 500.

## Take just the first line

Run these commands one at a time in Neovim. Stop if a command fails or asks to overwrite a file.

1. `:saveas mine.conf` saves your version. You're now editing `mine.conf`.
2. [`:vertical diffsplit client.conf`](https://neovim.io/doc/user/diff/#%3Adiffsplit) opens the file from disk alongside your copy.
3. `:file` tells you which file you're about to change. Check that the active window is `client.conf` and shows `retries=2` and `timeout_ms=500`.

Both lines differ. With the cursor on line one, a plain [`:diffget`](https://neovim.io/doc/user/diff/#%3Adiffget) took **both lines** from `mine.conf` in this example. The retry count looked right, but the timeout went back to 50.

Give the command a range of one line instead.

```vim {linenos=false}
:1diffget
```

Look for `retries=4` and `timeout_ms=500` together in `client.conf`. If both are there, run `:write`.

In the bottom pane, check the entire saved file against the expected result.

```bash {linenos=false}
printf 'retries=4\ntimeout_ms=500\n' | diff -u - "${lab:?}/client.conf" &&
  printf 'Both edits survived.\n'
```

If the comparison fails, you still have `mine.conf` and `disk.conf` in the temporary directory.

The one-line range works here because the same two settings occupy the same two lines in both files. On a real patch, inspect the whole diff. If both edits change the same setting, or one side deletes a block the other side edits, combine them by hand. Run the test that exercises that behavior before giving OpenCode another turn.
