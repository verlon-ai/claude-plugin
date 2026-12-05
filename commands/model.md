---
description: Choose the model or category this repository runs on through Verlon
argument-hint: use <model-or-category> [--all] [--role <role>] | clear [--all] [--role <role>] | show | categories
allowed-tools: Bash(npx -y @verlon-ai/cli@latest *)
---

The model choice logic lives entirely in the CLI: never edit settings
files or call APIs directly. Always run the CLI as
`npx -y @verlon-ai/cli@latest`, never a `verlon` found on PATH: an older
global install (it can be several versions behind) would answer instead.
Always pass `--format table`, so the CLI prints its own lines to relay
rather than JSON.

Run `npx -y @verlon-ai/cli@latest model $ARGUMENTS --format table` and
relay its lines. A choice is kept on Verlon per repository; in a folder
with no git remote it is per folder. With no argument, run
`npx -y @verlon-ai/cli@latest model show --format table`.

- **`use <model-or-category>`:** sets what this repository runs on
  through Verlon. The value is a model id (`/verlon:models` lists them)
  or a category id (`categories` lists them). `--all` makes it the choice
  for every repository. `--role <role>` limits it to one kind of request:
  `main`, `subagent`, `auxiliary` or `compaction`.
- **`clear`:** removes this repository's choice. `--all` removes the
  choice for every repository; `--role <role>` only that role's.
- **`show`:** says what this repository runs on through Verlon, and why.
- **`categories`:** lists the categories a choice can name.

If the CLI says the model is unknown, run
`npx -y @verlon-ai/cli@latest models --format table` and show the ids, or
for a category run `npx -y @verlon-ai/cli@latest model categories --format table`,
so the user can pick one. If it says Claude Code is not connected, point
them at `/verlon:connect`. After `use`, relay the CLI's note that in
`/model` the row "Verlon: this repo's pick" runs on the choice from the
next message; a config on the Claude plan applies it once the user runs
`/verlon:switch on`.

The dashboard is at https://verlon.ai/dashboard; never cite any other
URL.
