# The cockpit

The cockpit is a published Artifact in Barte's claude.ai organisation. It shows the
work as it happens and is where a person decides on a stop. Load
`artifact-capabilities` and `artifact-design` before writing it: their contracts
override anything remembered here.

## Capabilities

Declare only what the page uses:

| Capability | Used for |
|---|---|
| `db` + `user` | cases, records, decisions and the activity log; who decided |
| `sample` | the agent explaining a case or proposing a decision, on a click |
| `mcp` | watching the inbox for the live reaction, opening the source document in Drive |
| `room` | presenter and client on the same case during the call |
| `comments` (`composer_only`) | the client commenting on any part of the page |

`db` rules: everyone with access reads `cases` and `log`; writes to `decisions`
need `interact`. The routine and the seed write through `ArtifactData`, never by
republishing the page.

## Layout

Three areas, in the client's vocabulary:

1. **Hoje**: counts that matter to the moment (received, resolved alone, waiting
   for you, value at stake), computed from `cases`.
2. **A fila**: cases waiting for a decision, each with the reason it stopped and
   the source document one click away.
3. **O que o agente fez**: the log, newest first, each line with what was read
   and what was decided.

A case opened shows the document next to the fields read from it, the rule that
fired, and two or three decisions. A decision writes to `decisions`, appends to
`log`, and the counts move.

## Chegou agora

The live reaction to an event sits above the queue: `references/reactions.md`
has the pattern. Declare the connector's read tools in the `mcp` manifest
(`search_threads`, `get_thread` for Gmail) and an `inbox` collection writable
only by `admin`, since only the owner's view processes events.

## The agent on the page

The routine does the work. The page's `sample` call explains and suggests; it
does not decide alone. Send it the case's rows and the rule, ask for structured
output, and show the answer with "sugestão do agente" until a person confirms.

## Who can do what

Viewers of a shared Artifact must be signed in for `db`. `mcp` bars public
sharing, `sample` is billed to the viewer and asks their consent. Whether a guest
from outside Barte's organisation can use `sample` and `mcp` is **not confirmed**.
Until a demo confirms it, plan for:

- the **presenter** drives the agent and the connectors;
- the **client** watches, decides on the queue if their access allows writing,
  comments, and gets the alerts.

Every capability resolves to `null` when the viewer cannot use it. Hide that
affordance; the page must work as a read-only view.

## The check after publishing

One pass, not a loop: `ArtifactData` `list` on each collection the page writes,
then the same read with a lower `as_level` to confirm what the rules hide. Open
the page and make one decision. Tell the builder in one line what was exercised
and what was not.

## Reset

A button visible only to the owner (`user.isOwner()`) clears `decisions` and
`log` and rewrites `cases` from the manifest. The same reset can be done from the
session with an `ArtifactData` `batch`.
