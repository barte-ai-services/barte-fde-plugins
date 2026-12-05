# Reacting to an event

The client's story is a chain of events: an e-mail arrives, a payment lands, a
date passes. The demo is believed when it reacts to the event in front of the
client, not when it shows the result of a reaction that already happened.

There are four ways to react. Pick by how fast the reaction must be and whether
someone has the cockpit open.

| Mechanism | Latency | Runs when | Confirmed |
|---|---|---|---|
| the cockpit watches a connector | seconds | the presenter has the cockpit open | built; see below |
| a cloud routine on a schedule | 1 hour at least | always, until its end date | yes |
| a cloud routine run now | about 15 seconds | someone triggers it | yes |
| a webhook trigger | seconds | an external event fires | GitHub events only; others not confirmed |

## In the meeting: the cockpit watches

The page registers `watchTool` on the connector that receives the event, with a
`refetchInterval` of 20 to 30 seconds. For e-mail:

- watch `search_threads` with `subject:demo-<client> newer_than:2d`;
- for each thread not yet in the `inbox` collection, read it with `get_thread`;
- ask `sample.json` to classify it, match it to a case and decide, with the
  client's rules in the prompt;
- write the result to `inbox` and a line to `log`. The counts and the queue move.

Only the **owner's** view processes events, so two open views never handle the
same e-mail twice. Other viewers see the result through the database.

In the meeting: the presenter (or the client, from their phone) sends an e-mail
with the subject tag. Within half a minute it appears under **Chegou agora**, with
what the agent understood and what it did, or why it stopped.

## Between meetings: the routine

A cloud routine created with `RemoteTrigger` runs the same reading on a schedule.
What the first test confirmed (2026-10-06):

- the routine reaches the cockpit's database with `ArtifactData` (allow
  `ToolSearch` and `ArtifactData` in `allowed_tools`);
- it posts to Slack through a connector attached in `mcp_connections`, with the
  connector's id as `connector_uuid` and its URL; the tool appears as
  `mcp__Slack__<tool>`;
- a run took 11 seconds from start to result.

A schedule's minimum interval is one hour. For a reaction in seconds between
meetings, there is no confirmed path yet: do not promise one.

## During the call, on demand

`RemoteTrigger` with `action: "run"` starts the routine now. Use it when the
cockpit is not open, or to show the morning run live.
