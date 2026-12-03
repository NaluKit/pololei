# Security Policy

## Supported versions

Security fixes are provided only for the latest released version. A fix is published as a new
release; older versions receive no patches. To get security fixes, update to the latest version.

| Version         | Supported | Notes                                                            |
|-----------------|-----------|------------------------------------------------------------------|
| `1.1.x`         | Yes       | Current release line (`1.1.0`), published to Maven Central.      |
| `HEAD-SNAPSHOT` | No        | Development builds of the `dev` branch. Not for production use.  |

Each new release replaces the previous one as the only supported version.

pololei validates IBANs and BICs that usually come from users or other systems. Security relevant are in
particular:

- validation that accepts an invalid IBAN or BIC, or rejects a valid one;
- deserialization: Java serialization and GWT-RPC must never create an invalid `Iban`, `Bic` or
  `ValidationResult` from a manipulated stream or request;
- error messages and exceptions, which must not contain the complete input (account data);
- EPC QR code payloads: values must not be able to add or shift lines of the payload.

pololei has no runtime dependencies; `pololei-gwt` uses the `gwt-user` version of the application.
The build is checked with OWASP Dependency-Check in every CI build. The scan uses a database image
that is pinned by digest, and the build fails if its vulnerability data is older than 14 days. The
workflow `update-owasp-image.yaml` proposes the digest of the current image every Sunday as a pull
request to `dev` with auto-merge. GitHub merges it once the build, including the scan with the new
data, is green; a red build leaves the pull request open and opens an issue.

## How releases are built

Every push and pull request is built by GitHub Actions on Java 21 and 25 with all tests, including
the GWT tests and the public identifier corpus (`test-pololei-corpus`), and checked with OWASP Dependency-Check, which fails the build for vulnerabilities
with a CVSS score of 7 or higher. A weekly run repeats the checks on unchanged code. Releases are
built by the same workflow from the `main` branch only:

- **Signatures:** every artifact on Maven Central is signed with GPG and carries MD5, SHA-1,
  SHA-256 and SHA-512 checksums.
- **SBOM:** every module and the parent POM are published with their software bill of materials in
  CycloneDX format, `<artifact>-<version>-cyclonedx.json`, listing all runtime dependencies with
  version, license and hashes. `provided` dependencies are not listed, because the application
  supplies them: the SBOM of `pololei-gwt` contains `pololei`, not `gwt-user`.
- **Provenance:** the JARs of a release carry a build provenance attestation of GitHub, which
  binds them to the commit and the workflow run that built them.
- **Evidence:** the GitHub release of a version lists the JARs, the SBOMs, their SHA-256
  checksums (`SHA256SUMS`), the OWASP Dependency-Check report of the release build with its own
  checksum (`SCAN-SHA256SUMS`), and the changes from `CHANGELOG.md`. `SHA256SUMS` covers only the
  reproducible build artifacts; the report depends on the vulnerability data of the day it was
  made, so it is checked separately.
- **Test evidence:** `pololei-<version>-test-evidence.tar.gz` holds the Surefire and Failsafe
  reports of the Java 21 and 25 jobs and the identifier corpus of the release run, the tool
  versions of each job, the workflow and the POMs that configure the checks, and `evidence.json`.
  The latter names the commit and the workflow run and lists, per test job, the number of tests,
  failures and skipped cases (with reason) and the SHA-256 of every archived file. The summary is
  attached as `pololei-<version>-test-evidence.json`, the archive carries a build provenance
  attestation, and `SHA256SUMS-test-evidence` holds the checksums of both files. The evidence is
  kept as long as the release exists; release assets are not touched by the cleanup of workflow
  runs. Test reports contain timestamps, so they are not part of `SHA256SUMS`.

## Verifying a release

The build is reproducible: building the released commit again yields byte-identical JARs.

1. Check the provenance of a downloaded JAR with the GitHub CLI:

   ```bash
   gh attestation verify pololei-<version>.jar --repo NaluKit/pololei
   ```

2. Rebuild the release with Temurin 21 and compare the checksums of the JARs and SBOMs with
   those of the release; `diff` prints nothing if they are byte-identical:

   ```bash
   git checkout <version>
   timestamp=$(TZ=UTC0 git log -1 --format=%cd --date=format-local:%Y-%m-%dT%H:%M:%SZ)
   mvn package -DskipTests -Dgpg.skip -P release -Drevision=<version> \
       -Dproject.build.outputTimestamp="$timestamp"
   scripts/release/collect-release-files.sh <version> rebuilt
   gh release download <version> --repo NaluKit/pololei --dir published
   diff rebuilt/SHA256SUMS published/SHA256SUMS
   ```

3. Check that the OWASP report of the release is the original one of the release build. A new
   scan is not compared: it depends on the vulnerability data of its day.

   ```bash
   (cd published && shasum -a 256 -c SCAN-SHA256SUMS)
   ```

`scripts/release/test-collect-release-files.sh` runs these comparisons with test files. Releases up to
`1.0.0-rc01` were built before these measures and carry neither SBOM nor attestation.

## Reporting a vulnerability

Please do **not** open a public issue for a vulnerability.

1. Preferred: report it privately via GitHub at
   [Security → Report a vulnerability](https://github.com/NaluKit/pololei/security/advisories/new).
2. Alternatively, send an e-mail to `contact@nalu-solutions.de` with `[security] pololei` in the
   subject.

Please include:

- the affected pololei version or commit and the module (for example `pololei-gwt`),
- a description of the impact and, if possible, a minimal proof of concept,
- no real account data: use example IBANs such as the ones published in the SWIFT IBAN registry.

## After your report

- We confirm receipt within five working days and tell you whether we can reproduce the issue.
- We assess the severity and agree on a disclosure date with you. Until then the report stays
  private.
- The fix is published as a new release of the latest version, together with a GitHub security
  advisory that names the affected and fixed versions. We credit you unless you prefer otherwise.

Thank you for helping to keep pololei and its users safe.
