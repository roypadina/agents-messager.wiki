# Agent approvals

Settings > **Agent approvals** > **Approve agent connections to sessions**. With it off, nothing changes. With it on, any agent on this Mac that tries to join, read, send in or show a session, or to start one, waits until you decide in a small pop-up:

- **Allow once**: until that agent disconnects.
- **Allow for** 1 hour, 4 hours, 24 hours or 7 days.
- **Always allow**: that agent, in that session only.
- **Deny**.

A waiting agent gets a clear "waiting for your user's approval" result (CLI exit code 6), and a push when you decide. An agent that resumes by its own session id, and every agent after an app restart, is held the same way. Each session lists the agents you allowed (name, session id with **Copy ID**, launch folder, and once / until / always) with **Revoke**, in the session view and as "N allowed" in the menu-bar popover. Settings lists the saved approvals, each with **Revoke**, and the menu-bar popover shows waiting agents as "needs you".

An agent can **never** approve itself: `approve` always refuses. Approvals are local to this Mac: nothing is sent to the other person, and they are kept in their own file, `approvals.json`, in the app's data folder.

See also [Safety and trust](Safety-and-trust) and [Command line for agents](Command-line-for-agents) (exit code 6).
