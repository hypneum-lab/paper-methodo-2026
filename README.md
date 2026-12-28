# Freeze, guard, null, amend

A working draft from Hypneum Lab.

> *Freeze, guard, null, amend: what a one-person open lab learned from
> preregistering computational experiments with AI-agent assistance.*

![Methods note · Frozen record / Dated amendment. What was known when the original decision was made?](docs/assets/hypneum-overview.svg)

[Follow a case from the freeze to the correction](docs/hypneum-agent-handoff-2026-12-27.md)

## Status and scope

The manuscript is a working draft. Its header records the original
arXiv target (cs.LG, cross-listed stat.ME) and the later Journal of Trial
and Error target. These were the targets at the time. The dates do not document a submission.

The note follows a preregistration chain through its implementation,
costs, failures and errata. The case-study window is 2026-10-30 00:00
to 2026-10-31 12:00 CET. For M5, the corrected plan covers 50/96
configurations and awaits an instrumented rerun. The manuscript still
says “FAILED (50/60)”. That count conflicts with the plan and needs a
correction. The examples do not establish their scientific hypotheses.

## Files and evidence

- [`paper/manuscript.md`](paper/manuscript.md) — English working draft.
  Remaining `TODO:` markers identify unfinished sections and captions.
- [`docs/plan-2026-10-31.md`](docs/plan-2026-10-31.md) — detailed plan
  validated by the PI on 2026-10-31 (French).
- [`docs/plan-2026-10-31-v2.md`](docs/plan-2026-10-31-v2.md) — independent
  review plan from that date, with corrections and open questions (French).
- [`paper/figures/`](paper/figures/) and [`paper/tables/`](paper/tables/)
  — figure and table locations.

The plans link to the source records for each example. Check those
records before citing a number or verdict. The v2 plan corrects the
M5 description above.

## Authorship and tooling

Author: Clément Saillant (Hypneum Lab). The manuscript's human-agent
setup section lists the agents and their roles.

This repository is developed by a one-person lab with AI assistants
used as tools, never as authors:

- **Claude Code (Anthropic)** assists with code, documentation,
  operations and literature search in interactive sessions driven by
  the PI.
- **Codex CLI (OpenAI, `gpt-6.1-sol` / `gpt-6-astra`)** runs
  independent review passes before a release, a pre-registration or a
  submission; the briefs, reports and verdict tables are published next
  to the reviewed material whenever a pass is run.

Every scientific claim, verdict and pre-registration decision is taken
by the PI; results are reproduced by the test suite and CI, and review
reports are evidence, not endorsements. No model is listed as a
co-author of a publication or as a co-author of a commit.

## License

Text and figures: CC BY 4.0. Code snippets: MIT.

## Agent handoff

See the [agent handoff](docs/hypneum-agent-handoff-2026-12-27.md) for process-level conclusions and rules for dated case-study updates.
