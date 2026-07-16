# RFC AUTO-MAIN-META: [BOT] META change detected — MAIN (bot-health)

**Proposer:** meta-bot (automated)
**Status:** Draft
**Date Submitted:** 2026-07-15
**Cooling-Off End Date:** YYYY-MM-DD *(72 hours after submission)*
**Decision Date:** YYYY-MM-DD *(to be filled upon finalization)*

---

## 1. Problem Statement

The meta-bot detected **69 issue(s)** with the jurisdiction monitoring layer on 2026-07-15.

These issues indicate that one or more bots may have stopped running, have stale state, or that required reference files are missing. The monitoring layer is not fully operational.

**Issues found:**

- [never-run] `AR/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AR`.
- [never-run] `AU/ACT/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/ACT`.
- [never-run] `AU/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU`.
- [fetch-error] `AU/NSW/CONCORDANCE_BOT.md` — last fetch failed for `AU/NSW` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://legislation.nsw.gov.au/
- [never-run] `AU/NT/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/NT`.
- [never-run] `AU/QLD/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/QLD`.
- [never-run] `AU/SA/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/SA`.
- [never-run] `AU/TAS/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/TAS`.
- [never-run] `AU/VIC/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/VIC`.
- [never-run] `AU/WA/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/WA`.
- [never-run] `BR/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `BR`.
- [never-run] `CA/AB/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `CA/AB`.
- [never-run] `CA/FED/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `CA/FED`.
- [never-run] `CA/SK/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `CA/SK`.
- [fetch-error] `CN/CONCORDANCE_BOT.md` — last fetch failed for `CN` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.npc.gov.cn/
- [fetch-error] `DE/CONCORDANCE_BOT.md` — last fetch failed for `DE` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.gesetze-im-internet.de/geng/
- [never-run] `EU/SCE/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `EU/SCE`.
- [fetch-error] `FR/CONCORDANCE_BOT.md` — last fetch failed for `FR` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.legifrance.gouv.fr/loda/id/JORFTEXT000000684004
- [never-run] `GB/EWS/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `GB/EWS`.
- [never-run] `GB/SCT/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `GB/SCT`.
- [fetch-error] `ID/CONCORDANCE_BOT.md` — last fetch failed for `ID` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.peraturan.go.id/
- [never-run] `IN/MH/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `IN/MH`.
- [fetch-error] `IN/MULTI/CONCORDANCE_BOT.md` — last fetch failed for `IN/MULTI` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.india.gov.in/
- [never-run] `IT/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `IT`.
- [fetch-error] `JP/CONCORDANCE_BOT.md` — last fetch failed for `JP` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.japaneselawtranslation.go.jp/
- [fetch-error] `KR/CONCORDANCE_BOT.md` — last fetch failed for `KR` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.law.go.kr/
- [fetch-error] `MX/CONCORDANCE_BOT.md` — last fetch failed for `MX` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.diputados.gob.mx/LeyesBiblio/
- [never-run] `RU/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `RU`.
- [fetch-error] `SA/CONCORDANCE_BOT.md` — last fetch failed for `SA` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.my.gov.sa/
- [fetch-error] `TR/CONCORDANCE_BOT.md` — last fetch failed for `TR` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.mevzuat.gov.tr/
- [never-run] `US/CA/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `US/CA`.
- [fetch-error] `US/FED/CONCORDANCE_BOT.md` — last fetch failed for `US/FED` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.congress.gov/
- [fetch-error] `US/NY/CONCORDANCE_BOT.md` — last fetch failed for `US/NY` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.nysenate.gov/legislation/laws/CCO
- [fetch-error] `ZA/CONCORDANCE_BOT.md` — last fetch failed for `ZA` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.gov.za/
- [never-run] `AR/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AR`.
- [never-run] `AU/ACT/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/ACT`.
- [never-run] `AU/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU`.
- [never-run] `AU/NSW/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/NSW`.
- [never-run] `AU/NT/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/NT`.
- [never-run] `AU/QLD/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/QLD`.
- [never-run] `AU/SA/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/SA`.
- [never-run] `AU/TAS/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/TAS`.
- [never-run] `AU/VIC/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/VIC`.
- [never-run] `AU/WA/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/WA`.
- [never-run] `BR/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `BR`.
- [never-run] `CA/AB/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `CA/AB`.
- [never-run] `CA/FED/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `CA/FED`.
- [never-run] `CA/SK/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `CA/SK`.
- [never-run] `CN/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `CN`.
- [never-run] `DE/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `DE`.
- [never-run] `EU/SCE/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `EU/SCE`.
- [never-run] `FR/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `FR`.
- [never-run] `GB/EWS/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `GB/EWS`.
- [never-run] `GB/SCT/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `GB/SCT`.
- [never-run] `ID/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `ID`.
- [never-run] `IN/MH/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `IN/MH`.
- [never-run] `IN/MULTI/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `IN/MULTI`.
- [never-run] `IT/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `IT`.
- [never-run] `JP/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `JP`.
- [never-run] `KR/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `KR`.
- [never-run] `MX/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `MX`.
- [never-run] `RU/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `RU`.
- [never-run] `SA/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `SA`.
- [never-run] `TR/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `TR`.
- [never-run] `US/CA/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `US/CA`.
- [never-run] `US/FED/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `US/FED`.
- [never-run] `US/NY/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `US/NY`.
- [never-run] `ZA/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `ZA`.
- [missing-core-intents] `00_CORE/core_intents.json` missing — intent propagation has no alpha catalogue.

---

## 2. Proposed Solution

Review each issue listed in Section 1 and apply the appropriate correction:

1. **Stale state** — Verify that the GitHub Actions workflow for the affected bot is enabled and has run recently. Check for workflow errors.
2. **Never-run** — Trigger the bot workflow manually via `workflow_dispatch` to initialize the bot state.
3. **Missing REF/BLUEPRINT.json** — Create the file by copying `TEMPLATE/BLUEPRINT.json.template` and filling in all fields.
4. **Invalid JSON** — Open the state file and fix the syntax error, or delete it to force the bot to reinitialise on its next run.

---

## 3. Supporting Evidence

Automated meta-health scan of all jurisdiction bot states on 2026-07-15. Max allowed staleness: 14 days. Checked: stale/never-run state files, missing REF/BLUEPRINT.json, invalid JSON in .bot_state/.

---

## 4. Impact Analysis

**Mission alignment** — How does this proposal directly serve the organization's defined purpose?

**Neutrality check** — Confirm that this proposal does not conflict with the institutional neutrality principle (Core, Section 3).

**Resource requirements** — Estimate the capital, labor, or time required for implementation.

**Risks** — Identify potential negative consequences or unintended effects.

---

## 5. Alternatives Considered

List other solutions that were evaluated and briefly explain why they were not retained.

| Alternative | Reason for Rejection |
|---|---|
| *[Description]* | *[Rationale]* |

---

## 6. Review Record

*This section is maintained by Maintainers during the deliberation period.*

### Principled Objections

| Objection | Raised By | Core Principle Affected | Status |
|---|---|---|---|
| *[Description]* | *meta-bot (automated)* | *[Section reference]* | Open / Resolved / Overruled |

### Amendments

| Amendment | Date | Description |
|---|---|---|
| *[Number]* | *YYYY-MM-DD* | *[Summary of modification]* |

*Each amendment resets the 72-hour cooling-off period.*

---

## 7. Decision

**Outcome:** Accepted | Rejected
**Decided by:** [Name / Role]
**Date:** YYYY-MM-DD
**Rationale:** [Brief summary of the reasoning behind the decision]

---

*This proposal is governed by the [Decision Process](../01_GOVERNANCE/DECISION_PROCESS.md) and the [project licensing](../LICENSE.md).*


---

## Detailed Issue List

- [never-run] `AR/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AR`.
- [never-run] `AU/ACT/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/ACT`.
- [never-run] `AU/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU`.
- [fetch-error] `AU/NSW/CONCORDANCE_BOT.md` — last fetch failed for `AU/NSW` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://legislation.nsw.gov.au/
- [never-run] `AU/NT/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/NT`.
- [never-run] `AU/QLD/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/QLD`.
- [never-run] `AU/SA/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/SA`.
- [never-run] `AU/TAS/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/TAS`.
- [never-run] `AU/VIC/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/VIC`.
- [never-run] `AU/WA/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `AU/WA`.
- [never-run] `BR/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `BR`.
- [never-run] `CA/AB/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `CA/AB`.
- [never-run] `CA/FED/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `CA/FED`.
- [never-run] `CA/SK/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `CA/SK`.
- [fetch-error] `CN/CONCORDANCE_BOT.md` — last fetch failed for `CN` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.npc.gov.cn/
- [fetch-error] `DE/CONCORDANCE_BOT.md` — last fetch failed for `DE` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.gesetze-im-internet.de/geng/
- [never-run] `EU/SCE/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `EU/SCE`.
- [fetch-error] `FR/CONCORDANCE_BOT.md` — last fetch failed for `FR` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.legifrance.gouv.fr/loda/id/JORFTEXT000000684004
- [never-run] `GB/EWS/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `GB/EWS`.
- [never-run] `GB/SCT/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `GB/SCT`.
- [fetch-error] `ID/CONCORDANCE_BOT.md` — last fetch failed for `ID` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.peraturan.go.id/
- [never-run] `IN/MH/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `IN/MH`.
- [fetch-error] `IN/MULTI/CONCORDANCE_BOT.md` — last fetch failed for `IN/MULTI` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.india.gov.in/
- [never-run] `IT/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `IT`.
- [fetch-error] `JP/CONCORDANCE_BOT.md` — last fetch failed for `JP` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.japaneselawtranslation.go.jp/
- [fetch-error] `KR/CONCORDANCE_BOT.md` — last fetch failed for `KR` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.law.go.kr/
- [fetch-error] `MX/CONCORDANCE_BOT.md` — last fetch failed for `MX` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.diputados.gob.mx/LeyesBiblio/
- [never-run] `RU/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `RU`.
- [fetch-error] `SA/CONCORDANCE_BOT.md` — last fetch failed for `SA` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.my.gov.sa/
- [fetch-error] `TR/CONCORDANCE_BOT.md` — last fetch failed for `TR` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.mevzuat.gov.tr/
- [never-run] `US/CA/CONCORDANCE_BOT.md` — no state file found for bot type `CONCORDANCE`. The bot has never run for `US/CA`.
- [fetch-error] `US/FED/CONCORDANCE_BOT.md` — last fetch failed for `US/FED` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.congress.gov/
- [fetch-error] `US/NY/CONCORDANCE_BOT.md` — last fetch failed for `US/NY` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.nysenate.gov/legislation/laws/CCO
- [fetch-error] `ZA/CONCORDANCE_BOT.md` — last fetch failed for `ZA` (source may block bots or URL is wrong). last_attempt=2026-07-13 url=https://www.gov.za/
- [never-run] `AR/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AR`.
- [never-run] `AU/ACT/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/ACT`.
- [never-run] `AU/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU`.
- [never-run] `AU/NSW/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/NSW`.
- [never-run] `AU/NT/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/NT`.
- [never-run] `AU/QLD/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/QLD`.
- [never-run] `AU/SA/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/SA`.
- [never-run] `AU/TAS/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/TAS`.
- [never-run] `AU/VIC/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/VIC`.
- [never-run] `AU/WA/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `AU/WA`.
- [never-run] `BR/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `BR`.
- [never-run] `CA/AB/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `CA/AB`.
- [never-run] `CA/FED/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `CA/FED`.
- [never-run] `CA/SK/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `CA/SK`.
- [never-run] `CN/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `CN`.
- [never-run] `DE/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `DE`.
- [never-run] `EU/SCE/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `EU/SCE`.
- [never-run] `FR/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `FR`.
- [never-run] `GB/EWS/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `GB/EWS`.
- [never-run] `GB/SCT/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `GB/SCT`.
- [never-run] `ID/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `ID`.
- [never-run] `IN/MH/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `IN/MH`.
- [never-run] `IN/MULTI/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `IN/MULTI`.
- [never-run] `IT/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `IT`.
- [never-run] `JP/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `JP`.
- [never-run] `KR/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `KR`.
- [never-run] `MX/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `MX`.
- [never-run] `RU/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `RU`.
- [never-run] `SA/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `SA`.
- [never-run] `TR/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `TR`.
- [never-run] `US/CA/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `US/CA`.
- [never-run] `US/FED/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `US/FED`.
- [never-run] `US/NY/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `US/NY`.
- [never-run] `ZA/LANGUAGE_COMPLIANCE_BOT.md` — no state file found for bot type `LANGUAGE_COMPLIANCE`. The bot has never run for `ZA`.
- [missing-core-intents] `00_CORE/core_intents.json` missing — intent propagation has no alpha catalogue.


---

## Hierarchy reminder (Mutua top-down)

1. **Local statute / public law** always prevails.
2. **Mutua Core** (`00_CORE/`) holds universal intent (mission, evidence, neutrality, deliberation, reserves).
3. **Jurisdiction modules** adapt Core expression to local law — they do not invent cross-jurisdiction mixes.
4. Prefer changing *local expression* in this jurisdiction; if universal intent must change, open a **main** RFC in `04_RFC/` and update Core after review.
5. After a local improvement, bots should re-scan **sibling** jurisdictions for the same Core intent (adapted wording), never copy-paste foreign statute text.

See `07_AUTOMATION/TOP_DOWN_ADAPTATION.md`.
