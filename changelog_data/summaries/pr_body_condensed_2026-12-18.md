# 📋 Weekly Changelog
**Period**: 2026-12-11 to 2026-12-18

## 📊 Quick Stats
- **Active Repositories**: 24/195
- 📦 **Commits**: 86 | 🔀 **Pull Requests updated**: 105 (67 new, 69 merged) | ❗️ **Issues updated**: 3 (2 new)
## ✅ Added
*New features and additions*

### codejson-form
- [Workflows: Add environment to deploy job in checks.yml](https://github.com/GSA-SHARE-IT/codejson-form/pull/11)
- [Form: Add dropdown component ](https://github.com/GSA-SHARE-IT/codejson-form/pull/10)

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

### libyears
- Run the automatic Python fresh resolution preview directly from a trusted
- A regular installation in a CPython 3.11 macOS arm64 virtual environment
- On the public metrics checkout, static Python coverage was 0/7. The cold
- Add an explicit extended SBOM metadata budget for larger local inventories,
- Measure a separate local CycloneDX JSON 1.5 SBOM inventory using supported exact
- *...and 13 more*

### mint-app
- [[MINT-4009] Report Page New Layout](https://github.com/CMS-Enterprise/mint-app/pull/2730)

### outbounder
- **`outbounder check`** for a copy on your computer, `ORG/REPO`, or a GitHub URL, with `--tier 1`. It writes `checklist.md` and `report.json` to the output folder and prints a short summary. Exit codes: 0 clear, 1 blocked, 2 couldn't run, 3 invalid decisions file.
- **Repository hygiene checks**, using the Tier 1 rules from repo-scaffolder (`repo-scaffolder@172e445ce022`). Each required section must really be there and really be filled in: not missing, commented out, empty or still template text. While teams move over, the checklist also shows what repolinter would have said.
- **code.json checks:** valid against the CMS schema (codejson-core 0.3.0), required fields filled in, and agreeing with the repo on tier, license, repo URL, usage type, languages and GitHub topics.
- **Commit history checks** over every branch, tag and old pull request: secrets (gitleaks 8.30.1 with its built-in rules plus CMS's rules), PII numbers with format and checksum rules, internal URLs and IP addresses, credential files, data files, rude language, personal email addresses and gitleaks suppressions.
- **A fix plan** for history findings: rotate, remove from the current files, then clean up the history or start fresh (recommended when more than 5 files or more than 20 commits are affected), then ask GitHub Support to remove old pull request copies.
- *...and 4 more*

### repodive-tools
- [Add tool scripts](https://github.com/DSACMS/repodive-tools/pull/28)

### web-form-template
- [Form: Add new dropdown select component for single select questions](https://github.com/DSACMS/web-form-template/pull/6)

## 🪲 Fixed
*Bug fixes and corrections*

### emmy-app
- [Bump debug from 1.11.1 to 1.11.2 in /app](https://github.com/CMS-Enterprise/emmy-app/pull/239)

### esmd-ext-fhir-client-python
- **Code Duplication**: Eliminated duplicate files across modules
- **Import Issues**: Fixed circular imports and dependency issues
- **Configuration Loading**: Improved config file discovery and error handling
- **Token Refresh**: Fixed token expiration and refresh logic
- **Package Structure**: Proper Python package hierarchy
- *...and 5 more*

### fast-facts-2.0
- [feat: fixes icon sizing](https://github.com/DSACMS/fast-facts-2.0/pull/82)

### libyears
- Keep every retained unmeasurable Maven Declared occurrence individually visible
- Align ordinary Maven Declared measurements in a module-qualified table with
- Align human-readable dependency tables using the displayed headers and values,

### ztmf-ui
- [fix(misc#543): let admins confirm carried-forward answers after a data call closes](https://github.com/CMS-Enterprise/ztmf-ui/pull/798)
- [fix(misc#404): make the app usable down to a 640px-wide window](https://github.com/CMS-Enterprise/ztmf-ui/pull/797)

## 🔧 Changed
*Updates and modifications*

### codejson-schemas
- `$id` updated to `https://gsa-share-it.github.io/code-json-schema.json` (reflecting the repository's move from the `DSACMS` org to `GSA-SHARE-IT`).
- `permissions.usageType`
- enum: M-16-21 exemptions are removed from the schema: `exemptByIPRestriction`, `exemptByAgencySystem`, `exemptByAgencyMission`, `exemptByCIO`, and `exemptByPolicyDate`
- enum: `exemptByDisposableCode`, `exemptByExperimentalCode`, and `exemptByCommercialSoftware` are added, reflecting the SHARE IT Act's exclusions for exploratory/disposable code and commercial/COTS software.
- `identifier` added to `required`.
- *...and 17 more*

### easi-shared
- [[EASI-5068] Fail the ClamAV update Lambda when freshclam fails, and clean up superseded definitions](https://github.com/CMS-Enterprise/easi-shared/pull/46)

### esmd-ext-fhir-client-python
- **Type Hints**: Added comprehensive type annotations throughout shared utilities
- **Error Handling**: Standardized and improved error handling patterns
- **Logging**: Enhanced logging with structured output and rotation
- **Code Structure**: Better separation of concerns and modularity
- **Dependency Security**: Pinned versions to prevent security vulnerabilities
- *...and 7 more*

### libyears
- JSON consumers should accept **schema 4** for every scan. Python rows measured
- Keep ordinary directory reports focused on positively relevant ecosystems, with
- Document durable private storage for explicitly supplied approved CA bundles,
- Ordinary NuGet scans can date qualified selected versions against a disclosed
- Measure accepted NuGet project/lock snapshots with explicit package-specific
- *...and 2 more*

## 🗑️ Removed
*Deprecations and removals*

### MedicareClaimsPricerSource
- [Remove __MACOSX folders from ltch and opps binary directories](https://github.com/DSACMS/MedicareClaimsPricerSource/pull/6)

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

### libyears
- Prevent pathological backtracking when classifying npm registry versions,

## 📚 Documentation
*Documentation updates*

### fast-facts-2.0
- [Dev documentation](https://github.com/DSACMS/fast-facts-2.0/pull/81)

## 🚀 Active Repositories

- **[emmy-app](https://github.com/CMS-Enterprise/emmy-app)**: 33 commits, 42 pulls, 1 issues
- **[mint-app](https://github.com/CMS-Enterprise/mint-app)**: 8 commits, 25 pulls
- **[fast-facts-2.0](https://github.com/DSACMS/fast-facts-2.0)**: 9 commits, 3 pulls
- **[codejson-form](https://github.com/GSA-SHARE-IT/codejson-form)**: 5 commits, 3 pulls
- **[libyears](https://github.com/DSACMS/libyears)**: 7 commits
- **[ztmf](https://github.com/CMS-Enterprise/ztmf)**: 1 commits, 6 pulls
- **[MedicareClaimsPricerSource](https://github.com/DSACMS/MedicareClaimsPricerSource)**: 4 commits, 2 pulls, 1 issues
- **[codejson-schemas](https://github.com/GSA-SHARE-IT/codejson-schemas)**: 4 commits, 2 pulls
- **[ztmf-ui](https://github.com/CMS-Enterprise/ztmf-ui)**: 3 commits, 3 pulls
- **[power-platform-webres](https://github.com/CMS-Enterprise/power-platform-webres)**: 5 pulls
- *...and 14 more repositories*

---
*🤖 Generated automatically on 2026-12-18T04:09:36.665527+00:00*