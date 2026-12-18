# BioLab.run AI plugins

Choose the ZIP for your app. Each link downloads the plugin directly from GitHub Releases. GitHub’s automatic **Source code** archives contain release records only.

| App | Preview | Plugin ZIP |
| --- | --- | --- |
| ChatGPT | [0.4.0](https://github.com/BioLab-Systems/biolab-ai-plugin-releases/releases/tag/chatgpt-v0.4.0) | [Download biolab-run-chatgpt.zip](https://github.com/BioLab-Systems/biolab-ai-plugin-releases/releases/download/chatgpt-v0.4.0/biolab-run-chatgpt.zip) |
| Claude | [0.3.6](https://github.com/BioLab-Systems/biolab-ai-plugin-releases/releases/tag/claude-v0.3.6) | [Download biolab-run-claude.zip](https://github.com/BioLab-Systems/biolab-ai-plugin-releases/releases/download/claude-v0.3.6/biolab-run-claude.zip) |
| Grok Build | [0.1.1](https://github.com/BioLab-Systems/biolab-ai-plugin-releases/releases/tag/grok-v0.1.1) | [Download biolab-run-grok.zip](https://github.com/BioLab-Systems/biolab-ai-plugin-releases/releases/download/grok-v0.1.1/biolab-run-grok.zip) |

Downloads are public. To access a project, sign in to BioLab.run from the plugin and approve its permissions. Start with read-only access to one project.

## Installation

**ChatGPT** — On the ChatGPT website, open **Plugins → Add ZIP file** where available. Select the ZIP without extracting it.

**Claude** — In Claude, choose **Plugins → Add → Upload plugin** where available. For Claude Code, run `claude --plugin-dir biolab-run-claude.zip` from the download folder, then use `/mcp` to authenticate. The private marketplace instructions in the bundled README apply to repository collaborators only.

**Grok Build** — Extract the ZIP. Open **Customize → Import from Disk** in the Grok Build Agents Window where permitted. Select the folder containing `plugin.json`. Grok chat uses a custom MCP connector at `https://biolab.run/mcp/chat` without a plugin ZIP.

## Verify your download

Compare the SHA-256 digest of your ZIP with [SHA256SUMS](SHA256SUMS) or the checksum attached to that version’s release. On macOS, run the matching command from the download folder.

```sh
shasum -a 256 biolab-run-chatgpt.zip
shasum -a 256 biolab-run-claude.zip
shasum -a 256 biolab-run-grok.zip
```

If the digest differs, stop and download the matching release again.
