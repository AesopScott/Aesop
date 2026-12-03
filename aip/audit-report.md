# AESOP Course Audit Report

**Generated:** 2026-12-03 14:11 UTC  
**Status:** 🔴 ISSUES FOUND  
**Errors:** 1 · **Warnings:** 35

---

## Course Registry (course-registry.json)

### Errors (1)
- 🔴 **MISSING_DIR**: live course "eval-benchmark" has no directory at ai-academy/modules/eval-benchmark/

### Warnings (27)
- 🟡 **EXTRA_MODULES**: ai-governance (coming-soon) has 9 module files but registry defines 8 modules
- 🟡 **EXTRA_MODULES**: ai-in-society (retired) has 9 module files but registry defines 8 modules
- 🟡 **EXTRA_MODULES**: ai-ethics (coming-soon) has 9 module files but registry defines 8 modules
- 🟡 **EXTRA_MODULES**: building-with-ai (coming-soon) has 9 module files but registry defines 8 modules
- 🟡 **EXTRA_MODULES**: ai-and-education has 7 module files but registry defines 6 modules
- 🟡 **EXTRA_MODULES**: ai-leadership has 7 module files but registry defines 6 modules
- 🟡 **EXTRA_MODULES**: gpt-vs-claude-vs-gemini has 9 module files but registry defines 8 modules
- 🟡 **EXTRA_MODULES**: ai-side-hustle-money has 8 module files but registry defines 6 modules
- 🟡 **EXTRA_MODULES**: deploying-and-monitoring-ai has 8 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: truth-detectives-ai-and-fake-info has 6 module files but registry defines 2 modules
- 🟡 **EXTRA_MODULES**: voice-and-real-time-ai has 8 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: ai-network-pentesting has 8 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: pentesting-ai-agents has 8 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: what-s-coming-next has 8 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: ai-in-science has 8 module files but registry defines 7 modules
- 🟡 **EXTRA_MODULES**: ai-and-the-writer-s-voice has 8 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: ap-7 has 8 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: ai-work-and-automation-deep-dive has 8 module files but registry defines 7 modules
- 🟡 **EXTRA_MODULES**: ai-agent-risk-and-oversight has 8 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: ai-hype-critical-thinking has 8 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: deep-learning-for-builders has 8 module files but registry defines 5 modules
- 🟡 **EXTRA_MODULES**: build-ai-workflows-no-code has 6 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: gemini-for-college-life has 5 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: agile-ai-side-projects has 8 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: prompt-engineering-that-works has 8 module files but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: ai-in-gaming-and-interactive-media has 6 module files but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: is-the-robot-being-fair has 4 module files but registry defines 1 modules

## courses.html

✅ No issues found.

## Electives Hub (electives-hub.html)

> `electives-hub.html` loads courses dynamically from `course-registry.json` (`fetch('/ai-academy/modules/course-registry.json')` filtered to `status === 'live'`). There is no static `BASE_COURSES` array to audit, so H-1 / H-2 don't apply here; the cross-reference section covers the equivalent checks.

✅ No issues found.

## Cross-References

### Warnings (8)
- 🟡 **COURSES_HTML_NONLIVE**: courses.html links to "ai-ethics" but registry status is "coming-soon" — it will not appear in the hub
- 🟡 **COURSES_HTML_NONLIVE**: courses.html links to "ai-governance" but registry status is "coming-soon" — it will not appear in the hub
- 🟡 **COURSES_HTML_NONLIVE**: courses.html links to "ai-in-society" but registry status is "retired" — it will not appear in the hub
- 🟡 **COURSES_HTML_NONLIVE**: courses.html links to "building-with-ai" but registry status is "coming-soon" — it will not appear in the hub
- 🟡 **COURSES_HTML_NONLIVE**: courses.html links to "performing-arts-and-ai" but registry status is "retired" — it will not appear in the hub
- 🟡 **NOT_IN_COURSES_HTML**: live registry course "ap-7" has no `?course=ap-7` link from courses.html
- 🟡 **NOT_IN_COURSES_HTML**: live registry course "ar-8" has no `?course=ar-8` link from courses.html
- 🟡 **NOT_IN_COURSES_HTML**: live registry course "eval-benchmark" has no `?course=eval-benchmark` link from courses.html

---

## Summary

**1 error(s) require attention:**
1. **MISSING_DIR** — live course "eval-benchmark" has no directory at ai-academy/modules/eval-benchmark/

### Stats
- Registry courses: 131 (126 live, 3 coming soon, 2 retired)
- courses.html internal links checked: 163
- Electives hub loader: dynamic (reads `course-registry.json`; no static BASE_COURSES)
- Module files verified: 764
