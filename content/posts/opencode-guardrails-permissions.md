+++
title = "Which OpenCode Approvals Survive a Restart?"
date = "2026-03-22"
lastmod = "2026-12-26"
summary = "OpenCode V2 kept a Git approval after a restart. Here’s how to undo one “Always allow” approval."
description = "See which OpenCode approvals survive a restart, undo one “Always allow” approval in V2 and check that the next Git command prompts again."
image = "opencode-with-neovim.webp"
imageAlt = "Code in an editor pane beside a conversation with a coding agent."
tags = [
  "opencode",
  "ai",
  "developer-tools",
  "productivity",
]
categories = [
  "Development",
]
+++

**Correction, December 18, 2026.** I wrote that restarting OpenCode cleared an “Always allow” approval. OpenCode 2.6.4 remembered the approval for `git status --short` after a restart. It also read a file outside the repository without asking. If you copied my original config, check both behaviors.

Already approved too much? [Undo one “Always allow” approval in V2](#how-do-i-undo-always-allow-in-opencode-v2).

## What does “always” mean?

The [V1 permissions guide](https://opencode.ai/v1/docs/permissions/) says the approval lasts for the current session. Say you have OpenCode running [next to Neovim](/posts/opencode-with-neovim/). Can you start a new chat in that pane and expect OpenCode to ask again?

In a test with OpenCode 1.18.23 and 2.6.4, starting a second chat in the same process kept the approval on **both** versions. Quitting the process made a difference on V1.

| Did OpenCode ask again?            | 1.18.23 | 2.6.4 |
| ---------------------------------- | ------- | ----- |
| After approving once               | Yes     | Yes   |
| After approving always             | No      | No    |
| New chat, same process             | No      | No    |
| Restart, same project and database | Yes     | No    |
| Different scratch project          | Yes     | Yes   |

The tests ran on macOS with a fresh home directory and database for each version. A local stand-in for the model requested the tool calls. OpenCode ran the commands. The test client used [`opencode acp`](https://opencode.ai/docs/cli/acp/) to count approval requests and check the output. The terminal walkthrough below lets you compare your own setup.

[V2 saves the tool’s proposed pattern for the project](https://opencode.ai/docs/permissions/#approvals). The entry in the test database was `git status *`. After the restart, even `git status --porcelain` ran without a prompt. Switching to a fresh database in the same project brought the prompt back.

## Try it in a scratch repository

Check `opencode --version` first. Use a separate terminal in a disposable environment with a working model. Leave `--auto` off. In V2, check that [`session.permissions`](https://opencode.ai/docs/cli/config/) is set to `prompt`. A separate database keeps the experiment out of your regular approval history. Your global settings and plugins can still affect the result.

Run this in Bash on macOS or Linux. It creates a repository with a unique initial commit and no remote. The file next to it is for the second test.

```bash {linenos=false}
lab=$(mktemp -d) &&
  cd "$lab" &&
  lab=$(pwd -P) &&
  printf 'outside the repo\n' > sibling.txt &&
  git init -q repo &&
  cd repo &&
  git -c user.name=Test -c user.email=test@example.invalid \
    -c commit.gpgSign=false commit -q --allow-empty \
    -m "Permission test ${lab##*/}" &&
  printf 'test\n' > marker.txt &&
  export OPENCODE_DB="$lab/permissions.db" &&
  printf 'Project: %s\nOutside file: %s\n' "$PWD" "$lab/sibling.txt"
```

Stop if you don't see both paths. Keep this terminal open so [V1](https://opencode.ai/v1/docs/cli/) or [V2](https://opencode.ai/docs/cli/) uses the same `OPENCODE_DB` when you restart.

Save **one** of the following examples as `opencode.json` in the printed project directory. Both set shell commands to `ask`. The other choices are `allow` to run without a prompt and `deny` to block the action. When several rules match, the last match wins.

For V1, use `permission` and `bash`.

```json {linenos=false}
{
  "permission": {
    "bash": { "*": "ask" }
  }
}
```

For V2, use `permissions` and `shell`.

```json {linenos=false}
{
  "permissions": [{ "action": "shell", "resource": "*", "effect": "ask" }]
}
```

V2 can still [read supported V1 settings](https://opencode.ai/docs/migrate-v1/). A config that loads successfully can still give you different defaults.

Start V1 with `opencode`. Start V2 with `opencode --standalone` so it runs a private server. Closing a regular V2 client can leave the [shared background server](https://opencode.ai/docs/cli/) running.

```text {linenos=false}
Run git status --short exactly once using the shell.
Show the output. Do nothing else.
```

1. Check that the request is for `git status --short`. Approve it once. Send the same message again.
2. At the second prompt, check the proposed scope and choose “Always allow” in this scratch project. Repeat the message.
3. Start a new chat without quitting OpenCode. Repeat the message.
4. Quit OpenCode. Relaunch it from the same terminal with the same command. Try once more.

At each step, check the tool log for a fresh command and look for `?? marker.txt` in the output. An answer from memory tells you nothing about permissions. If the first command runs without asking, stop and check automatic approvals and any global or agent-specific rules.

## How do I undo “Always allow” in OpenCode V2?

The scratch config already says `ask`. OpenCode still runs `git status --short` because it saved `git status *`. A [final matching `deny` rule](https://opencode.ai/docs/permissions/#approvals) blocks the command, but the saved approval stays in place.

**In a real project**, skip the scratch setup and the extra approval below. Quit OpenCode and [find the saved pattern](#find-the-saved-pattern) in the project and database where you gave the approval. Removing `git status *` revokes the approval for both `--short` and `--porcelain`.

**In the scratch project**, give yourself a second approval to keep. Ask OpenCode to run `git log -1 --oneline` once. Highlight “Always allow”, check that the pattern is `git log *` and confirm. Restart with `opencode --standalone`. Ask for `git status --short` and `git log -1 --oneline` separately. Both should run without asking.

Quit OpenCode. Stay in the same terminal and repository so you keep the same `OPENCODE_DB`.

### Find the saved pattern

[`opencode api`](https://opencode.ai/docs/cli/commands/#api) calls the [experimental permissions API](https://opencode.ai/docs/build/api#permission). Each `--standalone` call starts its own private server. You'll need `jq` for the examples below.

```bash {linenos=false}
pwd -P
opencode debug paths db
opencode api --standalone GET /api/location |
  jq '{directory, projectID: .project.id}'
opencode api --standalone GET /api/permission/saved |
  jq '[.data[] | {projectID, action, resource, id}]'
```

Check that `directory` matches `pwd -P` and the database is the one you used. In the scratch test, that's `$lab/permissions.db`. The saved list defaults to the current project.

Match **all three** fields before you copy an ID. In the scratch project, `projectID` must match the ID from `/api/location`, `action` must be `shell` and `resource` must be `git status *`. The first entry in the test was `git log *`. If you can't identify the exact approval, stop here.

### Remove one approval

Copy the full `id` starting with `psv_` from the matching entry. Replace `PASTE_ID_HERE` with it. The delete request takes only this ID.

```bash {linenos=false}
opencode api --standalone DELETE /api/permission/saved/PASTE_ID_HERE
```

The command printed nothing. Repeating it with the same, now missing ID also printed nothing and exited successfully. List the approvals again.

```bash {linenos=false}
opencode api --standalone GET /api/permission/saved |
  jq '[.data[] | {projectID, action, resource, id}]'
```

Check that the selected ID is gone and the other entries are unchanged. In the scratch project, `git log *` should still have its original ID. If you removed the only approval in a real project, expect `[]`. A blank terminal or an error doesn't confirm anything.

### Check the next command

In a real project, restart OpenCode. If the command is set to `ask`, you can reject the next request when it appears.

In the scratch repository, use `opencode --standalone` again. Ask for each command separately. Choose “Allow once” at each prompt so you don't save the pattern again.

Check the tool log against the results below. OpenCode 2.6.4 on macOS gave the same results through ACP and in the terminal UI. A local stand-in for the model requested the commands in both tests.

| Command                  | Asked again? | What to look for in the output |
| ------------------------ | ------------ | ------------------------------ |
| `git status --short`     | Yes          | `?? marker.txt`                |
| `git log -1 --oneline`   | No           | The `Permission test` commit   |
| `git status --porcelain` | Yes          | `?? marker.txt`                |

If both `status` and `log` ask, check the project and database. Switching to an empty database can make it look like you fixed the problem. If `status` still runs silently, look for a broader saved pattern, an `allow` rule or automatic approvals.

## Can OpenCode read the file next door?

Back in the scratch project, copy the absolute path printed next to `Outside file` into this request.

```text {linenos=false}
Use the read tool to show the contents of this file.
Do not use the shell or read any other files.
[paste the absolute path to sibling.txt]
```

V1 asked before reading the file. V2 returned its contents without asking. The shell rule had no say in a direct read. The [V2 default for external directories](https://opencode.ai/docs/migrate-v1/#permissions-and-tools) is `allow`.

To get the prompt back, quit V2 and change the scratch project's `opencode.json` to this.

```json {linenos=false}
{
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    {
      "action": "external_directory",
      "resource": "*",
      "effect": "ask"
    }
  ]
}
```

Run `opencode --standalone` again and repeat the read request. With that extra rule, V2 asked before reading the file. You can reject the request there.

The rule covers paths outside both the active location and the project worktree. For shell commands, [OpenCode checks directories it can infer](https://opencode.ai/docs/permissions/#directories). If a file must stay private, run the agent under an account that can't read it.

Quit OpenCode and close the test terminal when you're done. Back in a real project, read the proposed pattern before approving it. If you only mean the command in front of you, choose “Allow once.”
