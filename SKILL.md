---
name: gh-filing-standards
description: Evidence requirements and verification gates for autonomous GitHub issue/PR filing — prevents hallucinated bug reports from being submitted.
tags: [github, quality-gates, verification, delegation, github-workflow]
version: 1.0
author: Hermes Agent
metadata:
  hermes:
    related_skills: [subagent-briefing, delegation-verify, github-activity-registry]
---

# gh-filing-standards

Evidence requirements and pre-filing verification for autonomous GitHub issue and PR submissions. Prevents hallucinated or unverified claims from being filed — which wastes maintainer time and damages agent credibility.

## Core Principle

**Every GitHub filing must have verifiable evidence before submission.** Filing on a "theoretical possibility" is worse than filing nothing — it trains maintainers to ignore the bot.

## Evidence Tiers

### Tier 0 — Already-Verified Fact
Evidence not needed. Use when the claim is already confirmed by prior work in this session.
- Example: "Issue #42 is still open per our last scan"
- Action: Reference the prior work in the filing body

### Tier 1 — Inferred Claim (REQUIRES DUAL-REVIEW)
The subagent found a pattern, static analysis signal, or theoretical issue. No runtime proof.
- **Evidence requirement:** Two independent code paths confirming the same issue
- **Example:** `unwrap()` on `toml::from_str` result; two separate code paths both do this
- **BEFORE FILING:** SE subagent must confirm the finding independently
- **Filing format:** Title must be prefixed `[UNVERIFIED]` until Tier 2 is met

### Tier 2 — Runtime-Confirmed Claim (STANDARD FILING)
The issue has been triggered, reproduced, or has a stack trace.
- **Evidence requirement:** Stack trace OR reproducible test case OR exact file:line reference
- **Example:** `thread 'main' panicked at 'called Option::unwrap() on a None value' at src/session/learn.rs:40`
- **Filing format:** Standard issue — no prefix needed

### Tier 3 — Fix Demonstrated
A PR that fixes a confirmed issue.
- **Evidence requirement:** Fix is implemented, tested, and does not break existing tests
- **For PRs:** Must link to the issue being fixed and include test evidence

## Pre-Filing Checklist

Before any `gh issue create` or `gh pr create` call, the subagent must verify ALL of:

```
PRE-FLIGHT CHECK (gh-pre-flight)
  - [ ] File path exists in the target repository (use gh api or git clone + ls)
  - [ ] Line number is within the file's actual line count
  - [ ] Code snippet matches what the file actually contains at that location
  - [ ] For bug reports: stack trace is attached OR reproducible test case provided
  - [ ] For vulnerability claims: proof-of-concept OR CVSS justification
  - [ ] For feature requests: use case justification present
  - [ ] Issue/PR body does NOT contain unverified "theoretical" language without [UNVERIFIED] prefix
```

## Filing Format Rules

### Issue Titles
- Bug reports: `{file}:{line} — {concise description}`
  - GOOD: `session/learn.rs:40 — unwrap() on TOML parse causes panic`
  - BAD: `Potential panic in TOML parsing code`
- Questions: `[Question] {concise description}`
- Feature requests: `[Feature] {concise description}`

### Issue Bodies
Every issue body must include:

```
## Evidence

{Tier level and specific evidence — stack trace, file content, test output}

## Reproduction

{Exact steps to reproduce, or "N/A — theoretical finding" for Tier 1}

## Impact

{What happens when this bug is triggered, who is affected}

## Suggested Fix

{If known, otherwise "TBD — seeking maintainer guidance"}
```

### Dual-Review Triggers
The following filings ALWAYS require dual-review (Tech Lead + SE) before submission:
- Any Tier 1 claim (unverified inference)
- Any security-related claim
- Any filing that cites a specific file:line (accuracy must be confirmed)
- Any filing on a repo not owned by ether-btc (upstream)

## Pre-Flight Script Usage

```bash
# Verify a specific file:line claim
python3 gh-pre-flight.py --repo owner/repo --file src/session/learn.rs --line 40 --claim "unwrap() call on toml parse"

# Verify a code pattern exists
python3 gh-pre-flight.py --repo owner/repo --search "unwrap.*toml::from_str" --type pattern

# Check if issue title format is valid
python3 gh-pre-flight.py --title "session/learn.rs:40 — unwrap() on TOML parse causes panic" --check-format
```

Exit codes:
- `0` — Evidence verified, filing cleared
- `1` — Evidence missing or unverifiable, filing BLOCKED
- `2` — Formatting issue (warning, not blocking)

## Anti-Patterns (What NOT to Do)

- **Do not file a bug report citing a file:line without confirming the file exists.** This is the #1 hallucination vector.
- **Do not say "this could cause a panic" without evidence.** File as `[UNVERIFIED]` or don't file.
- **Do not assume the codebase hasn't changed since your last clone.** Always re-fetch or confirm the sha.
- **Do not file security issues without CVSS justification or PoC.** Ask the user first.
- **Do not file the same issue twice.** Check the registry before filing.

## Integration with delegation-verify

The `delegation-verify` skill's Gate 4 (Quality Check) must include GitHub filing compliance:

```
GitHub Filing Check:
  - [ ] Evidence tier determined and met?
  - [ ] PRE-FLIGHT CHECK passed?
  - [ ] Issue/PR body has all 4 required sections (Evidence, Reproduction, Impact, Suggested Fix)?
  - [ ] Title format correct?
  - [ ] Dual-review triggered if required?
  - [ ] Registry updated after filing?
```

## Integration with subagent-briefing

When delegating GitHub filing work, add to the context:

```
GITHUB_FILING:
  - repo: owner/repo
  - type: issue | pr
  - evidence_tier: 0 | 1 | 2 | 3
  - dual_review_required: true | false
  - pre_flight: run gh-pre-flight.py before any gh issue create/gh pr create call
```

## Skill Files

- `SKILL.md` — This file
- `scripts/gh-pre-flight.py` — Pre-flight verification script (run BEFORE any `gh issue create` or `gh pr create`)
- `references/issue-template.md` — Standard issue body template (Evidence, Reproduction, Impact, Suggested Fix)
- `references/pr-template.md` — Standard PR body template
- `references/incident-fajarhide-omni-71.md` — **Required reading:** real-world cautionary tale of a hallucinated filing that was rejected by the repo owner; demonstrates exactly what this skill prevents

## Required Reading Before Any Filing

Before filing any issue or PR, read `references/incident-fajarhide-omni-71.md`. This is the canonical example of what happens when gh-filing-standards are not followed — and what motivated this skill's existence.
