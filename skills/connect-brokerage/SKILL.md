---
name: connect-brokerage
description: Help the user link a brokerage account to Claude through SnapTrade's secure connection portal, or fix a disabled/stale connection. Use when the user wants to connect a brokerage account, asks which brokerages are supported, sees no account data, or has a connection that stopped syncing.
---

# Connect a Brokerage

Get the user from "no data" to a working, read-only brokerage connection. The
connection itself always happens in the user's own browser on SnapTrade's
hosted portal — you only hand them the link.

## Workflow

1. **Check what's already connected.** Call
   `Connections_listBrokerageAuthorizations`. If the brokerage they want is
   already connected but marked disabled, that's a reconnect, not a new
   connection — say so, and still proceed with a connection link (the portal
   handles repair).
2. **Confirm the brokerage is supported.** Call `list_supported_brokerages`
   and find the user's brokerage. If they haven't named one, show a short list
   of popular options and ask which they use rather than dumping the full
   catalog. If their brokerage isn't supported, say so plainly.
3. **Generate the link.** Call `request_connection_link` (pass the brokerage
   when known so the portal deep-links straight to it). Give the user the URL
   and tell them:
   - it's **single-use and expires in about 5 minutes** — open it now;
   - they'll log in to their brokerage on SnapTrade's secure portal — their
     credentials are never shared with you or with Claude;
   - access is **read-only**: no trading, no money movement.
4. **Verify after they're done.** When the user says they've finished, call
   `Connections_listBrokerageAuthorizations` again to confirm the connection
   appears and is enabled, then `AccountInformation_listAllUserAccounts` to show
   them the accounts in its `accounts` array. Account `kind` distinguishes
   investment accounts from other account types. A brand-new connection may take a
   moment to finish its first sync — if holdings look empty, say the initial
   sync may still be running rather than declaring the connection broken.

## Boundaries

- Never ask for, accept, or relay brokerage usernames, passwords, or MFA codes.
  If the user offers credentials in chat, decline and point them at the
  connection link — that's exactly what it's for.
- If the link expires before they use it, just mint a fresh one with
  `request_connection_link`.
