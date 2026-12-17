# Root-Cause Bug Diagnosis & Surgical Fix (`root-cause-bugfix`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-prompts-7c3aed.svg)](https://marketplace.ostrojs.com/prompts/root-cause-bugfix)
[![Category](https://img.shields.io/badge/Category-debugging-f59e0b.svg)](https://marketplace.ostrojs.com/prompts/root-cause-bugfix)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/prompts/root-cause-bugfix)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fprompts-1f2937.svg)](https://github.com/OstroCowork/root-cause-bugfix)

Traces a bug to its upstream contract/state root cause, applies a minimal fix, and adds a regression test.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`prompt.json`](./prompt.json) | Canonical prompt manifest, variables schema, governance fields, and repository metadata |
| [`PROMPT.md`](./PROMPT.md) | Prompt template enforcing root-cause diagnosis and minimal surgical repair |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Variables & Governance

- **Extension Type:** `prompts` (`debugging`)
- **Publisher Tier:** `official_optional` · **Audience:** `system_only` · **Removable:** `true`
- **Invocation:** `@prompts:root-cause-bugfix`

| Variable | Required | Purpose |
| :--- | :--- | :--- |
| `symptom` | Declared in `variables` | Observed error, failing behavior, or bug symptom to diagnose |

---

## Structured Prompt Blueprint & Review Criteria (`PROMPT.md`)

1. **Execution Path & Root-Cause Statement**
   - Trace the exact execution path from trigger to failure and state the confirmed root cause concisely in 1–2 sentences.
2. **Surgical Root-Cause Fix**
   - Apply the smallest surgical fix at the root cause without unrelated refactoring.
3. **Regression Proof**
   - Add or run a targeted automated test and type-check to prove the fix and prevent regressions.

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/prompts/root-cause-bugfix](https://marketplace.ostrojs.com/prompts/root-cause-bugfix)
- **Repository:** [https://github.com/OstroCowork/root-cause-bugfix](https://github.com/OstroCowork/root-cause-bugfix)
- **Issues:** [https://github.com/OstroCowork/root-cause-bugfix/issues](https://github.com/OstroCowork/root-cause-bugfix/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
