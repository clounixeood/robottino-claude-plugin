# Robottino for Claude

Run your [Robottino](https://www.robottino.ai) cloud phone system from Claude: live calls, queues, operators, opening
hours, messages and reports.

Robottino is a cloud phone system for call centers and businesses. Ask in your own words — "which operators are online?",
"how many calls did we miss yesterday on the Support queue?", "add a closure on 6 January to Office hours", "turn on
holiday mode" — and Claude acts on your account through the official Robottino API.

## What it can do

- See what is happening now: calls in progress, callers waiting in each queue, operators online, in a call or paused.
- Read call history and reports: calls received, answered and missed, waiting and talking times, per day, queue or
  operator.
- Manage operators, queues, numbers, switches and opening hours (for example holiday closures or "holiday mode").
- Read WhatsApp and SMS conversations and reply to one person at a time.
- Wholesalers: manage customers, their credit and price lists, and read their usage.

## Messages and calls

- Messages go to **one recipient per call**, from the account's own WhatsApp or SMS sender, shown to the recipient as
  the business. There is no bulk sending: the connector does not take lists of numbers or e-mail addresses and cannot
  load contacts into campaigns or start campaigns.
- Calls are placed one at a time from one of the account's operators (click-to-call).
- Only send messages to people who have a relationship with your business and agreed to be contacted.

## Recordings and other people

- The connector cannot record, listen to or transcribe calls, and has no access to recordings or live call audio.
- Operator status and figures concern the account's own staff, who sign in to the Robottino operator panel and see
  their own status there.

## Requirements

A Robottino account (customer or wholesaler). When you connect, Claude opens your Robottino portal: sign in and approve.
Only the account owner and its managers can approve; operators and agencies cannot. Sending messages and placing calls
use the account's credit. To remove the access, revoke the key named after the app on the portal's **Chiavi API** page.

## Claude (web, desktop, mobile)

Add the connector from the directory, or as a custom connector with the address `https://api.robottino.ai/mcp`
(a wholesaler's customers: their own API host, shown on the portal's **Chiavi API** page).

## Claude Code

```
/plugin marketplace add clounixeood/robottino-claude-plugin
/plugin install robottino@robottino
```

Then run `/mcp` and sign in to Robottino. The plugin also adds skills for developers: API basics, webhooks with
signature verification, CRM integration and wholesale billing.

## Security and privacy

- The connector calls the same API as your integrations, with the same permissions and rate limits.
- Robottino does not store your conversations with Claude; it only receives the API calls the connector makes.
- Privacy policy: https://www.robottino.ai/en/privacy/ — Terms: https://www.robottino.ai/en/terms/

## Support

Documentation: https://docs.robottino.ai — contact: https://www.robottino.ai/en/contact/

License: MIT
