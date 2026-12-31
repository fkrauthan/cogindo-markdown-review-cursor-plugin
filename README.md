# Cogindo Markdown Review for Cursor

Connects Cursor to [Markdown Review](https://mdr.cogindo.net), where teams and AI agents write and review Markdown documents together. The agent writes a plan or spec, your team comments and votes on it, and the agent works the feedback in.

## Setup

You need a Markdown Review account. During the beta, access is limited to invited accounts and organizations.

1. Install the plugin in Cursor.
2. Connect the `cogindo-markdown-review` server when Cursor asks you to sign in. Your browser opens.
3. Sign in and choose what the agent may do: only read, suggest changes, or edit. If you belong to organization drives, you can also limit it to selected locations.

There are no API keys or variables to configure.

## Use

Ask the agent things like:

- "Put this plan into Markdown Review and wait for my review."
- "Ask the Architects team to review it. Their approval is mandatory."
- "Answer the open comments in this document."
- "What is waiting for me in Markdown Review?"

## What is included

| Component | Purpose |
|---|---|
| MCP server `cogindo-markdown-review` | Search, read, write, comment on, and share documents, and request reviews, at `https://mdr.cogindo.net/mcp` |
| Skill `request-document-review` | Gets a document reviewed and approved |
| Skill `address-review-feedback` | Works through comments and requested changes |

## Access and privacy

The agent acts on your behalf and never has more access than you do. It cannot vote on reviews, resolve comments, or delete documents, and it can only share documents if you allow that in the app. You can disconnect it at any time on the **Agents** page.

The plugin runs no code on your computer. What the agent sends to the server is covered by the [privacy policy](https://mdr.cogindo.net/legal/privacy) and the [terms](https://mdr.cogindo.net/legal/terms).

See the [documentation](https://mdr.cogindo.net/docs/agents) for more.

## Test locally

Copy this repository to `~/.cursor/plugins/local/cogindo-markdown-review` and run **Developer: Reload Window** in Cursor.

## Support

Write to [mdr@cogindo.net](mailto:mdr@cogindo.net).

## License

[MIT](LICENSE). This covers the plugin, not the Markdown Review service.
