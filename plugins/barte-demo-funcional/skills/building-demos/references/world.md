# Planting the world

The world is what the agent works on: the documents, the e-mails, the charges and
the starting rows. It looks like the client's and contains none of their data.

## What to plant

Size it to the moment of impact, not to the client's real volume. A good default:

- **8 to 15 cases** that flow through the moment end to end;
- **3 to 5 of them are stops**, each with a different reason;
- **2 or 3 arrive later**, released by the routine on its next runs, so the
  client sees new work appear after the meeting.

## Where each kind goes

| Kind | How it is planted |
|---|---|
| a document (invoice, slip, contract, report) | generated as a file with a text layer and uploaded to `Demos/<client>` in Drive |
| an e-mail that "arrives" | sent with Resend to the demo inbox, with the document attached, subject and sender in the client's vocabulary |
| a charge, customer or payment | a row in `records`, shaped like the gateway's export, until a connector that holds its own key exists |
| an ERP record with no connector | a row in the cockpit's database, collection `records`, shaped like the ERP export the client described |
| a case's state | a row in the collection `cases`, written by the seed and then only by the agent |

`../../building-pocs/references/realness.md` is the standard for the documents: the
right kind of file, valid identifiers, and the stop's cause written into the
document itself.

## Deriving the stops

A stop is a consequence of a fact, never a flag. Write the fact first, then let the
rule find it. Examples for receivables and payables:

| Fact planted | The agent stops because |
|---|---|
| the slip's amount differs from the order by 3% | divergence above tolerance |
| a supplier's bank details changed in the last e-mail | possible fraud; a person confirms |
| the same invoice number arrived twice | duplicate |
| a customer is 60 days overdue with a history of paying | renegotiation is a commercial decision |
| a value above the approval limit the client mentioned | above authority |

## The manifest

Write `<client>-manifest.json` in the builder's scratch folder as you plant: for
every item, its kind, where it lives (Drive file id, Gmail message id,
database path) and whether it is released now or by the routine. The reset reads
it to return everything to the opening state, and switching off reads it to
clean up.
