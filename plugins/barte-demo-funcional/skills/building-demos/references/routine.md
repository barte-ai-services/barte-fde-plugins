# The routine

The routine is the agent working when nobody is watching. It is a cloud routine
created with the `schedule` skill, in Barte's account.

## Schedule

- Weekdays, early in the client's morning (default 08:00 in their time zone), so
  the alert is the first thing they see.
- An **end date**, 14 days after the meeting by default. The builder can extend
  it; nothing runs without one.
- During the meeting, run it by hand once, live.

## What one run does

Write the routine's prompt as a complete instruction, since it has no memory:

1. Read what arrived since the last run: the demo inbox (`subject:demo-<client>`),
   the client's Drive folder, and the `inbox` collection, so nothing the cockpit
   already handled is handled again.
2. Release the next items the manifest marks for this run, if any.
3. For each new item, read the document, apply the rules from the discovery page,
   and write the case to `cases` with the fields read, the source and the outcome.
4. Act on what it resolved alone (mark as conciliated, send the reminder through
   Resend) and log each action in `log`.
5. Post one alert in `#demo-<client>` with the day's summary and the stops.
6. Stop after the end date: post a closing message and do nothing else.

The rules come from the discovery page, copied into the prompt. The routine does
not improvise a rule the client never stated.

## The alert

One Slack message per run, in Barte's voice, Brazilian Portuguese:

- the headline: what was resolved and what needs a person, with counts and value;
- up to three stops, each with the reason in one line;
- one link: the cockpit.

No message when nothing arrived and nothing is waiting. Silence is better than a
heartbeat.

## Creating it

Use `RemoteTrigger` (the `schedule` skill explains the body). What the first test
confirmed is in `references/reactions.md`: allow `ToolSearch` and `ArtifactData`,
attach each connector in `mcp_connections`, and run it once by hand before the
schedule takes over.

## Checking it

After creating the routine, run it once and show the builder: the Slack message,
the rows written in `cases` and `log`, and the routine's next run time. A routine
reported as created but never run is not done.
