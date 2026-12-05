# The demo environment

Every demo runs inside Barte's Claude account, on accounts that exist only for
demos. Nothing a demo writes can reach a real customer, a real bank or a real
Barte channel.

## The accounts

| Piece | Demo account | Per client |
|---|---|---|
| Gmail | the demo inbox | a label `demo/<client>` |
| Google Drive | the shared folder `Demos` | a folder `Demos/<client>` |
| Slack | Barte's workspace | a channel `#demo-<client>`; the client joins as a single-channel guest only with the builder's yes (the connector cannot post to a Slack Connect channel) |
| Resend | the demo sending domain | sends only to the demo inbox or to addresses the builder names |
| Linear / Notion | a demo team or teamspace | a project `<client>` |
| Artifact | Barte's claude.ai organisation | one cockpit per client, private until shared |

If an account in this table does not exist yet, stop and tell the builder which
one is missing. Do not substitute a personal or production account.

## Checking the connectors

Before building, run one harmless read on each connector the demo needs, and
report a table: connector, connected or not, what the read returned (counts, not
contents). Examples of harmless reads:

- Gmail: `search_threads` for the client label.
- Drive: `search_files` for the client folder.
- Slack: `slack_search_channels` for `demo-<client>`.

A connector that is not authorised is authorised by the builder in their claude.ai
connector settings. The skill cannot start that flow. Say which one and wait.

## Payments are Barte's

Charges, payment links and receipts in a demo are Barte's gateway, simulated as
database rows. Do not use another gateway's connector, even the ones connected in
Barte's account (`references/connectors.md`).

## Routines

Cloud routines (the `schedule` skill) run in Barte's account with the connectors
of the person who created them. A desktop scheduled task runs only on the
builder's own computer and stops when it sleeps: do not use one for a demo the
client is watching.
