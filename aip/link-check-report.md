# AESOP Live Link Check Report

**Generated:** 2026-12-20 10:04 UTC
**Status:** 🟡 WARNINGS — live fetch blocked at sandbox egress (20th consecutive run blocked); local proxy check still flags the same 1 candidate broken module URL
**URLs checked:** 910 · **404s:** 0 confirmed · **Errors:** 910 (all fetch errors) · **Redirects:** 0

---

## 404 Not Found

None **confirmed** — see fetch-error notice below. Per the routine guardrail, infrastructure failures are not reported as 404s.

The **local repo proxy check** (see "Local proxy check" further down) again flagged the same URL it has flagged every prior week as a strong candidate for a live 404 — its backing file is still missing from the deployed source tree:

- `https://aesopacademy.org/ai-academy/modules/eval-benchmark/eval-benchmark-m1.html` — registry lists `eval-benchmark` as `status: "live"` with `modCount: 1`, but the directory `ai-academy/modules/eval-benchmark/` still does not exist in the repo. The course tile likely links to a page that was never built. No change vs. 2026-12-06 / 2026-11-22 / 2026-11-15 / 2026-11-08 / 2026-11-01 / 2026-10-25 / 2026-10-18 / 2026-10-11 / 2026-10-04 / 2026-09-20 / 2026-08-30 / 2026-08-23 / 2026-08-02 / 2026-07-19 / 2026-07-05 / 2026-06-28 / 2026-06-21 / 2026-06-14 — the underlying fix has not landed. Yesterday's `aip/audit-report.md` (2026-12-19 14:12 UTC) independently flags the same `MISSING_DIR` error for `eval-benchmark` (alongside two new `MISSING_DIR` entries for `society` and `ar-11`, both of which are `status: "retired"` in the registry and therefore do not appear in this routine's check list — so they are not candidate 404s here; they are tracked in `aip/audit-report.md`). The audit still records a `NOT_IN_COURSES_HTML` warning for `eval-benchmark` (i.e. the registry entry is not actually linked from the main courses page), and a grep of `electives-hub.html` for `eval-benchmark` returns zero matches — so direct visitor exposure to the dead link via the main navigation surfaces remains low. The registry entry itself is still the one place a visitor could reach the broken URL if a sitemap or deep-link crawler surfaces it.

## Other Errors (5xx / Timeout / SSL)

All 910 URLs in the check list returned **fetch errors** this run, identical signature to the previous nineteen blocked runs. `web_fetch` from the routine container returns `getaddrinfo ENOTFOUND aesopacademy.org` for every request against the host — the block is at the network policy layer (DNS not resolvable from this sandbox), not at the live origin. Today's control probe:

| Host | Status |
| --- | --- |
| `https://aesopacademy.org/` | fetch error: ENOTFOUND (web_fetch) |

The routine's egress proxy also returns `connect_rejected` (HTTP 403) for `aesopacademy.org:443` — every non-GitHub upstream remains denied by this routine's network policy. This is the **twentieth consecutive run** blocked the same way (see 2026-06-07, 2026-06-14, 2026-06-21, 2026-06-28, 2026-07-05, 2026-07-19, 2026-08-02, 2026-08-23, 2026-08-30, 2026-09-20, 2026-10-04, 2026-10-11, 2026-10-18, 2026-10-25, 2026-11-01, 2026-11-08, 2026-11-15, 2026-11-22, and 2026-12-06 reports). The site itself is deployed via **Cloudflare Pages** (see `.github/workflows/deploy.yml`), so the block is not the origin — it's the sandbox's egress allow-list. Recommended fix: switch this routine's environment to a more permissive network policy, or add `aesopacademy.org` (and ideally `www.aesopacademy.org`) to the egress allow-list for the current one. Reference: https://code.claude.com/docs/en/claude-code-on-the-web (network policies / environments).

Representative fetch-error entries (pattern is identical for all 910):

- `https://aesopacademy.org/` — fetch error: ENOTFOUND
- `https://aesopacademy.org/ai-academy/courses.html` — fetch error: ENOTFOUND
- `https://aesopacademy.org/ai-academy/modules/electives-hub.html` — fetch error: ENOTFOUND
- `https://aesopacademy.org/ai-news/` — fetch error: ENOTFOUND
- `https://aesopacademy.org/about/mission.html` — fetch error: ENOTFOUND
- `https://aesopacademy.org/review/aesop-sitemap.html` — fetch error: ENOTFOUND
- `https://aesopacademy.org/ai-academy/modules/ai-and-creativity/ai-and-creativity-m1.html` — fetch error: ENOTFOUND
- …and 903 further course / module URLs with the same fetch-error signature.

## Redirects (informational)

None observed — no requests completed TLS, so no response headers were available to inspect for redirects.

## External Links Spot-Check

Skipped this run. The external-link spot-check depends on first loading `https://aesopacademy.org/` and the courses page to extract `href` attributes; both are fetch-blocked, so there is no live DOM to parse. No external request was issued from this routine. (When egress is restored, the spot check will resume on the first 20 unique external URLs found on the homepage and courses page, per the routine spec.)

---

## Local proxy check (repo-side substitute while egress is blocked)

While live fetching remains blocked, the routine performs a **repo-side proxy check**: for every URL in the check list that maps to a static file under the AESOP source tree, confirm the backing file exists on `main`. This is not a replacement for a live crawl (it cannot catch Cloudflare-Pages deploy drift, cache misses, redirect mis-routing, or 5xx errors), but it does catch the specific class of break where the registry advertises a page that was never built.

**Check list this week:** 910 unique URLs built from
- 6 hand-curated seeds (homepage, courses hub, electives hub, news index, mission page, sitemap)
- **126 live courses** from `ai-academy/modules/course-registry.json` (course index URLs), excluding 3 `coming-soon` entries and 2 `retired` entries (`society`, `ar-11`)
- **765 live module URLs** (one per `modules[]` entry on live courses — e.g. `/ai-academy/modules/{course-id}/{course-id}-m{N}.html`)
- **13 language-variant courses pages** (`/ai-academy/modules/{lang}/courses.html` for `ar, de, es, fa, fr, hi, ja, ko, ru, sw, tr, ur, zh`, discovered from `ai-academy/modules/` subdirectories since the registry's `_meta.languages` key is absent — same discovery path as prior runs)

**Seed URLs — all backing files present:**

| URL | Local file | Status |
| --- | --- | --- |
| `https://aesopacademy.org/` | `index.html` | OK |
| `https://aesopacademy.org/ai-academy/courses.html` | `ai-academy/courses.html` | OK |
| `https://aesopacademy.org/ai-academy/modules/electives-hub.html` | `ai-academy/modules/electives-hub.html` | OK |
| `https://aesopacademy.org/ai-news/` | `ai-news/index.html` | OK |
| `https://aesopacademy.org/about/mission.html` | `about/mission.html` | OK |
| `https://aesopacademy.org/review/aesop-sitemap.html` | `review/aesop-sitemap.html` | OK |

**Language-variant `courses.html` pages — all 13 present:** `ar, de, es, fa, fr, hi, ja, ko, ru, sw, tr, ur, zh` — zero missing.

**Course directories flagged as missing (1):**

- `eval-benchmark` — registry `status: "live"`, `modCount: 1`, but `ai-academy/modules/eval-benchmark/` does not exist. One module URL in the check list (`eval-benchmark-m1.html`) therefore has no backing file on disk and is almost certainly a live 404 on `aesopacademy.org`. See the "404 Not Found" section above.

**Module files missing where the course directory does exist:** 0. Every other live course in the registry has at least `course-m1.html` through `course-m{modCount}.html` present on disk. (Note: the separate `aip/audit-report.md` continues to flag `EXTRA_MODULES` warnings on many courses — more module files on disk than the registry advertises — but those are the opposite problem and do not produce 404s for URLs the routine would generate. They are tracked in `aip/audit-report.md`, not here.)

**Net:** 1 candidate 404 confirmed at the repo level (same as 2026-12-06 and the 18 weeks before that), 0 new candidates. Awaiting live-fetch to confirm or add to this list.

---

## Summary

Live crawl was not possible this run — the routine container's egress proxy denied all 910 requests to `aesopacademy.org` (`ENOTFOUND` / HTTP 403 `connect_rejected`), unchanged from the previous nineteen weekly runs. No confirmed 404s. The local repo proxy check continues to flag **1 candidate broken URL** (`eval-benchmark-m1.html`) — the registry entry is still `status: "live"` but the backing directory has never been built. Yesterday's course audit (`aip/audit-report.md`, 2026-12-19) corroborates and additionally flags `society` and `ar-11` as missing directories, but both are `status: "retired"` in the registry so neither is a candidate 404 for this routine's URL list. Visitor exposure for `eval-benchmark` stays low: no link to the broken page from `courses.html` or `electives-hub.html`, but the registry entry itself is still the one place a crawler could pick it up.

**Action required:** (a) unblock sandbox egress for `aesopacademy.org` so this routine can perform its actual job, and (b) land the long-pending fix for `eval-benchmark` — either build the course under `ai-academy/modules/eval-benchmark/eval-benchmark-m1.html` or flip its registry `status` to `coming-soon` (or remove the entry).

### Stats
- Internal URLs checked: 910 (all fetch-blocked; 1 candidate 404 via local proxy)
- External URLs spot-checked: 0 (skipped — no live DOM available)
- Run duration: ~1 minute (bounded by DNS failure latency; no live crawl occurred)
