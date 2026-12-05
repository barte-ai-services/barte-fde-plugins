# Listening to the discovery

The demo is built from what the client said, in the words they used. This file
turns a discovery meeting into the one page every later step reads.

## Finding the meeting

1. Search Granola (`query_granola_meetings`, then `get_meeting_transcript`) and
   Fireflies (`fireflies_search`, then `fireflies_get_transcript`) by the client's
   name and by the names of the people who attended.
2. More than one meeting: read all of them, newest last. A later meeting
   corrects an earlier one.
3. No recording: ask the builder for notes or an audio summary. Do not build from
   the client's website alone; that is a pitch, not their process.

## The page

Write it in Brazilian Portuguese, in the builder's scratch folder as
`<client>-discovery.md`, with these sections and nothing else:

| Section | What goes in |
|---|---|
| **O processo hoje** | the steps as they run today, who does each, which system or spreadsheet it lives in |
| **Onde dói** | each pain with the client's own sentence, quoted, and who said it |
| **Os números** | every number said: volumes, values, deadlines, headcount, error rates. Mark the ones the builder must confirm |
| **O vocabulário** | the client's names for things ("título", "borderô", "fatura do mês"). The screen uses these, not ours |
| **Os sistemas** | the ERP, bank, spreadsheets and tools named, and which connector stands in for each in the demo |
| **As paradas** | at least three situations where a person must decide today, each tied to a fact that causes it |
| **O momento de impacto** | three lines: what arrives, what the agent does alone, what the client decides and how fast |

## Choosing the moment of impact

Pick the moment where the client feels the change in their own day, not the one
that is technically richest. Tests:

- It happens at least weekly in their process.
- Today it costs a person's time or a missed deadline they mentioned.
- It ends in a decision the client recognises as theirs.

A demo shows one moment end to end. A second moment is a second demo.

## Mapping systems to connectors

| The client has | The demo uses |
|---|---|
| e-mail inbox where documents arrive | Gmail, demo inbox |
| shared folder, spreadsheets | Google Drive, the client's demo folder |
| billing, charges, payment links | Barte's gateway, simulated as rows in the cockpit's database. Never another gateway |
| receivables in an ERP | the ERP's connector if it is in Barte's catalogue (test account), else rows in the cockpit's database |
| internal chat for approvals | Slack, the demo channel |
| task tracker or wiki | Linear or Notion, demo space |
| outbound e-mail to their customers | Resend, demo domain |
| an ERP with no connector | rows in the cockpit's database, shaped like the ERP's export |

Name the stand-in on the page so the builder can say it in the meeting: "aqui o
gateway da Barte faz a cobrança que hoje sai do seu banco".
