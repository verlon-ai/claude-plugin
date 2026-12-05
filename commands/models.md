---
description: List the models Claude Code can run on through Verlon
allowed-tools: Bash(npx -y @verlon-ai/cli@latest *)
---

Show the user which models Claude Code can run on through Verlon.

Run `npx -y @verlon-ai/cli@latest models --format table` (never a `verlon` on
PATH: an older global install would answer instead) and present the
output: live model ids per
provider, with pricing and capability scores. Mention that
`/verlon:model use <model-id>` makes one of them this repository's (or, with no git remote, this folder's) model
through Verlon.
