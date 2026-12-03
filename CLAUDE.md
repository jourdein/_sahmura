# Workspace instructions

## Never read `my-temp/`

`my-temp/` is a private scratch folder. Do not read, list, search, open, or summarize anything inside it.

This holds even when a request covers the whole workspace, such as "check all apps in _sahmura", "review everything in this folder", or "search the project for X". Treat `my-temp/` as if it does not exist:

- Leave it out of `ls`, `find`, `grep`/`rg`, glob patterns, and subagent briefs (for example, add `--exclude-dir=my-temp` or `-not -path './my-temp/*'`).
- Do not mention or describe its contents.
- Only open a file there if the user names that file explicitly in their own message.

## Work in a single agent

Do all work in the main session: implementation, plan execution, reviews and research. Do not dispatch subagents (no subagent-driven development, no parallel agents, no reviewer agents) unless the user asks for one in that request. Subagents start cold and re-read the same code, which uses up the session allowance quickly.

- Execute plans inline (executing-plans style), task by task.
- Run the tests yourself and do a self-review instead of a reviewer subagent.
- If a skill or a plan header says to use subagents, this rule takes precedence.
