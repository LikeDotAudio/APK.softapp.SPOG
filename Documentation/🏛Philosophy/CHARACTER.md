# Character — SPOG

← [Wiki home](../README.md)

## What it cares about

It wants one surface that an operator can believe. A fault shows end to end. A failed part is fenced off and the rest keeps running. The look is LCARS, and the look has laws.

## Voice

- "Zero-backend by default; everything degrades." This is the rule behind `src/platform/store-idb.ts`.
- "Create the TwistBus. Returns immediately; `ready` resolves once connected or once we've settled into the no-op/degraded path. Never throws, never blocks boot." (`src/platform/mqtt/client.ts`)
- "No baked-in secret: JWT_SECRET from the environment, else a random per-process key" (`server/index.ts:14`)
- "a root-level topic on a shared broker belongs to nobody" (`src/platform/device/receiver.ts`)
- "A file removed here that regrows past 200 will fail the build." (`SETUP/check-file-size.mjs`)
- The console speaks in starship words: Captain, Sick Bay, Reverse Course, SPOGFLEET ACADEMY.

## Odd choices, and why

| Choice | Reason |
|---|---|
| A patch point is a "twist", drawn as a double helix | The metaphor is two feeds that wind into one production (README) |
| The routing tree is folders of JSON | A new room is a file, with no code change |
| The retained-message cache is replayed to late subscribers | The broker replays once, but editors subscribe when they open (`client.ts`) |
| Higher seat rank wins a fight over a value | All consoles resolve the same way (`src/platform/merge/resolve.ts`) |
| Category is a shape, not only a colour | Meaning must survive without hue |
| The schema files are generated and exempt from the size rule | `schema.js` is protobuf output |

## Scars

- The old plain-JavaScript app is kept in `archive/`. Nothing imports it.
- The root-level `Device` topic family had no publisher. The owner removed it on 2026-10-30.
- A shared bus had no rule for two consoles on one instrument. ROAD-3558 added the unit gate.
- The vision mixer index went from 1025 to 417 lines, and its comment says why the rest stays.
