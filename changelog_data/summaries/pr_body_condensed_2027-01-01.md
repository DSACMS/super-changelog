# 📋 Weekly Changelog
**Period**: 2026-12-25 to 2027-01-01

## 📊 Quick Stats
- **Active Repositories**: 38/195
- 📦 **Commits**: 20 | 🔀 **Pull Requests updated**: 87 (66 new, 24 merged) | ❗️ **Issues updated**: 1 (0 new)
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
- **Commit messages** are checked for secrets, PII and internal hosts across all scanned refs.
- *...and 4 more*

## 🪲 Fixed
*Bug fixes and corrections*

### esmd-ext-fhir-client-python
- **Code Duplication**: Eliminated duplicate files across modules
- **Import Issues**: Fixed circular imports and dependency issues
- **Configuration Loading**: Improved config file discovery and error handling
- **Token Refresh**: Fixed token expiration and refresh logic
- **Package Structure**: Proper Python package hierarchy
- *...and 5 more*

## 🔧 Changed
*Updates and modifications*

### codejson-schemas
- `$id` updated to `https://gsa-share-it.github.io/code-json-schema.json` (reflecting the repository's move from the `DSACMS` org to `GSA-SHARE-IT`).
- `permissions.usageType`
- enum: M-16-21 exemptions are removed from the schema: `exemptByIPRestriction`, `exemptByAgencySystem`, `exemptByAgencyMission`, `exemptByCIO`, and `exemptByPolicyDate`
- enum: `exemptByDisposableCode`, `exemptByExperimentalCode`, and `exemptByCommercialSoftware` are added, reflecting the SHARE IT Act's exclusions for exploratory/disposable code and commercial/COTS software.
- `identifier` added to `required`.
- *...and 16 more*

### esmd-ext-fhir-client-python
- **Type Hints**: Added comprehensive type annotations throughout shared utilities
- **Error Handling**: Standardized and improved error handling patterns
- **Logging**: Enhanced logging with structured output and rotation
- **Code Structure**: Better separation of concerns and modularity
- **Dependency Security**: Pinned versions to prevent security vulnerabilities
- *...and 7 more*

## 🗑️ Removed
*Deprecations and removals*

### codejson-schemas
- `categories`, `feedbackMechanisms` (plural, replaced by singular `feedbackMechanism`), `localisation`, `longDescription`, `platforms`, `softwareType` — these agency-extension-style fields were dropped from the generic gov-wide schema.

## 🔒 Security
*Security improvements*

### esmd-ext-fhir-client-python
- **Dependency Pinning**: All dependencies are pinned to specific versions
- **Environment Variables**: Sensitive configuration moved to environment variables
- **Token Security**: Improved token handling and storage
- **Input Validation**: Better validation of configuration and input data
- **Token Caching**: Reduced authentication overhead with intelligent caching
- *...and 13 more*

## 🚀 Active Repositories

- **[emmy-app](https://github.com/CMS-Enterprise/emmy-app)**: 10 commits, 21 pulls, 1 issues
- **[mint-app](https://github.com/CMS-Enterprise/mint-app)**: 4 commits, 23 pulls
- **[easi-app](https://github.com/CMS-Enterprise/easi-app)**: 1 commits, 7 pulls
- **[super-changelog](https://github.com/DSACMS/super-changelog)**: 3 pulls
- **[govcode-index](https://github.com/GSA-SHARE-IT/govcode-index)**: 3 commits
- **[ztmf](https://github.com/CMS-Enterprise/ztmf)**: 3 pulls
- **[repodive-tools](https://github.com/DSACMS/repodive-tools)**: 2 pulls
- **[outbounder](https://github.com/DSACMS/outbounder)**: 1 commits, 1 pulls
- **[cms-gource](https://github.com/DSACMS/cms-gource)**: 1 pulls
- **[form-demo](https://github.com/DSACMS/form-demo)**: 1 pulls
- *...and 28 more repositories*

---
*🤖 Generated automatically on 2027-01-01T05:38:32.656957+00:00*