# Changelog

All notable changes to pololei are documented in this file. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Each release also has its own API
reference in `docs/api/<version>.md`.

## [Unreleased]

### Added

- Library comparison of pololei 1.1.0 with 20 Java IBAN/BIC libraries (iban4j, jbanking, iban-commons,
  java-iban, iban4g, Prowide Core and others): `docs/library-comparison/index.html` (German) and
  `feature-matrix.html` (English) with a feature matrix, the capabilities pololei lacks, technical differences,
  national country rules and a selection guide; the website has the page `library-comparison.html`, linked in the
  documentation navigation and the sitemap. It compares documentation and release sources of 29 November 2026
  and contains no measurements. The written comparison (German) is `Comparsion.md`, with the inventory, the
  feature matrix and the sources and method in `docs/library-comparison/*.md`.
- The workflow `update-owasp-image.yaml` keeps the digest of the OWASP database image in `build.yaml`
  current: every Sunday it runs `scripts/ci/update-owasp-image.sh --apply` and proposes a new digest as a
  pull request to `dev` with auto-merge. GitHub merges it once the required checks of `dev` are green, so
  the `owasp` job (age check and scan) runs on the new digest first; a red build leaves the pull request
  open. Auto-merge needs "Allow auto-merge" and a rule for `dev` that requires the build job; without a
  required check the pull request is left for a manual merge. For the build to start on that pull request,
  store a token as the secret `OWASP_IMAGE_UPDATE_TOKEN`.
- The workflow `report-owasp-image-failure.yaml` opens an issue (or comments on the open one) when the build
  of the pull request `chore/owasp-image-update` fails, so a blocked image update is noticed.

### Changed

- CI: the step "Extract Maven project version" of the deploy job prints the Maven error when it fails
  (before, the error was swallowed by the command substitution and only "exit code 1" showed up) and
  retries downloads from Maven Central.
- CI: the `owasp` job runs on the OWASP database image of 2026-12-01 and waits for the `ci-scripts` job;
  changes to `Comparsion.md` alone no longer start a push build.
- The README now states the versioning policy: version numbers are based on Semantic Versioning, but small API
  changes, such as new components of a record, are part of a minor release, and a major release is reserved for
  large changes that are collected. Minor releases usually appear every four to eight weeks. See
  [Versioning and release cadence](README.md#versioning-and-release-cadence).
- The README links the guides on the website, and the pages in `docs/` link their English and German version there.

### Fixed

- The project and source code links in the POMs of the modules no longer lead to missing pages: Maven appended the
  artifact ID to the inherited address. The project link now opens the
  [Pololei website](https://www.nalukit.org/content/pololei/index.html).

## [1.1.0] - 2026-11-29

See the [API reference for 1.1.0](docs/api/1.1.0.md). This release adds release evidence (test evidence, release preparation script) and more public test data; the library API is unchanged compared with 1.0.0.

### Added

- Test evidence of the release run: the GitHub release carries `pololei-<version>-test-evidence.tar.gz`
  (Surefire and Failsafe reports of Java 21 and 25 and the identifier corpus, tool versions of each job,
  workflow and POMs), the summary `pololei-<version>-test-evidence.json` and `SHA256SUMS-test-evidence`.
  The archive and the SBOMs carry a build provenance attestation. See `SECURITY.md`.
- `scripts/release/prepare-release.sh` makes the mechanical changes of a release (version, supported line in
  `SECURITY.md`, `CHANGELOG.md` section, API reference, README versions) and runs `check-release.sh`.
- The public identifier corpus has 59 more IBANs from Commons Validator, iban4j and ibantools (Apache-2.0 and
  MIT test files, commit-pinned, with their license texts). Only values with an upstream statement are taken.
  The expected results come from the IBAN registry and an independent check, not from pololei.
- Tests of random IBANs with a fixed bank for NO (banks `8601` and `0000`) and SK (bank `1200`): the bank code
  is kept, the same seed gives the same IBAN, and an IBAN with damaged national check digits is rejected.

### Changed

- The CI uploads the test reports of every run, not only of failed ones, and records the tool versions. The
  release dry-run checks the SBOMs, and the new job `ci-scripts` runs the script tests on every build and
  must succeed before a deploy.

## [1.0.0] - 2026-11-26

### Fixed

- `INVALID_NATIONAL_CHECK_DIGITS` from `IbanBuilder.build()` and `buildRandom(...)` (no valid national check
  digits for the given BBAN) now has `nationalCheck()` `FAILED`, as from the validator; it was `NOT_PERFORMED`.
  Such results and their `InvalidIbanException` can be serialized with Java serialization and GWT-RPC, which
  reject inconsistent results.
- `Iban.field(ACCOUNT_NUMBER)` of Hungarian IBANs returns the 16 character national account number of
  BBAN positions 9-24. It started at position 8 with the routing check digit and lost the last digit
  (iban4j #64, #83). The check digit over bank and branch is the new field
  `BbanField.ROUTING_CHECK_DIGIT`; HU has no `NATIONAL_CHECK_DIGITS` field any more.
  The JavaDoc of `BbanField.ACCOUNT_NUMBER` and `docs/bban-fields.md` now state that the scope of the account
  number depends on the country layout.

### Added

- `Bic.of(institutionCode, countryCode, locationCode[, branchCode])`: builds a BIC from its components with the
  validation rules of `Bic.parse` (iban4j #62).
- `Bic.random(...)`: random BIC test data with an injectable `Random`, a settable country and 8 or 11 characters
  (iban4j #43). The BIC is syntactically valid, not a test BIC, and not guaranteed to be unassigned.
- Release evidence for audits: every module and the parent POM are published with their SBOM in
  CycloneDX format (`<artifact>-<version>-cyclonedx.json`, runtime dependencies only, without
  `provided` ones such as `gwt-user`); a release is not collected if one of them is missing; the build is reproducible (fixed archive timestamp, set
  to the commit time of the release); the release JARs carry a GitHub build provenance
  attestation; the GitHub release lists the JARs, SBOMs, `SHA256SUMS` (JARs and SBOMs), the OWASP
  Dependency-Check report of the release build with `SCAN-SHA256SUMS`, and the changes of the version.
  `scripts/release/collect-release-files.sh` collects these files, also to rebuild and compare a
  release. `SECURITY.md` describes how releases are built and how to verify them.
- Regression cases for the eight examples of iban4j #188 (FK, MN, NI, SO, HN, YE; PK and UA with a letter in
  the account part) in the issue corpus `issue-cases.tsv`, now 32 original issue/IBAN pairs, with the
  negative counterparts NI04 (wrong check digits) and a PK IBAN with a numeric bank code, also under GWT
  (`GwtTestNational`). Tests only; the validation is unchanged.
- Public identifier corpus `test-pololei-corpus` (profile `corpus`, part of every CI build, never
  published): 1165 IBANs, BICs and Creditor Identifiers from the unchanged, commit-pinned test files
  of python-stdnum, Apache Commons Validator, schwifty, sepa_king and its successor sepa_rator, with
  SHA-256 and license of every file, a reviewed expectation for every value and the reason for each of
  the 49 differences
  to the upstream statement. 67 EPC QR code cases from the tests of girocode, payme,
  sepa-payment-qr-code and segno, including both examples of EPC069-12, compare the payloads of
  `pololei-epc` byte for byte or the rejected inputs; 9 differences are explained. `scripts/fixtures.py`
  verifies and restores the files.
- The SWIFT IBAN registry file the country data is generated from is pinned by release and SHA-256
  in `scripts/registry/registry-source.properties`; `generate-registry.sh` rejects any other file
  and writes the SHA-256 to `IbanRegistryData`. `IbanRegistrySourceTest` keeps the pinned values,
  the generated class and `docs/registry-audit.md` in line.

### Changed

- Release process: `scripts/release/check-release.sh <version>` checks release version, Git tag,
  `pom.xml`, `SECURITY.md`, `CHANGELOG.md`, README and the versioned API reference
  `docs/api/<version>.md`; `--site <dir>` also checks the website and `--artifacts` builds the
  quickstart of the reference against the published artifacts. Pull requests against `main` run the
  static checks, so an inconsistent release is found before the merge. The deploy job of `dev` and
  `main` is one job; the release files are prepared and kept as an artifact before anything is
  published, an interrupted release is completed by re-running the job: no second Central upload
  (the complete publication set of JARs, POMs and SBOMs is compared, and the records and Portal
  state of a started deployment are checked), no second GitHub release (it stays a draft until all
  assets are there and their content is verified; a later OWASP report never replaces the original).
- `check-release.sh --site` checks release and source commit in the sidebar of every pololei
  documentation page of the website, as for paniolo.
- CI: weekly build for new vulnerabilities in unchanged dependencies, dependency updates only in
  that build, Dependabot for GitHub Actions and Maven, least-privilege permissions, and the OWASP
  Dependency-Check version in the parent POM. The OWASP database image is pinned by digest
  (`scripts/ci/update-owasp-image.sh` updates it); its NVD data must not be older than 14 days,
  read from the update metadata of the database (`scripts/ci/check-owasp-db-age.sh`). Every build
  runs the standard JavaDoc with doclint, so missing documentation fails before a release.
- `pololei-gwt` is packaged by the `maven-jar-plugin`, because `gwt:package-lib` ignores the fixed
  archive timestamp. The JAR has the same entries as before.
- README dependency snippets use the published release instead of a `${pololei.version}`
  placeholder.
- `generate-registry.sh` takes only the registry file; release and SHA-256 come from
  `scripts/registry/registry-source.properties`.
- Build plugins and test dependencies on the versions of the other NaluKit projects: JUnit 6.1.3,
  maven-compiler-plugin 3.16.0, maven-javadoc-plugin 3.12.0, flatten-maven-plugin 1.9.0,
  maven-resources-plugin 3.5.0; gwt-maven-plugin 1.3.0.
- Further build plugin updates (Dependabot): maven-enforcer-plugin 3.7.0, license-maven-plugin 5.1.2,
  maven-jar-plugin 3.5.1, maven-gpg-plugin 3.2.8, maven-source-plugin 3.4.0, maven-surefire-plugin 3.6.1,
  central-publishing-maven-plugin 0.12.0, and H2 2.5.252 for the database of OWASP Dependency-Check. They
  affect only the build; pololei still has no runtime dependencies.
- Documentation checked against the code: JavaDoc of `Iban`, `Bic`, `IbanBuilder` and `ValidationResult`
  (whitespace handling of `Bic.random(...)`, positions of `ValidationResult`, exceptions of `buildRandom`);
  `docs/bban-fields.md` (the fields are released since 1.0.0-rc01); the migration guides name
  `pololei-creditor` and state that J2CL is not tested; README, migration guides and
  `docs/national-checks.md` say that messages never contain the *complete* input; README sections on
  thread safety (`CreditorIdentifier`, `Bic.random`, own `NationalCheck` rules) and contact.

### Changed behaviour

- `IbanRegistry.source()` returns `SWIFT IBAN Registry Release 103`. The country data is unchanged: the
  registry file pololei is generated from is release 103 (September 2026), which was labelled release 100
  before; see [docs/registry-audit.md](docs/registry-audit.md#release-of-the-registry-file).
- `EpcQrPayload.Builder` rejects a text field that consists of whitespace only (spaces, tabs, no-break
  spaces) with `<field> must not consist of whitespace only`; before, such a value was written to the
  payload, and a name of spaces satisfied the mandatory name. `null` and empty strings still mean
  "not set", and whitespace around a value is still kept.

## [1.0.0-rc01] - 2026-11-03

Closes the functional gaps found by comparing pololei with iban4j. Remaining differences are
deliberate and documented in [docs/migration-iban4j.md](docs/migration-iban4j.md) (*Fields that differ*, *Behaviour
that changes*) and [docs/registry-audit.md](docs/registry-audit.md). All API changes are additive; existing calls
keep their results unless listed under *Changed behaviour*.

### Added

- National check digits: `IbanValidator` with `NationalCheckMode` (`OFF`, `IF_SUPPORTED`, `REQUIRED`), rules for
  BA, BE, ES, FI, FR, IT, MC, ME, MK, NO, PT, RS, SI, SK, SM and TN in `io.github.nalukit.pololei.national`
  ([docs/national-checks.md](docs/national-checks.md)).
- `ValidationResult.nationalCheck()`, `rule()` and `lastPosition()`; `IbanError.INVALID_NATIONAL_CHECK_DIGITS`,
  `NATIONAL_CHECK_NOT_SUPPORTED` and `UNDEFINED_FIELD`.
- BBAN fields: `BbanField`, `BbanLayout`, `IbanCountry.bbanLayout()`, `Iban.field(BbanField)`, `Iban.fields()`,
  `IbanBuilder.field(BbanField, String)` ([docs/bban-fields.md](docs/bban-fields.md)).
- `Bban.validate(country, bban)` and `Bban.validateField(country, field, value)`.
- `IbanBuilder.nationalCheckDigits(true)` calculates national check digits; `IbanBuilder.buildRandom(Random)` fills
  missing parts at random and keeps the given ones.
- Padding of bank and branch identifier (`padBankIdentifier`, `padBranchIdentifier`) and a configurable
  `paddingCharacter`.
- New module `pololei-epc`: EPC QR code (GiroCode) payloads, versions 001 and 002, UTF-8 and ISO 8859-1, JVM and GWT.
- Stable JPMS names: `Automatic-Module-Name` `io.github.nalukit.pololei` and `io.github.nalukit.pololei.epc`.
- `CharacterType.randomChar(Random)` is public.
- National BBAN layouts for AL, DJ, EE, FO, HU, MR, PL, SE, TL, TR and XK: national check digits and the national
  account number are separate fields. For AL and PL `NATIONAL_CHECK_DIGITS` lies within the registry branch or bank
  identifier; `BbanField.RESERVED` is the reserved position 6 of Turkiye.
- Own national check digit rules per validator: `IbanValidator.nationalRule(NationalCheck)` and
  `findNationalRule(String)`; they replace or add a rule for one validator only.
- `pololei-epc`: the character sets ISO 8859-2, -4, -5, -7, -10 and -15 (codes 3 to 8), on the JVM and in GWT.
- New module `pololei-creditor`: SEPA Creditor Identifier (EPC262-08) with parsing, structure and check digit
  validation for all SEPA countries, the national length for Germany, `of(...)` to calculate check digits and
  `isSameCreditor(...)` that ignores the business code; JVM and GWT (iban4j issue #27).
- `Iban4jFieldComparisonTest` compares the national fields with iban4j for 82 of the 83 common country codes (BR:
  iban4j rejects the registry example); expected differences are checked with their exact values.
- CI: `mvn verify` (including GWT and module path tests) on Java 21 and 25 for pushes and pull requests, and a
  release dry run that builds sources and JavaDoc without signing. `scripts/release/check-release.sh` checks version,
  changelog section and repository links of a release; the release job runs it, the dry run runs it for release
  versions and skips it for development snapshots. `check-release-test.sh` tests the script.
- POM, README and SECURITY.md link consistently to `NaluKit/pololei`; the SCM connection has the valid
  `scm:git:` form.
- Documentation: registry audit against iban4j ([docs/registry-audit.md](docs/registry-audit.md)) and a migration
  guide for iban4j users ([docs/migration-iban4j.md](docs/migration-iban4j.md)).
- Documentation: the [API reference for 1.0.0-rc01](docs/api/1.0.0-rc01.md) with a reproducible quickstart; every
  release gets its own reference in `docs/api/<version>.md`.

- Documentation of thread safety (README and JavaDoc) and a concurrency test.
- README revised: sections for `Bban` validation, `IbanValidator` options, BIC rules, EPC builder rules,
  serialization and requirements; `SECURITY.md` for pololei (it described another project before).

### Changed behaviour

- `Iban.field(ACCOUNT_NUMBER)` of AL, DJ, EE, FO, HU, MR, PL, SE, TL, TR and XK no longer contains the national
  check digits (or, for TR, the reserved position); they are separate fields. `Iban.accountNumber()` is unchanged.

- `NationalChecks.all()` is ordered by country code as documented (MC came after ME).
- `ValidationResult` has final fields, so a result is safely published to other threads even without
  synchronization. GWT-RPC now uses `ValidationResult_CustomFieldSerializer` from `pololei-gwt`, which transfers
  strings and numbers only and validates a transferred `Iban` or `Bic` again; the serialization policy of an
  application no longer needs entries for the error enums. Java serialization stays compatible.

- `IbanBuilder.bankIdentifier(...)` and `branchIdentifier(...)` without `accountNumber(...)` now use the national
  layout: for France and Portugal a branch identifier is accepted (positions 6-10 and 5-8); before, building failed.
- `IbanBuilder.padAccountNumber(true)` with `accountNumber(...)` rejects a short value where the remaining positions
  contain more than the account number (for example IT, ES, FR): padding used to shift the national check digits or
  the branch code. Use `field(BbanField.ACCOUNT_NUMBER, ...)` there. A value of the full length is accepted as before.
- Padding no longer turns an empty account number into zeros; the builder reports the missing value.
- A builder without any BBAN part reports the first missing field in BBAN order.

### Unchanged on purpose

- `Iban.accountNumber()`, `Iban.bankIdentifier()` and `Iban.branchIdentifier()` keep following the SWIFT IBAN
  registry.
- `Iban.random(...)` does not calculate national check digits; use `Iban.builder().nationalCheckDigits(true).buildRandom(random)`.
- Country data stays SWIFT IBAN registry release 100, prefixes of iban4j outside the registry are rejected.

[Unreleased]: https://github.com/NaluKit/pololei/compare/1.1.0...HEAD
[1.1.0]: https://github.com/NaluKit/pololei/releases/tag/1.1.0
[1.0.0]: https://github.com/NaluKit/pololei/releases/tag/1.0.0
[1.0.0-rc01]: https://github.com/NaluKit/pololei/releases/tag/1.0.0-rc01

