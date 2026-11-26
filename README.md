# Sitrep (retired)

> ⚠️ **Retired in November 2026 and no longer maintained.** The skills still install and
> run, but they will not receive fixes.
>
> For A-F grading and a ship/no-ship call on an iOS/Swift codebase, use
> [radar-suite](https://github.com/Terryc21/radar-suite) and its `capstone-radar` skill.
> It grades more of the codebase, and it adjusts its explanations to the reader, from
> plain language with defined terms for beginners to file:line references for experts.
> That reader setting replaces the two-skill split this repo used.

## What Sitrep was

Sitrep examined an iOS/Swift codebase across nine categories, verified every finding by
reading the flagged code (never by trusting a grep count), and wrote the result for two
kinds of reader:

| Skill | Reader | What it produced |
|-------|--------|------------------|
| `tech-talk` | Fluent in coding terms | A-F grades across 9 categories, a consolidated Issue Rating Table, and next steps grouped by timeline |
| `plain-talk` | Not fluent in coding jargon | A-F grades explained in plain language, with only confirmed issues reported, because a reader who cannot judge a finding's accuracy cannot tell a false one from a true one |

Shared rules lived in `skills/shared/`: `scan-discipline.md` (grep produces candidates,
not findings; no look-around regex), `session-setup.md` (opening interview, trend check,
follow-up menu) and `rating-system.md` (the rating table).

## Why it was retired

The newer grading skills in radar-suite cover the same ground in more depth and already
let the reader choose how technical the explanation should be. A third grader would
compete with them for the same requests ("grade my codebase") and give a second, different
grade for the same code.

## The part worth keeping: test the scan patterns

In August 2026 the Concurrency scan was found to have never run. Its regex used negative
lookahead, which the default Grep engine does not support. The pattern matched nothing,
exited 0, and the empty result satisfied the grading rule "0-1 confirmed findings = A".
Ten percent of the weighted grade was being awarded on evidence that was never collected.

The failure was silent and pointed toward a flattering grade, which is the worst direction
for a grading tool. Two habits came out of it, and both apply to any skill that tells an
agent to run grep:

- **Never use look-around in a Grep pattern.** Match broadly, then read each hit and
  classify it. See `skills/shared/scan-discipline.md`.
- **Execute the patterns in a test.** `tests/run.sh` extracts every `Grep pattern="..."`
  from the skills and runs it against fixtures with known-positive and known-negative
  cases, so a pattern that silently stops matching fails the suite.

```bash
bash tests/run.sh
```

The tests still pass on the final version.

## Why "Sitrep"

A military situation report states current conditions, capabilities, and threats before a
decision, and a real sitrep includes what is not known. That was the posture these skills
aimed for: a grade is only as good as the declared coverage behind it.

## History

This repo began as `xcode-workflow-skills`, a bundle of 25 skills. The two largest
families outgrew it and moved to dedicated repos:

- **Workflow and navigation audits** became
  [workflow-audit](https://github.com/Terryc21/workflow-audit), a standalone 5-layer
  audit plugin.
- **Data and correctness audits** became
  [radar-suite](https://github.com/Terryc21/radar-suite), six coordinated audit skills
  with cross-skill handoffs.

The report cards stayed, were rebuilt with tested scans and shared rules, and the repo
was renamed Sitrep in August 2026. It was retired in November 2026. `generate-tests`,
`release-prep` and `safe-refactor` were already unmaintained by then; the other skills
from the original bundle (`review-changes`, `debug`, `explain`, `run-tests`, `ui-scan`,
`security-audit`, `performance-check`, `codebase-audit`, `plan`, and others) were
discontinued earlier.

## Recommended alternatives

- **[radar-suite](https://github.com/Terryc21/radar-suite)**: codebase grading, ship
  decisions, and the data, UI-path, round-trip and time-bomb audits.
- **[Axiom](https://charleswiltgen.github.io/Axiom/)** by
  [Charles Wiltgen](https://github.com/CharlesWiltgen). Comprehensive iOS development
  skills for Claude Code: concurrency, memory debugging, SwiftUI performance,
  accessibility, build fixing, security, and much more. Highly recommended.
- **Swift Pro Skills** by [Paul Hudson](https://github.com/twostraws). SwiftData Pro,
  SwiftUI Pro, Swift Concurrency Pro, and Swift Testing Pro. Deep-dive code review and
  best practices for modern Swift development.

## License

Apache-2.0

## Author

Created by [Terry Nyberg](https://github.com/Terryc21)
