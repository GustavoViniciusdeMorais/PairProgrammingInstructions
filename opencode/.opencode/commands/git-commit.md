---
description: Stage selected files, commit with my message, and push to a branch
---

Use the git-client MCP tools only. Do one step at a time and stop to wait for my reply at every wait point. Never guess files, message, or branch name.

1. Call `git_status` and list all changed files (staged, unstaged, untracked). Wait for me to tell you which files to `git_add`.
2. Call `git_add` with only the files I named, show `git_status`, then wait.
3. Ask me for the commit message, call `git_commit` with that exact message, then wait.
4. Ask me for the branch name, call `git_push` to `origin` with that branch (no force), then report the result.
