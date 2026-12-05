# AESOP Course Audit Report

**Generated:** 2026-12-05 14:08 UTC
**Status:** 🔴 ISSUES FOUND
**Errors:** 1 · **Warnings:** 32

---

## Course Registry (course-registry.json)

### Errors (1)
- 🔴 **MISSING_DIR**: registry course `eval-benchmark` references `/ai-academy/modules/eval-benchmark/` which does not exist

### Warnings (29)
- 🟡 **EXTRA_MODULES**: `ai-in-society` has 9 module files but registry defines 8 modules
- 🟡 **EXTRA_MODULES**: `ai-and-education` has 7 module files but registry defines 6 modules
- 🟡 **EXTRA_MODULES**: `ai-leadership` has 7 module files but registry defines 6 modules
- 🟡 **EXTRA_MODULES**: `gpt-vs-claude-vs-gemini` has 9 module files but registry defines 8 modules
- 🟡 **EXTRA_MODULES**: `ai-side-hustle-money` has 8 module files but registry defines 6 modules
- 🟡 **EXTRA_MODULES**: `deploying-and-monitoring-ai` has 8 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `truth-detectives-ai-and-fake-info` has 6 module files but registry defines 2 modules
- 🟡 **EXTRA_MODULES**: `voice-and-real-time-ai` has 8 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `ai-network-pentesting` has 8 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `pentesting-ai-agents` has 8 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `what-s-coming-next` has 8 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `ai-in-science` has 8 module files but registry defines 7 modules
- 🟡 **EXTRA_MODULES**: `ai-and-the-writer-s-voice` has 8 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `ap-7` has 8 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `ai-work-and-automation-deep-dive` has 8 module files but registry defines 7 modules
- 🟡 **EXTRA_MODULES**: `ai-agent-risk-and-oversight` has 8 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `ai-hype-critical-thinking` has 8 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `deep-learning-for-builders` has 8 module files but registry defines 5 modules
- 🟡 **EXTRA_MODULES**: `build-ai-workflows-no-code` has 6 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `gemini-for-college-life` has 5 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `agile-ai-side-projects` has 8 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `prompt-engineering-that-works` has 8 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `ai-in-gaming-and-interactive-media` has 6 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `is-the-robot-being-fair` has 4 module files but registry defines 1 modules
- 🟡 **DUPLICATE_DIR_ID**: `ethics`, `ai-ethics` all map to directory `ai-ethics`
- 🟡 **DUPLICATE_DIR_ID**: `governance`, `ai-governance` all map to directory `ai-governance`
- 🟡 **DUPLICATE_DIR_ID**: `society`, `ai-in-society` all map to directory `ai-in-society`
- 🟡 **DUPLICATE_DIR_ID**: `building`, `building-with-ai` all map to directory `building-with-ai`
- 🟡 **DUPLICATE_DIR_ID**: `ar-11`, `performing-arts-and-ai` all map to directory `performing-arts-and-ai`

## courses.html

✅ No issues found.

## Electives Hub (electives-hub.html)

> Note: `electives-hub.html` no longer declares a static `BASE_COURSES` array; course list is loaded dynamically from `course-registry.json` via `loadCourseRegistry()`. Checks **H-1**, **H-2**, **X-2**, and **X-3** are therefore not applicable this run.

✅ No issues found.

## Cross-References

> Checks **X-2** and **X-3** are skipped because the hub is registry-driven (see above).

### Warnings (3)
- 🟡 **NOT_IN_COURSES_HTML**: registry course `ap-7` (dir `ap-7`) has no link from courses.html
- 🟡 **NOT_IN_COURSES_HTML**: registry course `ar-8` (dir `ar-8`) has no link from courses.html
- 🟡 **NOT_IN_COURSES_HTML**: registry course `eval-benchmark` (dir `eval-benchmark`) has no link from courses.html

---

## Summary

**1 error(s) require attention:**
1. MISSING_DIR: registry course `eval-benchmark` references `/ai-academy/modules/eval-benchmark/` which does not exist

### Stats
- Registry courses: 131 (126 live, 3 coming soon, 2 retired)
- courses.html internal links checked: 21
- courses.html `?course=` references: 123
- Electives hub `BASE_COURSES`: 0
- Module files verified: 780
