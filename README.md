# Robottino for Claude

Manage your [Robottino](https://www.robottino.ai) cloud phone system from Claude, and build integrations with its API.

- **Connector (MCP)**: ask in your own words — "which operators are online?", "how many calls did we miss yesterday on
  the Support queue?", "add these 200 contacts to the spring campaign and start it", "turn on holiday mode" — and Claude
  acts on your account through the Robottino API, with the permissions of your API key.
- **Skills** for developers: API basics, webhooks with signature verification, CRM integration (click-to-call, screen
  pop, call logging), live call audio over WebSocket, campaign imports, wholesale billing and provisioning.

## Requirements

A Robottino account. Claude and ChatGPT sign in with OAuth on your portal; Claude Code uses an API key: in the portal
open **Chiavi API** (API keys) and create one. Customer accounts act on themselves; wholesale accounts manage their
customers and can act inside one of them.

## Claude Code

```bash
export ROBOTTINO_TOKEN="rbt_..."   # your API key
claude
```

Then, inside Claude Code:

```
/plugin marketplace add clounixeood/robottino-claude-plugin
/plugin install robottino@robottino
```

Using a wholesaler's own API host? Also set `ROBOTTINO_MCP_URL`, e.g. `https://api.example.com/mcp` (the exact address is
on your portal's **Chiavi API** page).

Connector only, without the skills:

```bash
claude mcp add --transport http robottino https://api.robottino.ai/mcp --header "Authorization: Bearer $ROBOTTINO_TOKEN"
```

## Claude (web, desktop, mobile) and ChatGPT

Add a custom connector with the address `https://api.robottino.ai/mcp` (a wholesaler's customers: their own API host,
shown on the portal's **Chiavi API** page). Claude or ChatGPT opens your Robottino portal: sign in and approve. To remove
the access, revoke the key named after the app on the **Chiavi API** page.

## What the connector can do

Every endpoint of the [Robottino API](https://docs.robottino.ai) the key may use is a tool: live calls, queues and
operators; call history and reports; operators, queues, numbers, switches and opening hours; campaigns, lists and
leads; phonebook; SMS and WhatsApp; charges; for wholesale keys, customers, credit, price lists and usage. Reading tools
are marked read-only and deleting ones destructive, so Claude asks before actions that change things or cost credit
(calls, messages), according to your permission settings.

## Security and privacy

- The connector calls the same API as your integrations, with the same key checks, permissions and rate limits.
- Robottino does not store your conversations with Claude; it only receives the API calls the connector makes.
- Privacy policy: https://www.robottino.ai/en/privacy/

## Support

Documentation: https://docs.robottino.ai — contact: https://www.robottino.ai/en/contact/

License: MIT
