# Claude host notes

These notes apply only in Claude. The shared skill covers everything else.

## Connect, reconnect and disconnect

- Claude Code: the plugin adds the remote server `biolab-run`. If its tools are missing, ask the person to run `/mcp`, choose biolab-run and select Authenticate. To change the project or permissions, they clear its authentication in `/mcp`, disconnect the old grant on BioLab.run's Connected apps page and authenticate again.
- Claude apps: ask the person to open the BioLab.run connector in Claude's connector settings and select Connect, or Disconnect then Connect to change permissions.
- Claude Code signs in through a callback on this computer, so the BioLab.run consent screen names it "Local MCP client" and shows a warning. That is expected only if the person just started the sign-in. Claude apps appear as "Claude".
- Sign-in happens in the browser. Never ask for a password, code or token in chat.

## What Claude shows

- Claude can display the projects, runs and activity views where the host supports MCP Apps. Otherwise answer in text as the skill describes.
- BioLab.run push alerts are not offered to Claude. Check activity with `list_events` when asked and never say a monitor is running in the background.
