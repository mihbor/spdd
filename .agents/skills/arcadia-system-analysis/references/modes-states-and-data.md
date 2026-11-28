# Modes, States, and the Data Model

This is the project-owned Arcadia reference for dynamic behavior and typed exchange data. It is a
short paraphrase of the upstream methodology, not a copy of the upstream skill.

## Mode vs state

Use the **chosen-vs-undergone** test:

- **Mode** = a chosen or commanded functional configuration. The expected function set changes;
  transitions are decisions or functional events. Examples: production mode, paused, maintenance.
- **State** = a condition the system undergoes. External conditions or physical changes drive it.
  Examples: loading, mission complete, degraded performance.

Rules:

- Keep modes in a mode machine and states in a state machine. Do not nest modes inside states or
  states inside modes.
- One current mode per machine; multiple machines may run in parallel (for example production mode and
  pause).
- Every mode must list the leaf functions available in it. A mode with no function list is
  incomplete.
- A state lists the functions available while it holds; a terminal state may list only review,
  save, or presentation functions.
- Record the classification in the definition doc as `Mode:` or `State:`.

## Current Space Forward mapping

- `running`, `paused`, and `accelerated` are **modes** in a parallel control machine: the player
  commands them and the available function set changes.
- `loading`, `operational`, `depositDepleted`, and `runComplete` are **states** in the lifecycle
  machine; they are undergone, not chosen.
- No requirements-model state machine exists yet. When `sysml/requirements/` gains one, map its
  states to this classification explicitly and record the 1:1 correspondence; do not rename or
  duplicate the requirements machine without an intent-record amendment.

## Data and exchange items

- Exchange items are `item def`s; ports are typed by them. Do not put structured payloads in bare
  `String` attributes.
- Closed sets become `enum def`s (resource kind, deposit accessibility class, production mode,
  build order, mission phase, command kind).
- Use `attribute` for scalar/enumerated data. Use `ref` for item-typed payloads and collections.
- A payload that is genuinely opaque (for example a serialized save body or a raw browser event)
  must say so in its doc and name the intent record or requirement that justifies the opacity.
- Interfaces group exchange items through typed ports and connections; do not hand-specify payload
  fields in the interface itself.
- Reuse an SA item type in LA/PA rather than redefining the same concept. Add only layer-specific
  fields that the layer actually needs.

## Review checks

- No nested mode/state machines; no mixed mode/state machine.
- Every mode has an availability list; every state has a defined exit or terminal condition.
- Every port references an item definition; every interface groups at least one exchange item.
- No stringly-typed command, configuration, save, or victory payload.
- Opaque payloads have a named justification.
- The Arcadia classification and the requirements-model encoding are mapped explicitly.
