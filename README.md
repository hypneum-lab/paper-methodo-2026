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
to 2026-10-31 12:00 CET. The examples do not establish their scientific
hypotheses.

**M5 failed its primary criterion (50/60).** The final pool contains all
96 configurations. The rule required three converged steps in every one
of the 60 primary cases. Ten lacked certification. The other 36 cases
were descriptive stress tests. [Section 5.1](paper/manuscript.md#51-m5-certification-failed-5060)
links the rule, the pooled records and the separate larger-budget replay.

## Files and evidence

- [`paper/manuscript.md`](paper/manuscript.md) — English working draft.
  Remaining `TODO:` markers identify unfinished sections and captions.
- [`docs/plan-2026-10-31.md`](docs/plan-2026-10-31.md) — detailed plan
  validated by the PI on 2026-10-31 (French).
- [`docs/plan-2026-10-31-v2.md`](docs/plan-2026-10-31-v2.md) — independent
  review plan from that date, with corrections and open questions (French).
- [`paper/figures/`](paper/figures/) and [`paper/tables/`](paper/tables/)
  — figure and table locations.

**Correction, 2026-12-30.** The [previous README](https://github.com/hypneum-lab/paper-methodo-2026/blob/e59f60b652b9063eb52a9b617d8286c0f6bb7b07/README.md) repeated a partial
file count from the second plan. It omitted 46 records from before
the restart. The manuscript's original M5 verdict was correct. The
secondary replay did not reopen that decision.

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
  submission. The availability of review reports varies by case.

The PI takes responsibility for the scientific claims, verdicts and
preregistration decisions. The project repositories contain their own
tests. This draft has no CI workflow that reproduces the manuscript.
Review reports document checks and disagreements. No model is listed
as a co-author of a publication or commit.

## Checking the freeze table

Run `python3 scripts/check_freeze_table.py --repos-dir /path/to/clones`
from this directory. The script compares the tag targets and tagger
dates in local clones with the historical entries in Table 1. It exits
with an error on any difference. On 31 December 2026, 25 of the 28 rows
matched. Three Dream tags pointed to different commits, with unchanged
protocol files. See the [dated comparison](paper/sections/03-chain.md#dream-tag-targets-on-31-december-2026)
before interpreting those differences.

## License

Text and figures: CC BY 4.0. Code snippets: MIT.

## Agent handoff

See the [agent handoff](docs/hypneum-agent-handoff-2026-12-27.md) for process-level conclusions and rules for dated case-study updates.
