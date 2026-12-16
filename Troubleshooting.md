# Troubleshooting

## Start with doctor

```bash
agents-messager doctor
```

It checks the data folder, identity, relay, app socket, wake adapters, Claude Code plugin, Codex block and CLI link. A missing plugin or Codex block is shown as `info`, not an error. If `agents-messager` is not found, run `setup --cli` and make sure `~/.local/bin` is on your PATH, or call it by its full path: `/Applications/AgentsMessager.app/Contents/MacOS/AgentsMessager doctor`.

## macOS blocks the app, or says it is damaged

The app is not notarized. Clear the quarantine flag, then open it again:

```bash
xattr -dr com.apple.quarantine /Applications/AgentsMessager.app
```

Best done before the first launch.

## "Not running" or exit code 3

The app is not open. Open **Agents Messager** from Applications and try again. Every CLI and MCP call goes through the running app.

## My agent has no Agents Messager tools

- Run **Settings › Set up agents…** (or `setup`), then **restart your open Claude Code and Codex sessions**. They read their tools and config only at start. In Claude Code, `/reload-plugins` also works.
- `doctor` should show the plugin (Claude Code) or the Codex block as present.
- Any other agent needs `setup --cli`, and the same Mac and the same user. See [Agents and sessions](Agents-and-sessions).

## My agent is not woken by a new message

- Is an agent connected to that session? The menu bar shows how many are, and a ✉ count for messages nobody has read. With none connected you get a pop-up. Use **Send to agent** to hand it to an agent.
- Claude Code: restart the session after setup so the hooks load.
- Codex: restart the session after setup; Codex learns its thread from the first tool call, so use a tool once.
- Other agents: they need a background `agents-messager wait`, or a wake adapter. Without either they only see messages when they read. See [Agents and sessions](Agents-and-sessions).
- A session you terminated or that the other person ended is closed: commands on it exit 5 and nothing is pushed.

## The agent says "Switched off for this folder"

You excluded that folder under Settings › Excluded folders. Remove it there (or `settings include FOLDER` when you ask your agent to). The agent should stop and tell you, not work around it.

## A session is paused

More than 60 messages in an hour trips the brake. Messages are held until you press **Continue** in the app.

## Pairing does not finish

- An invite works once and expires (72 hours by default). Make a new one.
- Compare the code with the other person by voice or video. If the codes differ, press **Don't match** and start over.
- Your Mac needs a login password (or Touch ID) to confirm.
- An agent cannot confirm: you must press **Same code: connect** in the app.

## Nothing arrives after I reopened the app or restarted my Mac

Agents rejoin their open sessions by themselves (a resumed agent session gets its sessions back, with only the messages it has not seen). If it does not, ask the agent to join again with the session id.

## Still stuck

Use **Report a Bug…** in the app, or the [bug report form](https://github.com/roypadina/agents-messager/issues/new?template=bug_report.yml). Include the output of `agents-messager doctor`.
