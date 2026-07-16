# Mutua Standard (`mutua-spec`)

Normative core of the Mutua ecosystem: principles, intents, governance process, Standard RFCs, and license.

**Not** the public marketing hub — that is [`azdak919/mutua`](https://github.com/azdak919/mutua).

## Constitution

The **canonical** `SOUL.md` lives in **[`azdak919/mutua`](https://github.com/azdak919/mutua/blob/main/SOUL.md)**.

This repository carries a **distributed copy** for offline reading of the Standard. CI fails if the copy diverges from the hub. Edit SOUL only on `mutua`.

## Layout

| Path | Role |
|------|------|
| `00_CORE/` | Foundational principles + `core_intents.json` |
| `01_GOVERNANCE/` | Roles, decisions, contribution |
| `02_LEGAL/` | Universal legal templates (planned) |
| `04_RFC/` | RFCs changing the *Standard* |
| `LICENSE.md` | COSL-1.0 |
| `SOUL.md` | Distributed constitutional copy (synced from hub) |

## History and provenance

This repository was **extracted with `git filter-repo`** from [`azdak919/mutua`](https://github.com/azdak919/mutua) (the original project, formerly `coop-os-draft`, renamed to `mutua`).

- Tip of extraction: monorepo tag `legacy-monorepo-final` on `mutua`
- Commit history for Standard paths is preserved (authors, dates, messages)
- Full pre-split monorepo: tag `legacy-monorepo-final` and optional archive [`mutua-legacy`](https://github.com/azdak919/mutua-legacy)

## Ecosystem (owner: `azdak919`)

| Repo | Role |
|------|------|
| [mutua](https://github.com/azdak919/mutua) | Hub + canonical SOUL |
| [mutua-jurisdictions](https://github.com/azdak919/mutua-jurisdictions) | Local law modules |
| [mutua-studio](https://github.com/azdak919/mutua-studio) | Founder product |
| [mutua-ops](https://github.com/azdak919/mutua-ops) | Bots & CI factory |

## License and reuse

- **License:** COSL-1.0 Draft — [`LICENSE.md`](./LICENSE.md)
- **Matrix (hub):** https://github.com/azdak919/mutua/blob/main/LICENSING.md
- **Canonical SOUL:** https://github.com/azdak919/mutua/blob/main/SOUL.md (distributed copy here is CI-checked)

This repository holds normative Standard materials. Attribution and share-alike under COSL-1.0 apply to Modified Versions of the System. No silent relicense.
