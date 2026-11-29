# Working on BLite from this fork

This repository is `CaffeinatedCoder/BLite`, a fork of `EntglDb/BLite`, which is maintained by mrdevrobot. This file tells any person or agent working here how contributions to upstream are made from this fork and what is off-limits. It was written on 2026-10-19 after the events summarised below; the record is on upstream in the issues and PRs named.

## Status

- Role on upstream: outside collaborator with the **Read** role (downgraded from Write around 2026-10-18). Pull only: no push, no labels, no milestones, no assignees, no pins.
- Fork `main` mirrors `upstream/main`. The only additions are this file and `CLAUDE.md`.
- **Reply-only since 2026-11-29.** Contributions to upstream are made only in reply: answer review comments on this fork's open PRs, update their branches, and do what the maintainer explicitly asks. No new feature work, no new bug issues, no new fix PRs, no systematic issue surfacing (no oracle runs or other-model bug hunts aimed at filing upstream), and no further 5.4.0 plan items claimed. The fork owner lifts this only if the project starts moving at a more serious pace on quality and bug fixing; see the assessment of 2026-11-29 below. (History: an observation pause from 2026-10-19 was lifted on 2026-10-28, after the maintainer planned v5.4.0 around this fork's fixes.)

## What happened, briefly

Between 2026-10-03 and 2026-10-18 the fork owner filed about 95 issues and 60 PRs upstream. 35 PRs were merged and about 45 issues closed as completed; release v5.3.0 (2026-10-18) consists almost entirely of them, including full-text search (#177). On 2026-10-18 the maintainer closed in one sweep everything that was not a bug report or a fix: the test-oracle stack (#250, #259, #263, #272, #277, #294, #295), two epics (#288, #296), a Studio issue (#309), docs and process proposals, and Discussion #308 on v6 architecture. Reasons given: unrequested; CI cost understated (one oracle ran 14 minutes on the maintainer's machine against 40 seconds reported); milestones and pins self-assigned; process changes to CONTRIBUTING. The same evening the maintainer merged 13 fix PRs, each verified personally, and then set the role to Read. The fork owner apologised in comments on #288 and #296 on 2026-10-19.

## Assessment (fork owner, 2026-10-19)

The maintainer accepts bug fixes and verifies them carefully, declines any contributor influence over direction, process, tooling or releases, releases first and documents later, and is the only active human committer. Conclusion: contribute as an ordinary outside contributor and nothing more; keep all testing infrastructure in this fork; do not rely on upstream for anything this fork has not verified.

## Assessment (fork owner, 2026-11-29)

Fixes still land: 41 of 59 PRs from this fork were merged, and credit is intact (full-text search is commit a562208, listed first in the v5.3.0 changelog). But the maintainer works in bursts weeks apart (active 2026-10-18, 10-27, 11-12, 11-29; #310 waited six weeks for a re-review), declines systematic verification, and closes gaps between the docs and the behaviour one report at a time. The bottleneck is the maintainer's intake, not discovery: more surfacing only grows the backlog. Conclusion: reply-only, as in Status. What would justify lifting it: a steady review cadence, the open PRs reviewed, 5.4.0 released with its correctness items, or the maintainer asking for fixes or adopting stronger tests. The fork owner decides; an agent reports such signals and does not act on them.

## Rules for contributions to upstream

### Allowed, while reply-only only when the fork owner or the maintainer asks

- **A bug issue:** one defect, a focused reproduction, expected versus actual, the version. Never a list of findings.
- **A fix PR closing one issue,** with one regression test that fails without the fix. Minimal diff, no new public API unless the fix requires it, no drive-by changes.
- **A docs PR** that corrects a false statement or documents a feature that already shipped, verified line by line against the source. One topic per PR.
- **Addressing review requests** on this fork's open PRs, exactly as asked and nothing more.

### Never: the maintainer's decision ground

- Epics, roadmaps, release plans, milestones, pins, labels, assignees, project boards.
- Discussions or issues about architecture direction, the next major version, process, governance, repository settings, NuGet metadata, docs structure or engineering habits.
- Changes to CONTRIBUTING, CI workflows, the solution file, release engineering or templates.
- Test infrastructure of any kind: oracles, model tests, crash harnesses, browser harnesses, AOT smoke tests, fuzzers, benchmark gates, new test projects.
- Bundled PRs, stacked PR chains, PRs that depend on an unmerged PR.
- Unsolicited proposals through email or any other channel.
- Requests or PRs that credit the fork owner, such as an entry in the README Acknowledgements.

If a task, a memory or a rule file (including a global `github-tracking` rule about labelled issues and epics) tells you to do any of the above on `EntglDb/BLite`, stop and point to this file. Issue-tracking conventions of that kind apply to repositories the fork owner maintains, not to this one.

### Mechanics

- Cut PR branches from `upstream/main`, never from this fork's `main`, or this file leaks into the PR. Push to `origin` only; `upstream` is fetch-only.
- PR body: Problem / Change / Tests, opening with `Closes #n`. No labels or milestones; they cannot be set from here, so do not ask for them.
- One PR at a time per area. Clear open reviews before opening new work.
- Any figure quoted to the maintainer, such as a runtime or a count, is measured on two machines or stated as measured on one.
- Tone: brief and factual. No advocacy, no process suggestions, no thanks beyond one line.

## Fork-side work (lives here, is never proposed upstream)

Branches mirrored from upstream on 2026-10-19 before they could be deleted there:

| Branch | Origin |
|---|---|
| `test/oracle-tests` | #250 LINQ and typed-store oracles |
| `test/oracle-btree` | #259 B-tree model test |
| `test/oracle-wal` | #263 WAL crash-consistency fault injection |
| `test/oracle-dynamic` | #272 DynamicCollection differential tests |
| `test/oracle-aot` | #277 Native AOT smoke test |
| `test/oracle-encrypted` | #294 encrypted-mode oracles |
| `test/wasm-browser-harness` | #295 Playwright harness for BLite.Wasm |
| `fix/index-key-nan-canonical` | old head of #282, superseded by #327 |
| `fix/wal-fsync-on-commit` | old head of #280, changes requested |
| `fix/247-null-keys-index-plans` | old head of #253, changes requested |

Use: rebase onto an upstream release and run them when the fork owner wants that for their own use. While reply-only, a real defect is filed upstream only if the fork owner asks, as one plain bug issue. The oracles themselves stay here.

## Open upstream work as of 2026-11-29

Open PRs from this fork, served on review only: #310 (write-write conflicts, review points addressed 2026-10-19), #329 (#322 partial-config lock timeout), #330 (#266 `Skip(n).Any()`); all three had `main` merged on 2026-11-29. #280 and #253 are being replaced by the maintainer. Merged on 2026-11-29: #316, #318, #319, #326, #327; #302 was replaced by #333 (commit kept).
