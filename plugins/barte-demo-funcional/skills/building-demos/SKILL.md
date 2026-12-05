---
name: building-demos
description: "Build a functional client demo inside Barte's Claude account, in one working session, with no infrastructure: the client's process running on Claude's own pieces. Connectors hold the world (Gmail, Google Drive, Slack, Notion, Linear, Resend, and whatever the client's story calls for, found in the connector registry and suggested to the builder), the cockpit reacts live to an e-mail that arrives, a cloud routine runs the agent on a schedule, alerts land in a Slack channel, and a published Artifact is the cockpit, with shared state, the agent's reasoning on screen and the presenter and client looking at it together. Use it when a deployment strategist or client partner asks for a demo, a first delivery to a client, 'something working for the meeting', a prototype built from a discovery call, or wants to turn a meeting transcript into an experience the client can see running; also to resume, re-seed, extend, present or switch off one. This is line 1, the demo. Do NOT use it for line 2, the proof of value on Barte's platform with a backend, containers and the client's repository: that is building-pocs. Do NOT use it for a narrative deck or a static mock."
type: skill
clade: discovery
---

# Building demos

A demo is the client's own process, running, before any contract. It lives in
Barte's Claude account and is built from what Claude already has: connectors,
routines, Slack and a published page. Nothing is deployed.

The client should not only see it in the meeting. The next morning they get an
alert about their own process, with the reason, and a link to decide. That is the
experience that sells the next step.

A demo is delivered as three things that run together:

1. **the world**: documents, e-mails and records planted in the demo environment;
2. **the operation**: a cloud routine that runs the agent and posts alerts in Slack;
3. **the cockpit**: a published Artifact where the work, the stops and the
   decisions are visible, and where the presenter and the client decide together.

**The builder** is the deployment strategist or client partner driving the
session. Write to them in Brazilian Portuguese. Screen text, alerts and e-mails
are Brazilian Portuguese in Barte's voice (`writing-barte-voice`). Identifiers and
code are English.

Three things hold from the first message to the last:

- **Everything on screen exists.** A document opens, an e-mail is in the
  inbox, an alert is a real Slack message. The full standard is
  `../building-pocs/references/realness.md`; it applies here unchanged.
- **The agent stops.** At least three planted cases where it does not decide,
  each caused by a fact in the data, each with its reason on screen and in the
  alert.
- **Nothing touches a real account.** Not Barte's, not the client's. Only the
  demo environment.
- **The demo never recommends a competitor.** Payments are Barte's gateway. A
  connector is suggested only after `references/connectors.md` filters it.

## 1. Listen to the discovery

Get the discovery meeting first: Granola or Fireflies by client name, or a
transcript or notes the builder pastes. Read it whole. `references/listening.md`
turns it into one page: the process as it runs today, where it hurts, the
numbers the client said, their vocabulary, and the moment of impact in three
lines.

**Checkpoint A.** Show the page and the three lines. The builder corrects them.
Ask only what the meeting did not answer, one decision at a time.

## 2. Map the systems to connectors

Do it with the builder watching. `references/connectors.md` reads what is
installed, searches the registry from the systems and events in the story, and
puts a Connect card in front of the builder for each one missing. Then
`references/environment.md` confirms the demo accounts behind each connector.
Never work around a missing connector with a real account.

## 3. Plant the world

Follow `references/world.md`: the documents in the client's Drive folder, the
e-mails that arrive in the demo inbox, and the
initial rows of the cockpit's database. Every planted stop is derived from a fact
in a document.

Write the manifest of what was planted as you go. The reset in step 6 replays it.

## 4. Publish the cockpit

`references/cockpit.md` has the capabilities to declare, the layout, how the
agent reasons on the page and how it stops, and the one functional check after
publishing. Load `artifact-capabilities` and `artifact-design` before writing the
page.

## 5. Make it react

Every event in the story gets a reaction the client can watch.
`references/reactions.md` says which mechanism fits: the cockpit watching a
connector in the meeting, or a routine between meetings. `references/routine.md`
has the routine's prompt, the alert format and the schedule. Create it with the
`schedule` skill, run it once by hand, and show the builder the Slack message
and the rows it wrote.

**Checkpoint B.** The builder opens the cockpit and the channel, and walks the
story once: arrival, the agent's work, a stop, a decision, the alert.

## 6. Present, then let it run

`references/presenting.md` covers inviting the client, presenting with both of
you on the same page, the reset to the opening state, how long the routine keeps
running, and switching it all off.

What the client comments, asks and decides is the input of line 2. Collect it as
`references/presenting.md` says and hand it to `building-pocs`.

## Rules that do not bend

- **Never redraw the client's logo.** The client's name is plain text, or their
  official file untouched.
- **No real data and no real credential.** The client's own spreadsheet comes in
  only with the builder's explicit yes, anonymised first.
- **Every routine has an end date** and the builder knows how to stop it.
- **A command or link handed to the builder is complete.** No placeholder.
- **Say what was not verified**, in particular what a guest viewer could not do.

## Mistakes to avoid

- Publishing a beautiful page whose data is typed into the HTML. The rows come
  from the database, written by the routine or the seed.
- An agent that decides everything. Without stops there is no trust.
- A routine left running after the deal went quiet, posting to a client channel.
- Promising the client they can use the agent themselves before checking that a
  guest can (`references/cockpit.md`, "Who can do what").
- Showing the result of an e-mail that was processed before the meeting. Send it
  in the meeting and let the client watch the reaction.
- Promising a reaction in seconds between meetings. A schedule runs once an hour
  at most.

## When this skill does not apply

- **Line 2, the proof of value.** A backend, containers, the client's repository,
  publication at `<client>.poc.barte.ai`: use `building-pocs`. It accepts this
  demo and its collected feedback as its proposal.
- **A narrative deck or a mocked console** for a short meeting: no world, no
  routine, no cockpit is needed.
- **Production.** A demo whose sandbox was swapped for the client's real accounts
  is not a pilot.
