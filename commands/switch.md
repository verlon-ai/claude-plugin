---
description: Move Claude Code between your Claude plan and Verlon, or pick the model it runs on through Verlon
argument-hint: on | off [--all] | <model-id>
allowed-tools: Bash(npx -y @verlon-ai/cli@latest *)
---

The switching logic lives entirely in the CLI: never edit settings files
or call APIs directly. Always run the CLI as `npx -y @verlon-ai/cli@latest`, never a `verlon` found on PATH: an
older global install (it can be several versions behind) would answer
instead, and older versions write settings this plugin no longer uses. Always pass
`--format table`, so the CLI prints its own lines to relay rather than
JSON.

- **`on` or `off`:** run `npx -y @verlon-ai/cli@latest switch $ARGUMENTS --format table`. It acts on
  the current folder: `on` sends that folder's Claude Code requests
  through Verlon on the user's Verlon credit; `off` goes back to their
  Claude plan. `--all` moves every Claude Code session on the computer
  instead. It takes effect on the next message in running sessions, with
  no restart. Relay the CLI's lines, including the one about background
  calls being billed on Verlon. If a session is running on a Verlon-only
  model, `off` run inside that session is refused with an instruction
  (pick a model in `/model` first, then run it again), and run for other
  sessions it switches and warns which ones will fail on their next
  message until they pick a model; relay either and let the user decide,
  never adding `--anyway` yourself. If the CLI stops and offers
  `switch on --now` (a long conversation would compact first), relay it
  the same way. If it says to run `verlon connect` first, point the user
  at `/verlon:connect`.
- **No argument:** run `npx -y @verlon-ai/cli@latest switch --format table` and relay where this folder's
  requests go now.
- **A model id:** run `npx -y @verlon-ai/cli@latest model use $ARGUMENTS --format table`. It sets the model
  this repository (with no git remote, this folder) runs on through
  Verlon; `/verlon:model` does the same and also covers categories,
  `--all`, `--role`, `show` and `clear`. If the CLI says the model is
  unknown, run `npx -y @verlon-ai/cli@latest models --format table` and show the user the ids so they can
  pick one. If this folder is on the Claude plan, tell them the model
  applies once they run `/verlon:switch on`.

The dashboard is at https://verlon.ai/dashboard; never cite any other
URL.
