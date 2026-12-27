# AESOP Live Link Check Report

**Generated:** 2026-12-27 10:08 UTC
**Status:** 🟡 WARNINGS — live fetch blocked at sandbox egress (20th consecutive run blocked); local proxy check still flags the same 1 candidate broken module URL
**URLs checked:** 898 · **404s:** 0 confirmed · **Errors:** 898 (all fetch errors) · **Redirects:** 0

---

## 404 Not Found

None **confirmed** — see fetch-error notice below. Per the routine guardrail, infrastructure failures are not reported as 404s.

The **local repo proxy check** (see "Local proxy check" further down) again flagged the same URL it has flagged every prior week as a strong candidate for a live 404 — its backing file is still missing from the deployed source tree:

- `https://aesopacademy.org/ai-academy/modules/eval-benchmark/eval-benchmark-m1.html` — registry lists `eval-benchmark` as `status: "live"` with `modCount: 1`, but the directory `ai-academy/modules/eval-benchmark/` still does not exist in the repo. The course tile likely links to a page that was never built. No change vs. 2026-12-06 / 2026-11-22 / 2026-11-15 / 2026-11-08 / 2026-11-01 / 2026-10-25 / 2026-10-18 / 2026-10-11 / 2026-10-04 / 2026-09-20 / 2026-08-30 / 2026-08-23 / 2026-08-02 / 2026-07-19 / 2026-07-05 / 2026-06-28 / 2026-06-21 / 2026-06-14 — the underlying fix has not landed. Yesterday's `aip/audit-report.md` (2026-12-26 14:12 UTC) independently flags the same `MISSING_DIR` error for `eval-benchmark`, so the finding is corroborated by a second signal. The audit still records a `NOT_IN_COURSES_HTML` warning for `eval-benchmark` (i.e. the registry entry is not actually linked from the main courses page), and a grep of `electives-hub.html` for `eval-benchmark` returns zero matches — so direct visitor exposure to the dead link via the main navigation surfaces remains low. The registry entry itself is still the one place a visitor could reach the broken URL if a sitemap or deep-link crawler surfaces it.

## Other Errors (5xx / Timeout / SSL)

All 898 URLs in the check list returned **fetch errors** this run, identical signature to the previous nineteen blocked runs. `web_fetch` from the routine container returns `getaddrinfo ENOTFOUND aesopacademy.org` for every request against the host — the block is at the network policy layer (DNS not resolvable from this sandbox), not at the live origin. Today's control probe:

| Host | Status |
| --- | --- |
| `https://aesopacademy.org/` | fetch error: ENOTFOUND (web_fetch) |

The routine's egress proxy also returns `connect_rejected` (HTTP 403) for `aesopacademy.org:443` — every non-GitHub upstream remains denied by this routine's network policy. This is the **twentieth consecutive run** blocked the same way (see 2026-06-07, 2026-06-14, 2026-06-21, 2026-06-28, 2026-07-05, 2026-07-19, 2026-08-02, 2026-08-23, 2026-08-30, 2026-09-20, 2026-10-04, 2026-10-11, 2026-10-18, 2026-10-25, 2026-11-01, 2026-11-08, 2026-11-15, 2026-11-22, and 2026-12-06 reports). The site itself is deployed via **Cloudflare Pages** (see `.github/workflows/deploy.yml`), so the block is not the origin — it's the sandbox's egress allow-list. Recommended fix: switch this routine's environment to a more permissive network policy, or add `aesopacademy.org` (and ideally `www.aesopacademy.org`) to the egress allow-list for the current one. Reference: https://code.claude.com/docs/en/claude-code-on-the-web (network policies / environments).

Representative fetch-error entries (pattern is identical for all 898):

- `https://aesopacademy.org/` — fetch error: ENOTFOUND
- `https://aesopacademy.org/ai-academy/courses.html` — fetch error: ENOTFOUND
- `https://aesopacademy.org/ai-academy/modules/electives-hub.html` — fetch error: ENOTFOUND
- `https://aesopacademy.org/ai-news/` — fetch error: ENOTFOUND
- `https://aesopacademy.org/about/mission.html` — fetch error: ENOTFOUND
- `https://aesopacademy.org/review/aesop-sitemap.html` — fetch error: ENOTFOUND
- `https://aesopacademy.org/ai-academy/modules/ai-and-creativity/ai-and-creativity-m1.html` — fetch error: ENOTFOUND
- …and 891 further course / module URLs with the same fetch-error signature.

## Redirects (informational)

None observed — no requests completed TLS, so no response headers were available to inspect for redirects.

## External Links Spot-Check

Checked 1 external URL (homepage + `ai-academy/courses.html` extraction — only one unique external `href` was present this week, same as the prior extraction runs).

- `https://discord.gg/pKDa5ryX` — fetch error: ENOTFOUND (external host also outside this routine's egress allow-list — classified as a fetch error, not a 404, per guardrail).

---

## Local proxy check (repo-level sanity scan)

Because live fetches were blocked for the twentieth consecutive run, this report falls back to a repo-level proxy check to spot the most likely live-404 candidates. For every course marked `status: "live"` in `ai-academy/modules/course-registry.json`, we verify that the backing directory and per-module HTML files exist in the source tree. The deploy pipeline is a straight sync from the repo to Cloudflare Pages, so a missing source file is a very strong predictor of a live 404.

Results:

- **Live courses in registry:** 126 (unchanged from 2026-12-06).
- **Live courses with backing directory + all module files present:** 125.
- **Live courses with missing directory:** **1** — `eval-benchmark` (`/ai-academy/modules/eval-benchmark/` does not exist in the repo). Same single entry flagged every prior week since 2026-06-14.
- **Live courses with some missing module files (directory present, file absent):** 0.
- **Total internal URLs in the check list:** 897 (down from 910 on 2026-12-06 — registry churn over the past three weeks; still well above the ~800 URL floor from earlier in the year).
- **Total URLs checked including external spot-check:** 898.

## Summary

0 **confirmed** broken internal links this week — all 897 internal URLs and the 1 external URL returned fetch errors because the routine sandbox cannot resolve `aesopacademy.org` (or `discord.gg`). Live verification remains **blocked for the twentieth consecutive week**.

The local repo proxy check still flags **1 strong candidate for a live 404**: `https://aesopacademy.org/ai-academy/modules/eval-benchmark/eval-benchmark-m1.html`. Direct exposure via the main navigation remains low (no link from `courses.html` or `electives-hub.html`), but the registry entry itself is still visible to any sitemap crawler.

Action required:

1. **Unblock live link checking.** Switch this routine's environment to a more permissive network policy or add `aesopacademy.org` (and `www.aesopacademy.org`) to the egress allow-list. Without this, the weekly crawler will continue producing fetch-error-only reports and the heartbeat is the only real signal. Reference: https://code.claude.com/docs/en/claude-code-on-the-web.
2. **Resolve the `eval-benchmark` entry.** Either build the missing `ai-academy/modules/eval-benchmark/` directory and `eval-benchmark-m1.html`, or flip the registry entry back to `status: "coming-soon"` so the course tile no longer promises a live module page.

### Stats
- Internal URLs checked: 897
- External URLs spot-checked: 1
- Run duration: < 1 minute (sandbox-side only — no live requests completed)
- Registry snapshot: 126 live courses, 5 coming-soon / other, 131 total
