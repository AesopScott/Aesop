# AESOP Course Audit Report

**Generated:** 2026-12-24 14:17 UTC
**Status:** 🔴 ISSUES FOUND
**Errors:** 1 · **Warnings:** 30

---

## Course Registry (course-registry.json)

### Errors (1)
- 🔴 **MISSING_DIR**: eval-benchmark (dir `eval-benchmark` not found)

### Warnings (25)
- 🟡 **BOM_PRESENT**: course-registry.json starts with a UTF-8 BOM — parses fine for decoders that strip it, but some tools (strict JSON parsers, `json.loads(open().read())` without `utf-8-sig`) will reject it
- 🟡 **EXTRA_MODULES**: society has 9 files but registry defines 8 modules
- 🟡 **EXTRA_MODULES**: ai-and-education has 7 files but registry defines 6 modules
- 🟡 **EXTRA_MODULES**: ai-leadership has 7 files but registry defines 6 modules
- 🟡 **EXTRA_MODULES**: gpt-vs-claude-vs-gemini has 9 files but registry defines 8 modules
- 🟡 **EXTRA_MODULES**: ai-side-hustle-money has 8 files but registry defines 6 modules
- 🟡 **EXTRA_MODULES**: deploying-and-monitoring-ai has 8 files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: truth-detectives-ai-and-fake-info has 6 files but registry defines 2 modules
- 🟡 **EXTRA_MODULES**: voice-and-real-time-ai has 8 files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: ai-network-pentesting has 8 files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: pentesting-ai-agents has 8 files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: what-s-coming-next has 8 files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: ai-in-science has 8 files but registry defines 7 modules
- 🟡 **EXTRA_MODULES**: ai-and-the-writer-s-voice has 8 files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: ap-7 has 8 files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: ai-work-and-automation-deep-dive has 8 files but registry defines 7 modules
- 🟡 **EXTRA_MODULES**: ai-agent-risk-and-oversight has 8 files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: ai-hype-critical-thinking has 8 files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: deep-learning-for-builders has 8 files but registry defines 5 modules
- 🟡 **EXTRA_MODULES**: build-ai-workflows-no-code has 6 files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: gemini-for-college-life has 5 files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: agile-ai-side-projects has 8 files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: prompt-engineering-that-works has 8 files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: ai-in-gaming-and-interactive-media has 6 files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: is-the-robot-being-fair has 4 files but registry defines 1 modules

## courses.html

✅ No issues found.

## Electives Hub (electives-hub.html)

### Notes (1)
- ℹ️ electives-hub.html has no static BASE_COURSES array — it loads courses from `course-registry.json` at runtime (confirmed: file references course-registry.json). H-1, H-2, and X-3 checks are not applicable to this dynamic hub.

## Cross-References

### Warnings (5)
- 🟡 **NOT_IN_COURSES_HTML**: registry course "ap-7" has no link from courses.html (status: `live`)
- 🟡 **NOT_IN_COURSES_HTML**: registry course "ar-11" has no link from courses.html (status: `retired`)
- 🟡 **NOT_IN_COURSES_HTML**: registry course "ar-8" has no link from courses.html (status: `live`)
- 🟡 **NOT_IN_COURSES_HTML**: registry course "eval-benchmark" has no link from courses.html (status: `live`)
- 🟡 **NOT_IN_COURSES_HTML**: registry course "society" has no link from courses.html (status: `retired`)

---

## Summary

**1 error(s) require attention:**
1. MISSING_DIR: eval-benchmark (dir `eval-benchmark` not found)

### Stats
- Registry courses: 131 (126 live, 3 coming soon, 2 retired)
- courses.html: 21 internal /ai-academy/ hrefs checked, 123 `?course=` references
- Electives hub BASE_COURSES: 0 (dynamic — loaded from registry)
- Module files verified: 780
