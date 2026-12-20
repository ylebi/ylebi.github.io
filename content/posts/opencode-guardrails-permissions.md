+++
title = "Which OpenCode Approvals Survive a Restart?"
date = "2026-03-22"
lastmod = "2026-12-19"
summary = "OpenCode 2.6.4 remembered a Git approval after a restart. Version 1.18.23 asked again."
description = "Test what OpenCode remembers after you approve a shell command and how to get a prompt before it reads a file outside your project."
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

If you approved too much in a real V2 project, `ask` alone won't undo it. If the last matching rule says `deny`, [the saved approval can't override it](https://opencode.ai/docs/permissions/#approvals). To revoke the approval itself, use the [experimental permissions API](https://opencode.ai/docs/build/api#permission) to list saved permissions for the project. Check the project, action and pattern before removing the entry by ID. List the permissions again to confirm it's gone.

## Can OpenCode read the file next door?

Copy the absolute path printed next to `Outside file` into this request.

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
