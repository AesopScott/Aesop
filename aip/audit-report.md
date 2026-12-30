# AESOP Course Audit Report

**Generated:** 2026-12-30 14:11 UTC
**Status:** 🔴 ISSUES FOUND
**Errors:** 3 · **Warnings:** 28

---

## Course Registry (course-registry.json)

### Errors (3)

- 🔴 **MISSING_DIR**: `society` → `ai-academy/modules/society/` does not exist
- 🔴 **MISSING_DIR**: `ar-11` → `ai-academy/modules/ar-11/` does not exist
- 🔴 **MISSING_DIR**: `eval-benchmark` → `ai-academy/modules/eval-benchmark/` does not exist

### Warnings (23)

- 🟡 **EXTRA_MODULES**: `ai-and-education` has 7 `-m*.html` files on disk but registry defines 6 modules
- 🟡 **EXTRA_MODULES**: `ai-leadership` has 7 `-m*.html` files on disk but registry defines 6 modules
- 🟡 **EXTRA_MODULES**: `gpt-vs-claude-vs-gemini` has 9 `-m*.html` files on disk but registry defines 8 modules
- 🟡 **EXTRA_MODULES**: `ai-side-hustle-money` has 8 `-m*.html` files on disk but registry defines 6 modules
- 🟡 **EXTRA_MODULES**: `deploying-and-monitoring-ai` has 8 `-m*.html` files on disk but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `truth-detectives-ai-and-fake-info` has 6 `-m*.html` files on disk but registry defines 2 modules
- 🟡 **EXTRA_MODULES**: `voice-and-real-time-ai` has 8 `-m*.html` files on disk but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `ai-network-pentesting` has 8 `-m*.html` files on disk but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `pentesting-ai-agents` has 8 `-m*.html` files on disk but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `what-s-coming-next` has 8 `-m*.html` files on disk but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `ai-in-science` has 8 `-m*.html` files on disk but registry defines 7 modules
- 🟡 **EXTRA_MODULES**: `ai-and-the-writer-s-voice` has 8 `-m*.html` files on disk but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `ap-7` has 8 `-m*.html` files on disk but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `ai-work-and-automation-deep-dive` has 8 `-m*.html` files on disk but registry defines 7 modules
- 🟡 **EXTRA_MODULES**: `ai-agent-risk-and-oversight` has 8 `-m*.html` files on disk but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `ai-hype-critical-thinking` has 8 `-m*.html` files on disk but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `deep-learning-for-builders` has 8 `-m*.html` files on disk but registry defines 5 modules
- 🟡 **EXTRA_MODULES**: `build-ai-workflows-no-code` has 6 `-m*.html` files on disk but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `gemini-for-college-life` has 5 `-m*.html` files on disk but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `agile-ai-side-projects` has 8 `-m*.html` files on disk but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `prompt-engineering-that-works` has 8 `-m*.html` files on disk but registry defines 1 modules
- 🟡 **EXTRA_MODULES**: `ai-in-gaming-and-interactive-media` has 6 `-m*.html` files on disk but registry defines 3 modules
- 🟡 **EXTRA_MODULES**: `is-the-robot-being-fair` has 4 `-m*.html` files on disk but registry defines 1 modules

## courses.html

✅ No issues found.

## Electives Hub (electives-hub.html)

ℹ️ `electives-hub.html` loads courses dynamically from `course-registry.json` (via `loadCourseRegistry()`), filtering `status === 'live'`. There is no static `BASE_COURSES` array to audit, so **H-1**, **H-2**, **X-2**, and **X-3** are satisfied by construction for live courses — if the registry is clean (checks R-\*), the hub is clean.

✅ No issues found.

## Cross-References

### Warnings (5)

- 🟡 **NOT_IN_COURSES_HTML**: registry course `society` has no `?course=society` link in courses.html
- 🟡 **NOT_IN_COURSES_HTML**: registry course `ar-11` has no `?course=ar-11` link in courses.html
- 🟡 **NOT_IN_COURSES_HTML**: registry course `ar-8` has no `?course=ar-8` link in courses.html
- 🟡 **NOT_IN_COURSES_HTML**: registry course `ap-7` has no `?course=ap-7` link in courses.html
- 🟡 **NOT_IN_COURSES_HTML**: registry course `eval-benchmark` has no `?course=eval-benchmark` link in courses.html

---

## Summary

**3 error(s) require attention:**
1. **MISSING_DIR**: `society` → `ai-academy/modules/society/` does not exist
2. **MISSING_DIR**: `ar-11` → `ai-academy/modules/ar-11/` does not exist
3. **MISSING_DIR**: `eval-benchmark` → `ai-academy/modules/eval-benchmark/` does not exist

### Stats
- Registry courses: 131 (128 live, 3 coming soon)
- courses.html internal links checked: 21
- Electives hub BASE_COURSES: dynamic (loaded from registry at runtime)
- Module files verified: 764
