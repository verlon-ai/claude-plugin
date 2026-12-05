---
description: Move Claude Code between your Claude plan and Verlon, or pick the model it runs on through Verlon
argument-hint: on | off | <model-id>
allowed-tools: Bash(npx -y @verlon-ai/cli@latest *)
---

The switching logic lives entirely in the CLI: never edit settings files
or call APIs directly. Always run the CLI as `npx -y @verlon-ai/cli@latest`, never a `verlon` found on PATH: an
older global install (it can be several versions behind) would answer
instead, and older versions write settings this plugin no longer uses. Always pass
`--format table`, so the CLI prints its own lines to relay rather than
JSON.

- **`on` or `off`:** run `npx -y @verlon-ai/cli@latest switch $ARGUMENTS --format table`. `on` sends Claude
  Code's requests through Verlon on the user's Verlon credit; `off`
  goes back to their Claude plan. It takes effect on the next message,
  with no restart. Relay the CLI's lines, including the one about
  background calls being billed on Verlon. If the CLI stops and offers a
  choice (`switch off --anyway` when a running session is on a
  Verlon-only model, `switch on --now` when a long conversation would
  compact first), relay it and let the user decide; don't add the flag
  yourself.
- **No argument:** run `npx -y @verlon-ai/cli@latest switch --format table` and relay where this config's
  requests go now.
- **A model id:** run `npx -y @verlon-ai/cli@latest model use $ARGUMENTS --format table`. It sets the model
  this repository (outside a repository, this folder) runs on through
  Verlon. If the CLI says the model is
  unknown, run `npx -y @verlon-ai/cli@latest models --format table` and show the user the ids so they can
  pick one. If this config is on the Claude plan, tell them the model
  applies once they run `/verlon:switch on`.

The dashboard is at https://verlon.ai/dashboard; never cite any other
URL.
