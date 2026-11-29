---
description: Connect Claude Code to Verlon (one command, then restart)
allowed-tools: Bash(npx -y @verlon-ai/cli@latest *)
---

Connect Claude Code to Verlon. The setup logic is entirely in the
Verlon CLI: run it, then report. Never improvise the setup yourself.

1. Run `npx -y @verlon-ai/cli@latest connect claude-code --format table`.
   Always run the CLI as `npx -y @verlon-ai/cli@latest`, never a `verlon` found on PATH: an
   older global install (it can be several versions behind) would answer
   instead, and older versions write settings this plugin no longer uses.
2. It asks nothing: it uses the account's Claude Code setup (creating it
   on the first connect) and writes Claude Code's user settings for the
   active Claude config. If it opens a browser to approve this machine,
   tell the user to approve it there.
3. The CLI prints the account it is acting as first: relay that line.
   If it warns that an environment key is shadowing a different login,
   relay the warning verbatim and mention that
   `npx -y @verlon-ai/cli@latest connect claude-code --fresh` connects as the login instead.
4. On success, relay the CLI's output faithfully, including which Claude
   config it connected ("Connected Claude Code (~/.claude)") and any
   warning before the first message (for example claiming the free
   credit, with its link). Finish with the step its last `→` line names,
   in its words: a newer CLI knows whether this session needs a restart
   (it says "Send your next message…" when it doesn't); an older one
   says "Restart Claude Code". For a restart: a new chat is not a
   restart; in VS Code, reload the window (Developer: Reload Window).

Do not edit Claude Code's settings files yourself. Do not paste API keys
into the conversation. The dashboard is at https://verlon.ai/dashboard;
never cite any other URL.
