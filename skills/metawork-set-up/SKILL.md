---
name: metawork-set-up
description: Use when a user wants to set up a new Meta Work Group for a specific subject — walking them through pick-a-scope (Horizons of Focus + System Strata + Vertical Development Stage), name-the-subject, optional parent-group nesting, and the GTD Natural Planning Model (purpose, vision, scenarios, goals, polarities, systems, measures, brainstorm, organize, next actions), then producing the artifact in the user's configured backend (OmniFocus or markdown). For OmniFocus area-level groups, uses the Overview (X) project naming convention. Reads ~/.metawork/config.json for backend; accepts --state-dir to override.
status: v0.1-stub
---

# metawork-set-up

> **Status:** v0.1 stub. Implement against the markdown backend first
> (Phase 3 in the build order), then the OmniFocus backend (Phase 5).
> **Implemented:** step 9, ontology validation of the markdown group this
> skill writes (issue #39, ADR-0008). The rest of the method is still prose.

## Purpose

Create a new Meta Work Group end-to-end: scope axes, subject, parent (if
nested), the full GTD Natural Planning Model walk-through, performance &
health monitoring setup, habits — persisted to the user's backend.

## Inputs

- Subject (prompted if not provided)
- Scope axes:
  - `horizons_of_focus` (controlled vocabulary; see `CONTEXT.md`)
  - `system_strata` (controlled vocabulary)
  - `vertical_development_stage` (controlled vocabulary)
  - Optional: `cynefin_domain`, `neurological_level`
- Life domain (filesystem path or OF folder)
- Optional: parent group reference (for nesting)
- Backend override: `--state-dir` (overrides `~/.metawork/config.json`)

## Outputs

- Markdown backend: a `.md` file at
  `<state-dir>/<life_domain>/<subject>.md` conforming to
  `lib/schema/metawork-group.schema.yaml`.
- OmniFocus backend: per `lib/backends/omnifocus.md` — area-level groups
  produce `Overview (X)` projects with tagged Meta Work action group; other
  altitudes per the altitude→container mapping in ADR-0005.

## Method

1. **Bootstrap config** if `~/.metawork/config.json` doesn't exist — prompt
   for backend + location, write the file, confirm. See `lib/config.md`
   for the schema and precedence rules.
2. **Pick scope** — walk three first-class axes one at a time, with definitions
   and reasonable defaults. Optional classifiers offered last.
3. **Name subject + life domain** — free-text subject, filesystem-path or
   OF-folder for life domain.
4. **Nesting** — offer to declare a parent group from the user's existing
   groups in this backend (skip if none yet).
5. **GTD Natural Planning Model walk-through** — purpose & principles,
   mission & vision, scenarios (at minimum utopia + dystopia), goals &
   outcomes, polarities, systems needed, lagging & leading measures,
   brainstorm, organize (components, dependencies, environment, habits to
   change/build, fitness functions), next actions.
6. **Perspective checks setup** — the four daily Living Forward checks
   (reality, purpose, futures, goals) configured for the backend.
7. **Performance & health monitoring + habits** — capture the user's
   chosen measures and habit definitions.
8. **Persist** — write to backend per `lib/backends/<backend>.md`.
9. **Validate against the ontology** (required for the markdown backend,
   before any success message). Run:

   ```bash
   "${CLAUDE_PLUGIN_ROOT}/lib/ontology/validate-group.sh" "<path to the group file just written>"
   ```

   (`${CLAUDE_PLUGIN_ROOT}` is the plugin root; the script is
   `lib/ontology/validate-group.sh` relative to it.) It lifts the file's
   frontmatter and its `parent:` chain to RDF and runs every SHACL shape in
   the vendored metawork-ontology snapshot. Act on the exit code:

   - **0 — pass.** Continue to step 10. Set-up never passes `--at` (there
     is no decision to check yet), so the scope-axis-mismatch shape does not
     run. If the output still shows a `WARN:` block (`status: "warnings"`),
     a warning is not a failure: continue, and mention the warning in the
     step 10 summary.
   - **1 — SHACL violations.** Do **not** report success. Show the user the
     `FAIL:` block from the output as printed (file, field, value, message
     for each violation), say the group was written but does not conform,
     and offer to fix the named fields, then re-run this step.
   - **2 — input error** (e.g. no frontmatter written) or **3 — validation
     unavailable** (ontology snapshot or Python deps missing). Do **not**
     report success. Show the output, say the group was written but **not
     validated**, and pass on the fix the output names (usually installing
     `rdflib`, `pyshacl`, `pyyaml`, or `uv`).

   The OmniFocus backend has no lift yet; for it, say that ontology
   validation does not cover OmniFocus groups rather than implying it ran.
10. **Summarize** — show the user where the Meta Work Group lives, how
    `metawork-morning` will find it, and the validation result from step 9
    (the `Ontology:` line names the snapshot it was checked against).

## Hand-offs

- If the user picks `20000ft-areas-focus-responsibility` and there is no
  existing area folder/dir, prompt them to create one before continuing.
- If the user describes a subject that sounds like an existing pillar
  (e.g., "Polarity Management"), redirect to `metawork-scholar` first.
- If the user struggles with the developmental-altitude axis, offer
  `vertical-development-scholarship` for a deeper exploration.

## When invoked as /metawork:metawork-set-up

The arguments the person typed follow the name.

If no subject is provided, the skill should prompt for one.
If `~/.metawork/config.json` doesn't exist, the skill should bootstrap it
before doing anything else.
