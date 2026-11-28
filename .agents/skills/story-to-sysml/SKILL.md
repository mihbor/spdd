---
name: story-to-sysml
description: Convert INVEST user stories in requirements/ into SysML v2 textual requirements in sysml/, one package per story. Use when supplementing a story with requirement defs, pinned evidence usages, satisfy links, or state/connection structure. Assumes the spec42 CLI on PATH for validation (see spec42-check).
license: ISC
allowed-tools: Bash Read Grep Glob
metadata:
  version: "1.0.0"
  author: PlanetCiv contributors
---

# Story → SysML Conversion

## Setup

- One file per story: `sysml/requirements/Story-<module>-<seq>.sysml`, one package per
  file (`<Project>Epic<NN><Topic>`). Never repeat a package name across
  files — spec42 does not merge them. This repository's project identifier is `SpaceForward`;
  the story path is the backfill track and is not used for the greenfield model.
- `private import ScalarValues::*;` always; add stdlib imports
  (`SequenceFunctions`, `ControlFunctions`, `IntegerFunctions`) as needed.

## Rules

- Doc blocks carry Given/When/Then verbatim (SPDD rule 1: preserve business
  requirements). Anything else is labeled derivation-not-story-text.
- `doc /* ... */` takes no trailing semicolon: the grammar's Documentation
  body is the comment token itself, so `*/;` is a stray `;` and Pilot fails
  with `no viable alternative at input ';'` (cascading into `require`/
  brace errors). spec42 accepts it, so only validate-sysml catches this.
- Suspicious ease is a story defect. If attributes map 1:1 from identifiers
  in the story, the story is code-shaped — fix the story, do not encode it.
- Name attributes so `owningPart.attribute` is self-describing; never
  transcribe AC verbs into bare booleans. Avoid reserved keywords as
  names entirely (`state`, `transition`, `view`, `case`, `join` fail
  with `reserved_declaration_name` — use `simulation`, `phaseChange`,
  `sight`, `situation`, `grant`); the error lists the keyword, not the
  fix. Cross-file requirement references must match the def name
  exactly — the validator reports the use site, so diff the use against
  the definition character by character; one-letter differences
  (singular/plural, e.g. `AddUp`/`AddsUp`, `Prereq`/`Prereqs`) are the
  usual cause and survive every re-read except a direct diff.
- Every approximated constraint gets a doc note: what was lost in
  formalization and where enforcement really lives (test, future `verify`).
- A constraint earns its place only if you can imagine it failing.
  Tautological `== true` flags become doc-only requirement defs: every AC
  keeps a model home for the satisfy graph, but only falsifiable bounds,
  counts, pins, machines, and links carry constraints. Prune attributes
  orphaned by dropped constraints. Both subject-without-constraint and
  empty part defs validate clean.
- The model carries requirement content, never process history: no canvas
  rounds, review findings, story-correction recounts, or corroboration
  counts. Provenance lives in the story and SPDD artifacts.
- Requirements model sources only from the stories (and their upstream epic
  text). REASONS canvases, prompts, analysis notes, and code are downstream:
  their decisions never become requirement defs directly. If a downstream
  artifact exposes a requirement ambiguity, amend the story with provenance
  first, then model the amended story; design-only choices stay in the
  canvas and, once implemented, the system model.
- Story defects get fixed by corroboration count, not hunch: grep the
  corpus for the number, weigh witnesses, prefer the side citing a source
  file (the research entry or the cited reference), fix toward it, and record
  the provenance in the story; the model states the corrected requirement
  only. Do not average conflicting witnesses.
- A satisfy witness may be imported: the link lives in the dependent's
  package, but the usage it binds can come from another file's package
  (e.g. radius visibility satisfied by a growth-package usage).
- Integer math without Real types: percents as `x*250/100`, rates
  as `(stored)/(surplus)` (exact when divisible), accumulation as
  `after == before + rate`. Re-derive per file is waste; copy the shape.
- Numbers: story numbers verbatim; invented or story-defined values marked
  as such; derivations shown step by step in plain language, no jargon.
- Story examples pin as spot-checks, never as the whole table: mark which
  examples are pinned and name the authoritative source (the research entry,
  data table, or reference) for exhaustive conformance, which belongs in
  the test that reads that source.
- Check expressibility before assuming it: the stdlib has no `pow`, so
  exponential formulas stay as pinned rows rather than calcs.

## Patterns

- Numeric AC tables become pinned part usages with explicit `redefines`
  bindings, plus one constraint over them.
- Collection properties (e.g. uniqueness) become pairwise `forAll` with
  indexed access over a part collection.
- Topological relations become a `connection def` for the relation plus
  count attributes for the universal invariants.
- Lifecycles and staged processes become `state def` states with `item`
  triggers in a state machine.
- Trace links use a requirement usage plus `by`: `requirement x : Req;`
  then `satisfy x by element;`. Cross-story links live in the dependent
  story's package via explicit single-name imports
  (`private import OtherPackage::UsedName;` — one line per name, no
  cross-package wildcards). `ScalarValues::*` stays the one wildcard.

## Consumption

- Impact analysis: `powershell -File tools/sysml-dependents.ps1 -Story
  <MMM-SSS>` lists every satisfy link touching a story (requirement,
  satisfying element, owning files). Built on `model-export`
  `satisfySource`/`satisfyTarget` peers — the graph's first reader.

## System seam

- `sysml/system/` mirrors the implementation (package per area, sourced
  with date; tracks code, never constrains it).
- When a system element must satisfy a story requirement, do NOT bind a
  system-typed witness to a story-typed subject (spec42 stays silent but
  `validate-sysml` warns conforming-types and SysIDE errors). Instead
  concretize: the system def specializes the story def
  (`System<Concept> :> <Concept>`, redefining renamed attributes), and
  the satisfy lives in the system package on the conforming witness.
  Story packages never import system definitions.
- Keep `$Order` in `tools/validate-sysml.ps1` topological:
  dependency-first, which now means system files AFTER the stories
  they concretize (not directory order).
- Editor: use the SysIDE extension (sensmetry). The "SysML v2 Editor"
  extension reports false `import target names several elements`
  diagnostics on valid models (confirmed 2026-10-24: errors persisted
  after converting all cross-package imports to explicit names, while
  both validators pass clean) — do not chase its diagnostics.
## Standing caveats

- After any story edit, grep `sysml/` for the story ID: doc quotes go
  stale and pinned values can drift from amended numbers. Re-validate.
- Validation is not a quality gate: a green check can still encode a bad
  requirement. Requirement quality (business language, no prescribed
  identifiers) is reviewed by hand.
- `spec42 check` proves a constraint well-formed, not that any data
  satisfies it. Enforcement lives in implementation tests; the model names
  the enforcement point in a `doc` note. `verify` is not expressible in
  spec42 0.63, so there is no model-side test link to create.
