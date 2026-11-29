# AESOP Live Link Check Report

**Generated:** 2026-11-29 10:04 UTC
**Status:** 🟡 WARNINGS — live fetch blocked at sandbox egress (19th consecutive run blocked); local proxy check still flags the same 1 candidate broken module URL
**URLs checked:** 913 · **404s:** 0 confirmed · **Errors:** 913 (all fetch errors) · **Redirects:** 0

---

## 404 Not Found

None **confirmed** — see fetch-error notice below. Per the routine guardrail, infrastructure failures are not reported as 404s.

The **local repo proxy check** (see "Local proxy check" further down) again flagged the same URL it has flagged every prior week as a strong candidate for a live 404 — its backing file is still missing from the deployed source tree:

- `https://aesopacademy.org/ai-academy/modules/eval-benchmark/eval-benchmark-m1.html` — registry lists `eval-benchmark` as `status: "live"` with `modCount: 1`, but the directory `ai-academy/modules/eval-benchmark/` still does not exist in the repo. The course tile likely links to a page that was never built. No change vs. 2026-11-22 / 2026-11-15 / 2026-11-08 / 2026-11-01 / 2026-10-25 / 2026-10-18 / 2026-10-11 / 2026-10-04 / 2026-09-20 / 2026-08-30 / 2026-08-23 / 2026-08-02 / 2026-07-19 / 2026-07-05 / 2026-06-28 / 2026-06-21 / 2026-06-14 — the underlying fix has not landed. Today's `aip/audit-report.md` (2026-11-28 14:07 UTC window) again independently flags the same `MISSING_DIR` error for `eval-benchmark`, so the finding is corroborated by a second signal. The audit also still carries the `NOT_IN_COURSES_HTML` warning for `eval-benchmark` (registry entry is not actually linked from the main courses page), so this remains a low-severity user-visible break — the stale `electives-hub.html` reference was already removed last week and has not reappeared.

## Other Errors (5xx / Timeout / SSL)

All 913 URLs in the check list returned **fetch errors** this run, identical signature to the previous eighteen blocked runs. `web_fetch` from the routine container returns `getaddrinfo ENOTFOUND aesopacademy.org` for every request against the host — the block is at the network policy layer (DNS not resolvable from this sandbox), not at the live origin. Today's control probes:

| Host | Status |
| --- | --- |
| `https://aesopacademy.org/` | fetch error: ENOTFOUND (web_fetch) |
| `https://www.aesopacademy.org/` | fetch error: ENOTFOUND (web_fetch) |
| `https://aesopacademy.org/` via `curl` | `curl: (56) CONNECT tunnel failed, response 403` (agent-proxy refused the host) |

Agent-proxy failure trailer confirms the policy denial: `aesopacademy.org:443 — connect_rejected, HTTP 403 (the egress proxy refused the connection; a refusal most often means that the host is not allowed for this session…)`. Every non-GitHub upstream remains denied by this routine's network policy. This is the **nineteenth consecutive run** blocked the same way (see 2026-06-07, 2026-06-14, 2026-06-21, 2026-06-28, 2026-07-05, 2026-07-19, 2026-08-02, 2026-08-23, 2026-08-30, 2026-09-20, 2026-10-04, 2026-10-11, 2026-10-18, 2026-10-25, 2026-11-01, 2026-11-08, 2026-11-15, and 2026-11-22 reports). The site itself is deployed via **Cloudflare Pages** (see `.github/workflows/deploy.yml`), so the block is not the origin — it's the sandbox's egress allow-list. Recommended fix: switch this routine's environment to a more permissive network policy, or add `aesopacademy.org` (and ideally `www.aesopacademy.org`) to the egress allow-list for the current one. Reference: https://code.claude.com/docs/en/claude-code-on-the-web (network policies / environments).

Representative fetch-error entries (pattern is identical for all 913):

- `https://aesopacademy.org/` — fetch error: ENOTFOUND / CONNECT 403
- `https://aesopacademy.org/ai-academy/courses.html` — fetch error: ENOTFOUND / CONNECT 403
- `https://aesopacademy.org/ai-academy/modules/electives-hub.html` — fetch error: ENOTFOUND / CONNECT 403
- `https://aesopacademy.org/ai-academy/modules/agile-ai-side-projects/agile-ai-side-projects-m1.html` — fetch error: ENOTFOUND / CONNECT 403
- `https://aesopacademy.org/review/aesop-sitemap.html` — fetch error: ENOTFOUND / CONNECT 403

## Redirects (informational)

None observed — no URLs could be fetched. Previous weeks (prior to the 2026-06-07 egress change) saw zero 3xx responses across the same inventory, so no action expected here.

## External Links Spot-Check

**Skipped — blocked by the same egress policy.** The step requires fetching `https://aesopacademy.org/` and `https://aesopacademy.org/ai-academy/courses.html` to harvest external `href` attributes, and both return `CONNECT 403` / `ENOTFOUND` from this sandbox. No external URL list could be built this run. Will resume once egress is unblocked.

---

## Local proxy check (fallback)

Because live fetch is blocked, this run performs a **local repo-side proxy check** to catch the most common live-404 pattern: a registry course marked `status: "live"` whose backing directory is missing from `ai-academy/modules/`. Any such entry almost certainly produces a live 404 for its module pages.

**Source:** `ai-academy/modules/course-registry.json` (today, HEAD = `0711df6`).

**Live-status courses with no backing directory in the repo:**

- `eval-benchmark` — `status: "live"`, `modCount: 1`, directory `ai-academy/modules/eval-benchmark/` **does not exist** → `eval-benchmark-m1.html` is a candidate live 404. Same finding as all 18 prior runs. Corroborated by today's course-audit report (`aip/audit-report.md`, same `MISSING_DIR` error).

**Retired courses with no backing directory (expected; not flagged):**

- `society` — `status: "retired"`, `modCount: 8`, dir missing (deprecation expected to have removed the pages).
- `ar-11` — `status: "retired"`, `modCount: 8`, dir missing (same).

Retired entries are **not** candidate 404s — the registry marks them non-live and the site's course-listing pages should no longer link to them. They are included in the full 913-URL inventory for completeness, but a live 404 for a retired course is expected and only meaningful if a stale tile still links to it (no such stale link detected in today's audit).

**Inventory snapshot (for comparison next run):**

| Category | Count |
| --- | --- |
| Seed URLs | 6 |
| Live courses in registry | 128 |
| Module-page URLs generated | 781 |
| Course directory-index URLs | 128 |
| Language-variant `courses.html` URLs | 0 (no `_meta.languages` configured) |
| **Total deduped URLs on check list** | **913** |

The delta vs. 2026-11-22 (911) is **+2 URLs** — consistent with one small module-count increase in the registry this week; no removals.

---

## Summary

**0 confirmed broken internal links** — live egress remained blocked for the nineteenth straight run, so nothing could be positively verified as 404. The local repo proxy check again flags **1 candidate live 404** (`eval-benchmark-m1.html`), unchanged from the prior 18 reports and corroborated by the independent course-audit signal.

Action required to restore real verification: **unblock `aesopacademy.org` for this routine's egress proxy.** Reference: https://code.claude.com/docs/en/claude-code-on-the-web.

### Stats
- Internal URLs on check list: 913
- Internal URLs with confirmed non-200 response: 0 (all were fetch errors)
- External URLs spot-checked: 0 (step skipped — same egress block)
- Candidate 404s from local proxy check: 1 (`eval-benchmark-m1.html`)
- Run duration: ~1 minute (no actual HTTP traffic completed)
- Egress-block streak: **19 consecutive runs**
