# AESOP Course Audit Report

**Generated:** 2026-12-14 14:07 UTC
**Status:** 🔴 ISSUES FOUND
**Errors:** 3 · **Warnings:** 278

---

## Structural Note

`electives-hub.html` is now **registry-only** (per header comment `electives-hub-v1.1.0 | Registry-only: all course data from course-registry.json`). It no longer defines a hardcoded `BASE_COURSES` array, so Checks H-1, H-2, X-2, and X-3 (which assume that array) are not meaningful against the current implementation and should be removed from the audit spec or rewritten against the runtime-rendered course list. Their warnings are retained below for completeness but should be treated as expected until the spec is updated.

## Course Registry (course-registry.json)

### Errors (3)
- 🔴 **MISSING_DIR**: Registry course `society` references `/ai-academy/modules/society/` which does not exist
- 🔴 **MISSING_DIR**: Registry course `ar-11` references `/ai-academy/modules/ar-11/` which does not exist
- 🔴 **MISSING_DIR**: Registry course `eval-benchmark` references `/ai-academy/modules/eval-benchmark/` which does not exist

### Warnings (23)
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

✅ No issues found. (`BASE_COURSES` array not present — see Structural Note.)

## Cross-References

### Warnings — NOT_IN_COURSES_HTML (5)
Registry courses with no link from `courses.html`:
- 🟡 registry course "society" has no link from courses.html
- 🟡 registry course "ar-11" has no link from courses.html
- 🟡 registry course "ar-8" has no link from courses.html
- 🟡 registry course "ap-7" has no link from courses.html
- 🟡 registry course "eval-benchmark" has no link from courses.html

### Warnings — NOT_IN_ELECTIVES_HUB (127) — expected after registry-only migration
<details><summary>Expand list</summary>

- 🟡 registry course "society" missing from electives-hub
- 🟡 registry course "ai-and-creativity" missing from electives-hub
- 🟡 registry course "ai-careers-and-research" missing from electives-hub
- 🟡 registry course "ai-in-healthcare" missing from electives-hub
- 🟡 registry course "ai-and-education" missing from electives-hub
- 🟡 registry course "ai-and-finance" missing from electives-hub
- 🟡 registry course "ai-psychology-and-behavior" missing from electives-hub
- 🟡 registry course "applied-ai-development" missing from electives-hub
- 🟡 registry course "ai-leadership" missing from electives-hub
- 🟡 registry course "ai-and-media" missing from electives-hub
- 🟡 registry course "ai-and-national-security" missing from electives-hub
- 🟡 registry course "ai-consciousness-and-philosophy" missing from electives-hub
- 🟡 registry course "ai-misinformation" missing from electives-hub
- 🟡 registry course "gpt-vs-claude-vs-gemini" missing from electives-hub
- 🟡 registry course "running-models-locally" missing from electives-hub
- 🟡 registry course "conversational-ai-chatbots" missing from electives-hub
- 🟡 registry course "the-hardware-race" missing from electives-hub
- 🟡 registry course "synthetic-data-and-self-improvement" missing from electives-hub
- 🟡 registry course "ai-agents-in-the-wild" missing from electives-hub
- 🟡 registry course "ai-autonomous-systems" missing from electives-hub
- 🟡 registry course "ai-in-game-design-i" missing from electives-hub
- 🟡 registry course "ai-for-graphic-design" missing from electives-hub
- 🟡 registry course "photography-and-ai" missing from electives-hub
- 🟡 registry course "ar-11" missing from electives-hub
- 🟡 registry course "ai-tools-for-solo-founders" missing from electives-hub
- 🟡 registry course "ai-for-marketing-and-growth" missing from electives-hub
- 🟡 registry course "ai-risk-for-business-leaders" missing from electives-hub
- 🟡 registry course "funding-and-pitching-ai-ventures" missing from electives-hub
- 🟡 registry course "ai-and-the-future-of-work" missing from electives-hub
- 🟡 registry course "building-an-ai-first-business" missing from electives-hub
- 🟡 registry course "ai-work-and-automation-realities" missing from electives-hub
- 🟡 registry course "building-ai-agents-i-use-cases" missing from electives-hub
- 🟡 registry course "building-ai-agents-ii-skills" missing from electives-hub
- 🟡 registry course "building-ai-agents-iii-tools" missing from electives-hub
- 🟡 registry course "building-ai-agents-iv-openclaw" missing from electives-hub
- 🟡 registry course "building-ai-agents-v-optimization" missing from electives-hub
- 🟡 registry course "prompt-engineering-for-developers" missing from electives-hub
- 🟡 registry course "rag-systems-from-scratch" missing from electives-hub
- 🟡 registry course "working-with-the-anthropic-api" missing from electives-hub
- 🟡 registry course "ai-security-and-red-teaming" missing from electives-hub
- 🟡 registry course "evaluation-and-testing-for-ai" missing from electives-hub
- 🟡 registry course "ai-code-review-fundamentals" missing from electives-hub
- 🟡 registry course "security-auditing-ai-generated-code" missing from electives-hub
- 🟡 registry course "code-audit-workflows-team-standards" missing from electives-hub
- 🟡 registry course "talking-to-ai-prompt-writing" missing from electives-hub
- 🟡 registry course "ai-job-market-impact" missing from electives-hub
- 🟡 registry course "ai-social-media" missing from electives-hub
- 🟡 registry course "how-large-language-models-work" missing from electives-hub
- 🟡 registry course "ai-and-climate" missing from electives-hub
- 🟡 registry course "ai-and-fake-information" missing from electives-hub
- 🟡 registry course "ai-bias-and-fairness" missing from electives-hub
- 🟡 registry course "ai-for-small-business-managers" missing from electives-hub
- 🟡 registry course "building-agents-vertex-ai" missing from electives-hub
- 🟡 registry course "coded-unfair-ai-bias-exposed" missing from electives-hub
- 🟡 registry course "creating-with-ai-tools" missing from electives-hub
- 🟡 registry course "make-it-yours-creating-with-ai" missing from electives-hub
- 🟡 registry course "the-alignment-problem" missing from electives-hub
- 🟡 registry course "the-context-window-race" missing from electives-hub
- 🟡 registry course "the-future-of-intelligence" missing from electives-hub
- 🟡 registry course "vertex-ai-data-agents" missing from electives-hub
- 🟡 registry course "whats-really-inside-ai" missing from electives-hub
- 🟡 registry course "ai-ethics" missing from electives-hub
- 🟡 registry course "ai-governance" missing from electives-hub
- 🟡 registry course "ai-in-society" missing from electives-hub
- 🟡 registry course "building-with-ai" missing from electives-hub
- 🟡 registry course "ai-side-hustle-money" missing from electives-hub
- 🟡 registry course "explainable-ai" missing from electives-hub
- 🟡 registry course "ai-for-job-hunting" missing from electives-hub
- 🟡 registry course "computer-vision-in-daily-life" missing from electives-hub
- 🟡 registry course "deploying-and-monitoring-ai" missing from electives-hub
- 🟡 registry course "truth-detectives-ai-and-fake-info" missing from electives-hub
- 🟡 registry course "voice-and-real-time-ai" missing from electives-hub
- 🟡 registry course "storytelling-with-ai" missing from electives-hub
- 🟡 registry course "the-reasoning-revolution" missing from electives-hub
- 🟡 registry course "ai-alignment-for-everyone" missing from electives-hub
- 🟡 registry course "model-evaluation-and-benchmarks" missing from electives-hub
- 🟡 registry course "performing-arts-and-ai" missing from electives-hub
- 🟡 registry course "ai-augmented-reconnaissance" missing from electives-hub
- 🟡 registry course "ai-network-pentesting" missing from electives-hub
- 🟡 registry course "image-generation-models" missing from electives-hub
- 🟡 registry course "pentesting-ai-agents" missing from electives-hub
- 🟡 registry course "pentesting-llm-applications" missing from electives-hub
- 🟡 registry course "what-s-coming-next" missing from electives-hub
- 🟡 registry course "robot-speak-talk-to-ai" missing from electives-hub
- 🟡 registry course "what-ai-knows-about-you" missing from electives-hub
- 🟡 registry course "ai-in-science" missing from electives-hub
- 🟡 registry course "ai-safety-and-alignment-basics" missing from electives-hub
- 🟡 registry course "ar-8" missing from electives-hub
- 🟡 registry course "deepfakes-and-synthetic-media" missing from electives-hub
- 🟡 registry course "human-ai-interaction" missing from electives-hub
- 🟡 registry course "future-of-work-ai" missing from electives-hub
- 🟡 registry course "ai-and-the-writer-s-voice" missing from electives-hub
- 🟡 registry course "ap-7" missing from electives-hub
- 🟡 registry course "ai-and-your-creative-work" missing from electives-hub
- 🟡 registry course "ai-governance-regulation" missing from electives-hub
- 🟡 registry course "ai-agent-safety-when-things-go-wrong" missing from electives-hub
- 🟡 registry course "ai-for-product-development" missing from electives-hub
- 🟡 registry course "ai-work-and-automation-deep-dive" missing from electives-hub
- 🟡 registry course "ai-agent-risk-and-oversight" missing from electives-hub
- 🟡 registry course "ai-hype-critical-thinking" missing from electives-hub
- 🟡 registry course "ai-for-small-business-owners" missing from electives-hub
- 🟡 registry course "deep-learning-for-builders" missing from electives-hub
- 🟡 registry course "digital-citizenship-and-ai" missing from electives-hub
- 🟡 registry course "how-ai-tutors-work" missing from electives-hub
- 🟡 registry course "build-ai-workflows-no-code" missing from electives-hub
- 🟡 registry course "gemini-for-college-life" missing from electives-hub
- 🟡 registry course "spot-the-fake-ai-content" missing from electives-hub
- 🟡 registry course "agile-ai-side-projects" missing from electives-hub
- 🟡 registry course "is-ai-telling-you-the-truth" missing from electives-hub
- 🟡 registry course "claude-ai-chat" missing from electives-hub
- 🟡 registry course "claude-cowork" missing from electives-hub
- 🟡 registry course "claude-code" missing from electives-hub
- 🟡 registry course "ai-tutor-under-the-hood" missing from electives-hub
- 🟡 registry course "ai-lens-on-the-world" missing from electives-hub
- 🟡 registry course "how-ai-actually-works" missing from electives-hub
- 🟡 registry course "prompt-engineering-that-works" missing from electives-hub
- 🟡 registry course "ai-in-gaming-and-interactive-media" missing from electives-hub
- 🟡 registry course "ai-safety-for-everyone" missing from electives-hub
- 🟡 registry course "ai-tools-for-real-teaching" missing from electives-hub
- 🟡 registry course "is-the-robot-being-fair" missing from electives-hub
- 🟡 registry course "pick-the-right-ai-tool" missing from electives-hub
- 🟡 registry course "wispr-flow" missing from electives-hub
- 🟡 registry course "how-machines-learn" missing from electives-hub
- 🟡 registry course "ai-and-architecture" missing from electives-hub
- 🟡 registry course "ai-safety-and-alignment" missing from electives-hub
- 🟡 registry course "real-or-rendered" missing from electives-hub
- 🟡 registry course "eval-benchmark" missing from electives-hub

</details>

### Warnings — COURSES_HUB_MISMATCH (123) — expected after registry-only migration
<details><summary>Expand list</summary>

- 🟡 courses.html links to "ai-governance" but electives-hub does not define it
- 🟡 courses.html links to "ai-in-society" but electives-hub does not define it
- 🟡 courses.html links to "ai-and-creativity" but electives-hub does not define it
- 🟡 courses.html links to "ai-ethics" but electives-hub does not define it
- 🟡 courses.html links to "building-with-ai" but electives-hub does not define it
- 🟡 courses.html links to "ai-careers-and-research" but electives-hub does not define it
- 🟡 courses.html links to "ai-in-healthcare" but electives-hub does not define it
- 🟡 courses.html links to "ai-and-education" but electives-hub does not define it
- 🟡 courses.html links to "ai-and-finance" but electives-hub does not define it
- 🟡 courses.html links to "ai-psychology-and-behavior" but electives-hub does not define it
- 🟡 courses.html links to "applied-ai-development" but electives-hub does not define it
- 🟡 courses.html links to "ai-leadership" but electives-hub does not define it
- 🟡 courses.html links to "ai-and-media" but electives-hub does not define it
- 🟡 courses.html links to "ai-and-national-security" but electives-hub does not define it
- 🟡 courses.html links to "ai-consciousness-and-philosophy" but electives-hub does not define it
- 🟡 courses.html links to "the-future-of-intelligence" but electives-hub does not define it
- 🟡 courses.html links to "ai-social-media" but electives-hub does not define it
- 🟡 courses.html links to "gpt-vs-claude-vs-gemini" but electives-hub does not define it
- 🟡 courses.html links to "running-models-locally" but electives-hub does not define it
- 🟡 courses.html links to "how-large-language-models-work" but electives-hub does not define it
- 🟡 courses.html links to "image-generation-models" but electives-hub does not define it
- 🟡 courses.html links to "model-evaluation-and-benchmarks" but electives-hub does not define it
- 🟡 courses.html links to "the-alignment-problem" but electives-hub does not define it
- 🟡 courses.html links to "voice-and-real-time-ai" but electives-hub does not define it
- 🟡 courses.html links to "the-hardware-race" but electives-hub does not define it
- 🟡 courses.html links to "synthetic-data-and-self-improvement" but electives-hub does not define it
- 🟡 courses.html links to "the-context-window-race" but electives-hub does not define it
- 🟡 courses.html links to "the-reasoning-revolution" but electives-hub does not define it
- 🟡 courses.html links to "ai-in-science" but electives-hub does not define it
- 🟡 courses.html links to "ai-agents-in-the-wild" but electives-hub does not define it
- 🟡 courses.html links to "what-s-coming-next" but electives-hub does not define it
- 🟡 courses.html links to "ai-in-game-design-i" but electives-hub does not define it
- 🟡 courses.html links to "ai-and-architecture" but electives-hub does not define it
- 🟡 courses.html links to "ai-for-graphic-design" but electives-hub does not define it
- 🟡 courses.html links to "ai-and-the-writer-s-voice" but electives-hub does not define it
- 🟡 courses.html links to "photography-and-ai" but electives-hub does not define it
- 🟡 courses.html links to "performing-arts-and-ai" but electives-hub does not define it
- 🟡 courses.html links to "storytelling-with-ai" but electives-hub does not define it
- 🟡 courses.html links to "ai-tools-for-solo-founders" but electives-hub does not define it
- 🟡 courses.html links to "ai-for-marketing-and-growth" but electives-hub does not define it
- 🟡 courses.html links to "ai-risk-for-business-leaders" but electives-hub does not define it
- 🟡 courses.html links to "funding-and-pitching-ai-ventures" but electives-hub does not define it
- 🟡 courses.html links to "ai-and-the-future-of-work" but electives-hub does not define it
- 🟡 courses.html links to "ai-for-product-development" but electives-hub does not define it
- 🟡 courses.html links to "building-an-ai-first-business" but electives-hub does not define it
- 🟡 courses.html links to "ai-work-and-automation-realities" but electives-hub does not define it
- 🟡 courses.html links to "ai-job-market-impact" but electives-hub does not define it
- 🟡 courses.html links to "ai-for-small-business-managers" but electives-hub does not define it
- 🟡 courses.html links to "building-ai-agents-i-use-cases" but electives-hub does not define it
- 🟡 courses.html links to "building-ai-agents-ii-skills" but electives-hub does not define it
- 🟡 courses.html links to "building-ai-agents-iii-tools" but electives-hub does not define it
- 🟡 courses.html links to "building-ai-agents-iv-openclaw" but electives-hub does not define it
- 🟡 courses.html links to "building-ai-agents-v-optimization" but electives-hub does not define it
- 🟡 courses.html links to "prompt-engineering-for-developers" but electives-hub does not define it
- 🟡 courses.html links to "deploying-and-monitoring-ai" but electives-hub does not define it
- 🟡 courses.html links to "rag-systems-from-scratch" but electives-hub does not define it
- 🟡 courses.html links to "working-with-the-anthropic-api" but electives-hub does not define it
- 🟡 courses.html links to "ai-security-and-red-teaming" but electives-hub does not define it
- 🟡 courses.html links to "evaluation-and-testing-for-ai" but electives-hub does not define it
- 🟡 courses.html links to "ai-code-review-fundamentals" but electives-hub does not define it
- 🟡 courses.html links to "security-auditing-ai-generated-code" but electives-hub does not define it
- 🟡 courses.html links to "code-audit-workflows-team-standards" but electives-hub does not define it
- 🟡 courses.html links to "building-agents-vertex-ai" but electives-hub does not define it
- 🟡 courses.html links to "whats-really-inside-ai" but electives-hub does not define it
- 🟡 courses.html links to "creating-with-ai-tools" but electives-hub does not define it
- 🟡 courses.html links to "vertex-ai-data-agents" but electives-hub does not define it
- 🟡 courses.html links to "make-it-yours-creating-with-ai" but electives-hub does not define it
- 🟡 courses.html links to "coded-unfair-ai-bias-exposed" but electives-hub does not define it
- 🟡 courses.html links to "ai-bias-and-fairness" but electives-hub does not define it
- 🟡 courses.html links to "ai-and-fake-information" but electives-hub does not define it
- 🟡 courses.html links to "ai-and-climate" but electives-hub does not define it
- 🟡 courses.html links to "future-of-work-ai" but electives-hub does not define it
- 🟡 courses.html links to "ai-misinformation" but electives-hub does not define it
- 🟡 courses.html links to "computer-vision-in-daily-life" but electives-hub does not define it
- 🟡 courses.html links to "explainable-ai" but electives-hub does not define it
- 🟡 courses.html links to "ai-and-your-creative-work" but electives-hub does not define it
- 🟡 courses.html links to "ai-for-job-hunting" but electives-hub does not define it
- 🟡 courses.html links to "ai-side-hustle-money" but electives-hub does not define it
- 🟡 courses.html links to "what-ai-knows-about-you" but electives-hub does not define it
- 🟡 courses.html links to "ai-alignment-for-everyone" but electives-hub does not define it
- 🟡 courses.html links to "ai-for-small-business-owners" but electives-hub does not define it
- 🟡 courses.html links to "ai-work-and-automation-deep-dive" but electives-hub does not define it
- 🟡 courses.html links to "ai-augmented-reconnaissance" but electives-hub does not define it
- 🟡 courses.html links to "ai-network-pentesting" but electives-hub does not define it
- 🟡 courses.html links to "pentesting-ai-agents" but electives-hub does not define it
- 🟡 courses.html links to "pentesting-llm-applications" but electives-hub does not define it
- 🟡 courses.html links to "ai-agent-risk-and-oversight" but electives-hub does not define it
- 🟡 courses.html links to "agile-ai-side-projects" but electives-hub does not define it
- 🟡 courses.html links to "ai-agent-safety-when-things-go-wrong" but electives-hub does not define it
- 🟡 courses.html links to "ai-hype-critical-thinking" but electives-hub does not define it
- 🟡 courses.html links to "ai-in-gaming-and-interactive-media" but electives-hub does not define it
- 🟡 courses.html links to "deep-learning-for-builders" but electives-hub does not define it
- 🟡 courses.html links to "gemini-for-college-life" but electives-hub does not define it
- 🟡 courses.html links to "wispr-flow" but electives-hub does not define it
- 🟡 courses.html links to "prompt-engineering-that-works" but electives-hub does not define it
- 🟡 courses.html links to "how-ai-actually-works" but electives-hub does not define it
- 🟡 courses.html links to "robot-speak-talk-to-ai" but electives-hub does not define it
- 🟡 courses.html links to "talking-to-ai-prompt-writing" but electives-hub does not define it
- 🟡 courses.html links to "truth-detectives-ai-and-fake-info" but electives-hub does not define it
- 🟡 courses.html links to "build-ai-workflows-no-code" but electives-hub does not define it
- 🟡 courses.html links to "digital-citizenship-and-ai" but electives-hub does not define it
- 🟡 courses.html links to "how-ai-tutors-work" but electives-hub does not define it
- 🟡 courses.html links to "spot-the-fake-ai-content" but electives-hub does not define it
- 🟡 courses.html links to "ai-lens-on-the-world" but electives-hub does not define it
- 🟡 courses.html links to "ai-tools-for-real-teaching" but electives-hub does not define it
- 🟡 courses.html links to "ai-tutor-under-the-hood" but electives-hub does not define it
- 🟡 courses.html links to "how-machines-learn" but electives-hub does not define it
- 🟡 courses.html links to "is-ai-telling-you-the-truth" but electives-hub does not define it
- 🟡 courses.html links to "is-the-robot-being-fair" but electives-hub does not define it
- 🟡 courses.html links to "pick-the-right-ai-tool" but electives-hub does not define it
- 🟡 courses.html links to "real-or-rendered" but electives-hub does not define it
- 🟡 courses.html links to "ai-autonomous-systems" but electives-hub does not define it
- 🟡 courses.html links to "ai-ethics-foundations" but electives-hub does not define it
- 🟡 courses.html links to "ai-governance-regulation" but electives-hub does not define it
- 🟡 courses.html links to "ai-safety-for-everyone" but electives-hub does not define it
- 🟡 courses.html links to "ai-safety-and-alignment-basics" but electives-hub does not define it
- 🟡 courses.html links to "ai-safety-and-alignment" but electives-hub does not define it
- 🟡 courses.html links to "conversational-ai-chatbots" but electives-hub does not define it
- 🟡 courses.html links to "deepfakes-and-synthetic-media" but electives-hub does not define it
- 🟡 courses.html links to "human-ai-interaction" but electives-hub does not define it
- 🟡 courses.html links to "claude-ai-chat" but electives-hub does not define it
- 🟡 courses.html links to "claude-cowork" but electives-hub does not define it
- 🟡 courses.html links to "claude-code" but electives-hub does not define it

</details>

---

## Summary

**3 error(s) require attention:**
1. Registry course `society` references a directory that does not exist (`/ai-academy/modules/society/`).
2. Registry course `ar-11` references a directory that does not exist (`/ai-academy/modules/ar-11/`).
3. Registry course `eval-benchmark` references a directory that does not exist (`/ai-academy/modules/eval-benchmark/`).

### Stats
- Registry courses: 131 (128 live, 3 coming soon)
- courses.html internal links checked: 163
- Electives hub `BASE_COURSES`: 0 (hub is registry-only — see Structural Note)
- Module files verified: 764
