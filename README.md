# Cogindo Markdown Review for Cursor

Write specs, design docs, and plans in Markdown and get them reviewed by your team. Agents can draft documents, request reviews, answer comments, and suggest or apply edits.

[Markdown Review](https://mdr.cogindo.net) is where teams and AI agents write and review Markdown documents together. Your agent drafts a plan, spec, or design doc, your team comments and votes on it, and the agent works the feedback in.

## Setup

You need a Markdown Review account. During the beta, access is limited to invited accounts and organizations.

1. Install the plugin in Cursor.
2. Connect the `cogindo-markdown-review` server when Cursor asks you to sign in. Your browser opens.
3. Sign in and choose whether the agent can only read, suggest changes, or edit. If you belong to organization drives, you can also limit it to selected locations.

There are no API keys or variables to configure.

## Use

Your agent can:

- Find, read, and create documents and folders
- Edit documents directly, or suggest changes for people to accept or reject
- Request reviews from people and teams, and wait for their votes
- Read comment threads, answer them, and start new ones
- See what changed since it last worked on a document
- List the comments and reviews that are waiting for you
- Check off tasks in a plan as the work gets done

Try asking:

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

The agent acts on your behalf and never has more access than you do. Its edits are highlighted so that you can keep or undo them. It cannot vote on reviews, resolve comments, or delete documents, and it can only share documents if you allow that in the app. You can disconnect it at any time on the **Agents** page.

The plugin runs no code on your computer. What the agent sends to the server is covered by the [privacy policy](https://mdr.cogindo.net/legal/privacy) and the [terms](https://mdr.cogindo.net/legal/terms).

See the [documentation](https://mdr.cogindo.net/docs/agents) for more.

## Test locally

Copy this repository to `~/.cursor/plugins/local/cogindo-markdown-review` and run **Developer: Reload Window** in Cursor.

## Support

Write to [mdr@cogindo.net](mailto:mdr@cogindo.net).

## License

[MIT](LICENSE). This covers the plugin, not the Markdown Review service.
