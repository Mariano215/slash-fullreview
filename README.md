# /fullreview

A Claude Code skill that dispatches 10 parallel review agents across security, backend, frontend sync, jobs, integrations, perf, observability, migrations, config, and telemetry. Loops until CRITICAL+HIGH hits zero or the iteration budget runs out.

## Usage

```
/fullreview                     # full pipeline, default 5 loops
/fullreview --loops 3           # cap at 3 iterations
/fullreview --scope security    # single-domain, still looped
/fullreview --scope backend,jobs
/fullreview --no-fix            # report only, no edits
/fullreview --fast              # skip the 5 extra domains
```

## What each run does

1. Announces the loop plan (max iterations, scope, exit condition)
2. Captures a baseline (typecheck + tests) before touching anything
3. Dispatches up to 10 review agents in parallel (one per domain)
4. Prints a status line after each loop:
   `[loop X/N] CRITICAL: M  HIGH: P  MEDIUM: Q  LOW: R | fixes applied: F | exit met: yes/no`
5. Fixes CRITICAL/HIGH issues in the coordinator session
6. Re-runs typecheck + tests after each fix batch
7. Loops until CRITICAL+HIGH = 0, or budget exhausted
8. Prints a final report and writes `.reviews/summary.md`

## Review domains

| # | Domain |
|---|--------|
| 1 | Security / auth / permissions / tokens |
| 2 | Backend routes + DB code quality |
| 3 | Frontend-backend contract sync |
| 4 | Background jobs + scheduled tasks |
| 5 | External integrations + API clients |
| 6 | Performance + resource leaks |
| 7 | Observability + logging |
| 8 | Migration + schema safety |
| 9 | Config + env validation |
| 10 | Telemetry + event tracking |

## Loop format

Follows the /repro bounded iteration protocol:

- Announces plan before starting
- Status line after each iteration with counts and exit state
- Final report with per-loop breakdown and remaining issues

## Installation

Copy SKILL.md into ~/.claude/skills/fullreview/, then use /fullreview in any Claude Code session.

```bash
mkdir -p ~/.claude/skills/fullreview
curl -o ~/.claude/skills/fullreview/SKILL.md \
  https://raw.githubusercontent.com/Mariano215/slash-fullreview/main/SKILL.md
```

## Output artifacts

Written under .reviews/ in your project root (add to .gitignore):

- .reviews/loop{N}-findings.md -- consolidated findings per loop
- .reviews/loop{N}-fixes.md -- fixes applied in that loop
- .reviews/summary.md -- final cross-loop summary

## License

MIT
