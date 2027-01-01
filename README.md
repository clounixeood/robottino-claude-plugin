# Robottino for Claude

Run your [Robottino](https://www.robottino.ai) cloud phone system from Claude: read call reports, change queues,
operators, numbers and opening hours, send SMS and WhatsApp messages and, for wholesalers, manage customers and their
credit.

Robottino is a cloud phone system for call centers and businesses. Ask in your own words — "how many callers are waiting?",
"how many calls did we miss yesterday on the Support queue?", "add a closure on 6 January to Office hours", "turn on
holiday mode" — and Claude acts on your account through the official Robottino API.

## What it reads

- How many callers are waiting or talking in each queue right now.
- Call reports: calls received, answered and missed, waiting and talking times, as totals, per day or per queue.
- Queues, operators (name, extension, email, settings), numbers, switches, opening hours, campaigns and their lists
  (names and settings), phonebooks and contacts.
- Charges to the account (what was charged, when and how much); wholesalers also their customers, their credit, price
  lists and usage.

## What it can do in your name

Each of these runs as soon as Claude calls the tool, with the access of the person who approved the connector.

**Send**

- An SMS or a WhatsApp message to one person (one recipient per tool call). SMS go out from one of the account's
  verified senders, or from a generic number when it has none; WhatsApp messages from the account's WhatsApp number.
  Both are charged to the account's credit like the ones sent from the portal.
- A call (click-to-call): an operator's phone rings first, then the number is dialled. It is charged like any call.
- Wholesalers: an email to a new customer's owner to choose a password, and an email to a customer's owners when
  their credit is topped up, when asked.

**Change**

- Where each number's calls go, opening hours, closing days and switches (for example "holiday mode").
- Queues: create or change them, add or remove their operators.
- Operators: create or change them, pause an operator or make one available.
- Contacts: create or change them.

**Delete**

- Operators, queues and contacts.
- A closing day, and an operator from a queue.

Deleting cannot be undone. An operator or queue that a number, voice menu or other destination still sends calls to
is not deleted (the answer lists what uses it).

**Pay and credit**

- Messages, calls and coverage checks (Italian addresses: fiber, ADSL, FWA, when the account has turned it on) are
  charged to the account's credit.
- Wholesalers: top up a customer's credit or adjust it up or down, and change the price list or flat plan a customer
  is charged with (a different plan ends the current one at once). No invoice is issued.

**Access**

- Creating an operator returns the password of its phone (SIP) account. Changing an operator can change what it may
  do in its panel; turning one off signs it out and stops its phone.
- Wholesalers: creating a customer creates its owner's sign-in; turning a customer off signs out everyone in it and
  stops its queues; turning it on brings everything back. Customers cannot be deleted from here.

## What it does not do

- No bulk sending: every message goes to one recipient, and the connector cannot add people to campaigns or lists,
  put them back to be called, or start campaigns.
- No recordings: it cannot record, listen to or transcribe calls, and has no access to recordings or live call audio.
- It does not show what each operator is doing: not whether an operator is on pause, not its calls or talking time,
  not which operator handled a call or wrote a message.
- It does not show anything about the people who call the account, are called by it or write to it. The connector
  cannot list or open single calls, read WhatsApp or SMS conversations or messages, or see the people in campaign
  lists; calls appear only as counts, and charges without the phone number they are about. Those people are not told
  that the account is connected to Claude, and for this reason the connector reads nothing about them.

Only send messages to people who have a relationship with your business and agreed to be contacted.

## Requirements

A Robottino account (customer or wholesaler). When you connect, Claude opens your Robottino portal: sign in and approve.
The account's users can approve; operators, agencies and sub-agencies cannot. To remove the access, revoke the key
named after the app on the portal's **Chiavi API** page.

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
- Robottino does not store your conversations with Claude; it receives only the API calls the connector makes, and
  keeps what they change as the portal does.
- Privacy policy: https://www.robottino.ai/en/privacy/ — Terms: https://www.robottino.ai/en/terms/

## Support

Documentation: https://docs.robottino.ai — contact: https://www.robottino.ai/en/contact/

License: MIT
