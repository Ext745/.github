# Documentation review

Every repo gets this review **before it goes public, before each release, and after a large
feature**. The agent works through it; the human decides the open points it raises. It exists
because a README written along the way ends up describing how the work went, not what the code
does, and claims drift away from the evidence.

The result is a set of commits on a branch and a short list of open points for the human. Nothing
is pushed until the human has read it.

## 1. The README is about the code

Readers should learn what the project does and how to use it, not how it was made. In this order,
leaving out what doesn't apply:

1. **What it is**: one paragraph, what it does and for which hardware or software.
2. **Maturity line**: `**Maturity:** ... · **Tested on:** ... · **Soak time:** ...`, and a
   link to `STATUS.md` for the current state.
3. **Supported targets**: one table if there is more than one board, device or platform. A repo
   with several parts is **one project with one README**, one column or section per part.
4. **What it fixes**: each item starts with what a user of the original sees (the symptom), then
   what changed. Say what it is compared with (the stock firmware, upstream, our own earlier base).
5. **New features**.
6. **Reusable parts**: code others can take on its own (drivers, libraries, tools, simulators),
   with its licence. Work that is useful outside the project is named here, not buried.
7. **Build, install, run**: the minimum steps, per target, and the target hardware in a line or
   two, with a link to `docs/hardware.md` (or the per-target docs).
8. **Tests**: a summary by duration and count (hours, cycles, runs, failures), with a link to
   `TESTING.md`.
9. The "How this project is built" section, a **documentation table** (the repository map),
   a short **roadmap**, the **licence** and **credits**.

The project template's README has a placeholder for each of these.

## 2. How it was made goes in separate docs

| Content | Where |
|---|---|
| Test approach, rigs, soak log, criteria, results, how to rerun them | `TESTING.md` (root, one file) |
| Development approach, clean-room or sourcing rules, AI use | `docs/development.md` (or the central APPROACH.md) |
| Facts found that aren't in the datasheets or specs | `docs/findings.md` (or a topic name) |
| History in order, including dead ends | `docs/journey.md` |
| Decisions and why | `docs/decisions/` |
| Superseded plans and notes, kept as written | `docs/history/`, each with a banner saying what changed since |
| Abandoned code and raw experiments | `lab/` |
| Per-target detail (pins, protocols, settings) | `docs/<target>.md` or `docs/boards/` |
| What is planned | `docs/roadmap.md` |

Bench steps for the person at the bench belong in the testing doc, not the README. Folder READMEs
are short indexes of the folder's files.

## 3. Dates

A date says nothing to a reader a year later; a duration, count or rate does.

- **No dates as status** anywhere in the README or the user-facing docs ("Status (2025-03-01)",
  "reviewed on ...", "PASS 2025-03-01").
- Give **durations and counts** with every result instead.
- Dates belong only in `docs/journey.md`, `CHANGELOG.md`, decision records, the `STATUS.md`
  "Updated" stamp, the log tables in `TESTING.md` (soak log, session log), and record IDs (folder
  names such as `validation/soak-2025-03-01`).

## 4. Inventory: nothing left out

Before writing, list what the project actually contains: go through the git log, the test and
validation records, `tools/`, `examples/` and every subfolder. Each piece of work that matters to a
reader is in the README or a linked doc: fixes, features, reusable parts, tools, simulators,
findings. Missing work is as wrong as an overclaim.

## 5. Every claim checked against the evidence

Read the code or the record behind each statement before keeping it. The common slips:

- **Compared with what.** A fix to the original vs a fix to our own earlier code. Only the first
  is "what it fixes".
- **Confirmed vs observed.** "The stock firmware does the same" needs a run on the stock firmware.
  Otherwise say "seen under ours only, not yet checked".
- **Words that promise too much:** "drop-in", "every", "never", "all", "the build checks",
  "supported". Each needs the code or a test that shows it.
- **Whose error.** A wrong label or value: the datasheet's, a tool's, or ours? Check before
  naming anyone.
- **Measured vs assumed.** Numbers come from a record; name the record in the testing doc.
- **Current.** Test results from an early build are marked as such.

## 6. Stale and contradicting material

- Docs that contradict the current project are moved to `docs/history/` with a banner, or fixed.
- No references to files, sections, targets or anchors that no longer exist.
- Comments in code and scripts that point to moved docs are updated.

## 7. Links and dependencies

- Every relative link resolves (`make prepublish` warns on broken ones).
- Links into private repos, and anything needed to build or run that lives in a private repo, are
  listed as open points before the repo goes public.

## 8. The human decides

Raise these as open points instead of settling them: how the project is positioned and named,
how AI use is described, which roadmap items are commitments, release scope, and anything said
about other people's projects. Write them as open in the docs until decided.

## 9. After the review

- The build and the tests still pass (scripts and comments may have been edited).
- `make prepublish` passes, or its findings are listed.
- Report to the human: what changed, every claim that was corrected, and the open points.
