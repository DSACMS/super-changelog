# 📋 Weekly Changelog
**Period**: 2026-12-18 to 2026-12-25

## 📊 Quick Stats
- **Active Repositories**: 18/195
- 📦 **Commits**: 60 | 🔀 **Pull Requests updated**: 86 (59 new, 51 merged) | ❗️ **Issues updated**: 3 (0 new)
## ✅ Added
*New features and additions*

### codejson-schemas
- `identifier` field — a persistent unique ID used to track an asset across renames/migrations. Added to `properties` (right after `name`) and to `required`.
- `downloads` property added to `reuseFrequency.properties`, alongside the existing `forks` and `clones`.
- `feedbackMechanism` (singular)
- `version`, `homepageURL`, `downloadURL`, `disclaimerURL`, `disclaimerText`, `relatedCode`, `reusedCode`, `partners` added as optional fields, taken from original [M-16-21 code.json schema](https://github.com/GSA/code-gov-data/tree/master/schemas)
- `AIUseCaseID` added for assisting with agency collection of their AI Use Case Inventory as part of M-25-21 compliance
- *...and 3 more*

### esmd-ext-fhir-client-python
- **Shared Utilities Package**: Created `esmd_shared` package to eliminate code duplication
- Enhanced `EsmdAuthClient` with token caching, better error handling, and type hints
- Improved `ConfigUtility` with environment variable support and validation
- Advanced `logger` module with file rotation and configurable formatting
- **Comprehensive Documentation**: Complete README.md with installation, usage, and API documentation
- *...and 19 more*

### outbounder
- **`outbounder check <folder> --tier <1–4>`** for a clone on your computer. It writes `tierN-checklist.md` (for example `tier2-checklist.md`) and `report.json` to the output folder and prints a short summary. While it runs, a terminal shows which step it's on; piped output and CI logs never contain that line. Exit codes: 0 clear, 1 blocked, 2 couldn't run.
- **Repository hygiene checks**, using each tier's rules and checklist from repo-scaffolder (`repo-scaffolder@172e445ce022`). Each required section must really be there and really be filled in: not missing, commented out, empty or still template text.
- **code.json checks:** valid against the CMS schema (codejson-core 0.3.0), required fields filled in, and agreeing with the repo on tier, license, repo URL, usage type and languages.
- **Commit history checks** over every branch, tag and fetched old pull request: secrets (gitleaks 8.30.1 with its built-in rules plus CMS's rules), PII numbers with format and checksum rules, internal URLs and IP addresses, credential files, data files and gitleaks suppressions. A secret that a built-in rule and a CMS rule both match is reported once.
- **Redacted lines for secrets:** each secret finding in `report.json` carries its line of code with every matched value replaced by `[redacted]`, so an agent can judge it without seeing the secret. It's left out for files that may hold real data.
- *...and 3 more*

## 🪲 Fixed
*Bug fixes and corrections*

### emmy-app
- [fix: patch Ruby/JS dependencies for CVEs flagged by bundler-audit/npm audit](https://github.com/CMS-Enterprise/emmy-app/pull/270)

### esmd-ext-fhir-client-python
- **Code Duplication**: Eliminated duplicate files across modules
- **Import Issues**: Fixed circular imports and dependency issues
- **Configuration Loading**: Improved config file discovery and error handling
- **Token Refresh**: Fixed token expiration and refresh logic
- **Package Structure**: Proper Python package hierarchy
- *...and 5 more*

## 🔧 Changed
*Updates and modifications*

### codejson-index
- [Updating agency-index schema to use v1](https://github.com/GSA-SHARE-IT/codejson-index/pull/2)

### codejson-schemas
- `$id` updated to `https://gsa-share-it.github.io/code-json-schema.json` (reflecting the repository's move from the `DSACMS` org to `GSA-SHARE-IT`).
- `permissions.usageType`
- enum: M-16-21 exemptions are removed from the schema: `exemptByIPRestriction`, `exemptByAgencySystem`, `exemptByAgencyMission`, `exemptByCIO`, and `exemptByPolicyDate`
- enum: `exemptByDisposableCode`, `exemptByExperimentalCode`, and `exemptByCommercialSoftware` are added, reflecting the SHARE IT Act's exclusions for exploratory/disposable code and commercial/COTS software.
- `identifier` added to `required`.
- *...and 16 more*

### emmy-app
- [FFS-5172: Update table header colors and highlighting in PDF reports](https://github.com/CMS-Enterprise/emmy-app/pull/269)

### esmd-ext-fhir-client-python
- **Type Hints**: Added comprehensive type annotations throughout shared utilities
- **Error Handling**: Standardized and improved error handling patterns
- **Logging**: Enhanced logging with structured output and rotation
- **Code Structure**: Better separation of concerns and modularity
- **Dependency Security**: Pinned versions to prevent security vulnerabilities
- *...and 7 more*

### power-platform-webres
- [Requester experience improvements](https://github.com/CMS-Enterprise/power-platform-webres/pull/70)

## 🗑️ Removed
*Deprecations and removals*

### codejson-schemas
- `categories`, `feedbackMechanisms` (plural, replaced by singular `feedbackMechanism`), `localisation`, `longDescription`, `platforms`, `softwareType` — these agency-extension-style fields were dropped from the generic gov-wide schema.

### power-platform-webres
- [PPE-178 Remove Required from Activity Logs](https://github.com/CMS-Enterprise/power-platform-webres/pull/69)

## 🔒 Security
*Security improvements*

### esmd-ext-fhir-client-python
- **Dependency Pinning**: All dependencies are pinned to specific versions
- **Environment Variables**: Sensitive configuration moved to environment variables
- **Token Security**: Improved token handling and storage
- **Input Validation**: Better validation of configuration and input data
- **Token Caching**: Reduced authentication overhead with intelligent caching
- *...and 13 more*

### power-platform-webres
- [Ppe 165/security approval consolidation](https://github.com/CMS-Enterprise/power-platform-webres/pull/71)

## 🚀 Active Repositories

- **[emmy-app](https://github.com/CMS-Enterprise/emmy-app)**: 28 commits, 32 pulls, 1 issues
- **[mint-app](https://github.com/CMS-Enterprise/mint-app)**: 7 commits, 20 pulls
- **[power-platform-webres](https://github.com/CMS-Enterprise/power-platform-webres)**: 8 commits, 7 pulls
- **[ospo-guide](https://github.com/DSACMS/ospo-guide)**: 6 commits, 3 pulls
- **[ztmf](https://github.com/CMS-Enterprise/ztmf)**: 1 commits, 7 pulls, 2 issues
- **[easi-app](https://github.com/CMS-Enterprise/easi-app)**: 1 commits, 6 pulls
- **[nist-decoder-ring-cisa](https://github.com/CMS-Enterprise/nist-decoder-ring-cisa)**: 1 commits, 3 pulls
- **[govcode-index](https://github.com/GSA-SHARE-IT/govcode-index)**: 3 commits
- **[repodive-tools](https://github.com/DSACMS/repodive-tools)**: 2 pulls
- **[super-changelog](https://github.com/DSACMS/super-changelog)**: 2 pulls
- *...and 8 more repositories*

---
*🤖 Generated automatically on 2026-12-25T04:51:18.588574+00:00*