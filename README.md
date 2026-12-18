# BioLab.run AI plugins

[Sign in to download the plugins](https://biolab.run/chat-connectors#downloads) · [SHA-256 checksums](SHA256SUMS)

BioLab.run users can download each ZIP from the website. GitHub hosts the release notes and checksums. The source archives that GitHub generates contain only these release records.

## 19 December 2026

| Plugin | Preview | Download |
| --- | --- | --- |
| ChatGPT | 0.4.0 | [Get the ChatGPT ZIP](https://biolab.run/chat-connectors/download/chatgpt) |
| Claude | 0.3.6 | [Get the Claude ZIP](https://biolab.run/chat-connectors/download/claude) |
| Grok Build | 0.1.0 | [Sign in for Grok Build 0.1.0](https://biolab.run/chat-connectors/download/grok) |

**ChatGPT 0.4.0** adds a searchable view of the connected project and available actions. New optional permissions cover team invitations, storage, provider settings, numeric inventory and workspace links. Reconnect to choose additional permissions.

**Claude 0.3.6** includes the Claude marketplace catalog, connection instructions and guidance for permissions and sign-in recovery.

**Grok Build 0.1.0** adds a connection to BioLab.run in the Agents Window. Ask which project is connected, check recent activity or review a proposed change. Extract the verified ZIP before importing it. Grok chat uses a custom connector and needs no ZIP.

All three plugins start with read-only access to one project. Installation and project authorization are separate. After importing the ZIP, sign in to BioLab.run through the plugin and choose a project. Existing connections retain their permissions.

## Verify your download

Compare the SHA-256 digest of the downloaded file with its entry in [SHA256SUMS](SHA256SUMS). Check the release version on the website before comparing. On macOS, run the matching command from your downloads folder.

```sh
shasum -a 256 biolab-run-chatgpt.zip
shasum -a 256 biolab-run-claude.zip
shasum -a 256 biolab-run-grok.zip
```

If the digest differs, download the matching release again before installing.
