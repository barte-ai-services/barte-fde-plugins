# Mapping the client's systems to connectors

The demo runs on connectors. This step reads which ones the builder already has,
finds the ones the client's story calls for, and puts a Connect button in front of
the builder for each one missing. It is interactive on purpose: the builder sees
the map being drawn and decides what to add.

## 1. Read what is installed

Call `list_connectors` (the `mcp-registry` server). It renders the builder's
connectors as a card. Then, for each connector the demo will use, run one
harmless read and note connected, needs re-auth, or missing.

## 2. Search from the story, not from a list

Take every system and event from the discovery page ("recebo o comprovante por
e-mail", "a nota sai do Bling", "o extrato vem do Itaú") and search the registry
with `search_mcp_registry`, in English keywords plus the Brazilian product names:

| The client said | Search for |
|---|---|
| e-mail arrives with a document | `email`, `inbox` |
| ERP, invoices, receivables | `erp`, `invoice`, `receivables`, the ERP's name (Bling, Omie, Conta Azul, TOTVS) |
| bank statement, Pix, slips | `bank`, `pix`, `boleto`, `open finance`, the bank's name |
| payments, charges | `payments`, `billing`, the gateway's name |
| chat approvals | `slack`, `teams`, `whatsapp` |
| spreadsheets | `spreadsheet`, `drive`, `excel` |

## 3. Filter before suggesting

The demo sells Barte. A connector card is a recommendation, so it never points at
a competitor. Before suggesting anything, check each result against Barte's own
connector catalogue: the "Conectores" table in the `arguing-the-platform` skill's
`references/guia.md` (plugin `barte-sales-arguments`).

| The result is | Do |
|---|---|
| a payment gateway, billing or charging platform (Asaas, iugu, Stripe, Mercado Pago and the like) | never suggest it. In the demo, payments are **Barte's gateway**, simulated as database rows and named as such on screen |
| an AI agent, automation or workflow platform | never suggest it |
| a system in Barte's catalogue (Conta Azul, Protheus, SAP, Vindi, Pagar.me, Google Drive, Slack, e-mail) | suggest it; say that line 2 connects to the same system |
| neutral tooling outside the catalogue (Gmail, Notion, Linear) | suggest it as demo infrastructure |
| a system the client already uses that is outside the catalogue (Bling, Omie) | suggest it only if the client named it, and tell the builder it becomes a new connector in line 2 |

When the client uses a competitor today, it appears in the story as "o que vocês
usam hoje" and its role in the demo goes to Barte. Do not connect it, even in a
test account.

When unsure whether something competes, ask the builder before showing the card.

## 4. Suggest, then wait

For every result that fits and is not connected, call `suggest_connectors` with
its `directoryUuid` and one generic keyword (`receivables`, `inbox`). The card has
the Connect button; the skill cannot start the authorisation itself. Say which
part of the story each one plays, and continue with a stand-in when the builder
declines.

## 5. Choose the stand-in when there is no connector

| Situation | Stand-in |
|---|---|
| the system has no connector | rows in the cockpit's database, shaped like its export |
| the connector exists but only for production | do not connect it; rows in the database |
| the connector needs a credential on every call | do not use it from the page or the routine; see below |

## Known connector behaviour

- **Asaas** is a payment gateway and competes with Barte's. It is connected in
  Barte's account (an OpenAPI proxy that stores no key), but it never takes part in
  a demo.
- **Gmail**: `search_threads` with a subject tag (`subject:demo-<client>`) finds
  the demo's mail; `get_thread` with `messageFormat: PLAIN_TEXT` gives the body.
- **Slack**: `slack_send_message` cannot post to a Slack Connect channel. Alerts to
  the client go to a Barte channel the client is invited to, or by e-mail.
- **Bling** exists in the registry (receivables, payables, NF-e). It is not in
  Barte's catalogue: suggest it only when the client uses it, with a test account.

Add to this list what each new demo learns.
