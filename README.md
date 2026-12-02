# HelloHop for Claude

HelloHop is an independent WhatsApp API for developers.

This connector gives Claude access to one WhatsApp number that you link to your HelloHop account.

Ask Claude what the latest messages in a chat say or who is in a group. Claude can read the number's status, the chats it has seen, recent messages, groups, communities and stored contact entries. Use it to summarize a long chat or draft a reply for you to review.

Claude can also check whether phone numbers you already have are still on WhatsApp. Each request takes up to 50 numbers. Checks run in the background and are spaced out, and each linked number has a daily check allowance. A long list can take hours or days to finish.

Sending messages is off by default and must be turned on deliberately. With sending on, Claude can send text, media by URL, polls and reactions from your number. It can also edit or delete recent messages the number sent. Because the messages Claude reads are written by other people, have a person approve each send.

HelloHop is not affiliated with or endorsed by WhatsApp or Meta.

## What you need

- A HelloHop account with one WhatsApp number linked. A free sandbox is available at https://hellohop.app.
- A channel API token (or an account key that starts with `hh_acct_`) and the channel ID.
- Node.js 22 or later. The plugin starts the open source `hellohop-mcp` server with `npx` (pinned to version 0.4.1).

Pricing: $25 USD per number per month, and paid numbers include the number checker. The free sandbox makes 15 live number checks per day.

## Install

In Claude Code:

```sh
claude plugin marketplace add socialgroundco/hellohop-plugin
claude plugin install hellohop@hellohop-plugins
```

Claude Code then asks for your API token, channel ID, and whether to allow sending. The token is stored in your system credential store, not in a plugin file.

## Tools

Read: `channel_status`, `list_chats`, `read_messages`, `list_groups`, `get_group`, `get_community`, `list_community_subgroups`, `get_contact`, `check_numbers` (starts a background check, sends no message).

Send (only when sending is on): `send_text`, `send_media`, `send_poll`, `react`, `unreact`, `edit_message`, `delete_message`.

Full documentation: https://hellohop.app/docs/mcp

## Sending is off by default

With sending off, no send tool is registered and the server never contacts a send endpoint. When you turn it on, every call sends a real WhatsApp message from your linked number.

Read the prompt injection caution before enabling it. `read_messages` puts text written by third parties into Claude's context. If sending is on in the same session, that text can try to instruct Claude to send messages. Keep reading and sending in separate setups, and approve every send yourself.

A failed send can still have gone out. If a send reports `delivery: "unknown"`, check `read_messages` before sending again.

`get_group` returns the participant list of a group, which enters Claude's context. Use it only with a client you trust with those member identities.

## Data

The plugin sends your requests only to the HelloHop API at `https://api.hellohop.app/v1` (or the base URL you set), using your token. It returns WhatsApp data from your own linked number into your Claude session, including message text and group member identities. The plugin itself stores nothing and collects no Claude conversation data. Privacy policy: https://hellohop.app/privacy

## Support

info@hellohop.app

## License

MIT
