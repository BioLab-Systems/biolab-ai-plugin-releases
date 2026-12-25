# BioLab.run for Claude

![BioLab.run](.claude-plugin/banner.png)

Version 0.3.6 · Developer contact [hi@biolab.run](mailto:hi@biolab.run)

Review BioLab.run research projects, pipeline runs and activity from Claude. Start read-only with one project and add permissions only when you need them.

## Before you start

You need a BioLab.run account with access to at least one research project. BioLab.run is in an invite-only beta: [request access](https://biolab.run/request-access) if you do not have an account yet.

## Connect

1. Add BioLab.run from Claude's plugin directory, or in Claude Code install it from GitHub:

   ```
   /plugin install biolab-run --marketplace BioLab-Systems/biolab-plugin-claude
   ```

2. Sign in when Claude asks. In Claude apps, connect BioLab.run in the connector settings. In Claude Code, run `/mcp`, choose **biolab-run** and select **Authenticate**. Sign-in happens on BioLab.run in your browser, with OAuth.
3. Choose a starting research project. Tick **register new sample codes** or optional permissions only if you need them.
4. Ask “Which project did I connect?” Claude shows the project and what you allowed, and changes nothing.

To add a permission or switch project, [disconnect](https://biolab.run/oauth/connections) and sign in again. A connection keeps the permissions it was granted.

## Try

- “Show my projects and the latest run.”
- “Show recent activity.” Activity is read when you ask. Claude does not receive BioLab.run push alerts.
- “List the columns in my workspace tables.” Needs the tables permission.
- “Check SYNTH-042 and preview registration if missing.” Needs registration permission. Approve the preview in a separate message within five minutes.

With more permissions Claude can manage sample sets, library assignments, drafts, storage, notifications, organisation access and existing webhooks. Owner-only permissions appear only for organisation owners.

Hosts that support MCP Apps show interactive project, run and activity views. Other hosts answer in text.

## What the plugin runs and sends

The plugin contains one skill and one remote connection. It runs no code on your computer and has no hooks or scripts. Claude sends the tool requests you ask for, with their inputs, to `https://biolab.run/mcp/chat` over HTTPS, and BioLab.run returns the results to Claude. It sends nothing to any other address. The plugin contains no keys or tokens; Claude keeps the sign-in. BioLab.run's [privacy policy](https://biolab.run/legal/privacy) describes what it stores for a connection.

## Data and safety

Use only nonidentifying research metadata. Keep patient details, credentials and clinical results out of chat. Every change shows a preview first and needs your new message to proceed. Only eligible synthetic Playground runs may be started. Cloud use and storage can incur charges. Purchases and payments are unavailable.

## For developers

- To load a local build in Claude Code, run `claude --plugin-dir biolab-run-claude.zip`.
- Claude Code signs in through a callback on your computer, so the BioLab.run consent screen names it "Local MCP client". That is expected when you just started the sign-in. To change permissions there, clear the server's authentication in `/mcp` first.
- You can run `/biolab-run:lab-operations` to load the plugin's guidance directly.

[Privacy policy](https://biolab.run/legal/privacy) · [Terms of service](https://biolab.run/legal/terms) · [Support](https://biolab.run/contact)
