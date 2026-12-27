# Security checks in CI

[Overview](../README.md) · [Task guide](usage.md) · [Examples](../examples/README.md) · [Contributing](../CONTRIBUTING.md)

Recorded runs and advisory results are listed below by source revision and
date. See [verification](verification.md) for the corresponding test results.

`.github/workflows/security.yml` runs on pull requests, pushes to main,
manual dispatch and every Monday at 06:23 UTC. The weekly scan refreshes the
advisory database even when no code changes. The final **Security checks**
job requires every security job to succeed. Skipped jobs, installation errors
and missing reports also fail it. To block merges on this result, make the
check required in GitHub's branch protection settings.

| Check | Scope and failure behavior |
| --- | --- |
| CPAN::Audit / CPANSA::DB | Installs runtime, recommended, test and author dependencies on Perl 5.44; audits all installed CPAN distributions, the interpreter, and declared dependency constraints. Any advisory or scanner error fails the job. |
| Gitleaks 8.30.1 | Scans the complete checked-out Git history, including earlier commits, without printing secret values. Findings fail the job. |
| actionlint 1.7.12 | Checks workflow structure, expressions and embedded shell scripts. |
| zizmor 1.31.1 | Checks workflow permissions, expression injection, credential persistence and action pinning in offline mode. |
| Perl::Critic security policies | Rejects string eval, two-argument open, bareword file handles and backtick shell execution in library, maintainer scripts, examples and Makefile.PL. |

The [security interpreter build](../maint/build-security-perl.sh) verifies the
Perl 5.44.0 archive and both upstream CVE-2026-15534 patches
([countdown](https://github.com/Perl/perl5/commit/568e6fd238867bb9e99fa3f47cba3169009239e0)
and [cache size](https://github.com/Perl/perl5/commit/54cf3d44cbbedd17d774e9a37921963e8fd5d0cb))
with SHA-256, applies them without fuzz and runs the core and extension
regex tests before installation. Dependency installation, metadata generation
and both audits use that build. The artifact includes source hashes, test
output and `perl -V`. The interpreter retains its version and the scanner
continues to report the open Perl advisory.

The installed audit adds versions found on disk to a temporary copy of the
database inventory so that CPAN::Audit checks releases absent from its list.
Tests cover affected and fixed releases, open ranges, missing interpreter
versions and preservation of the original database.

Before the declared-constraints scan, CPAN::Meta and Module::CPANfile convert
the generated `MYMETA.json` prerequisites into a temporary `cpanfile`, the
input format supported by `cpan-audit deps`. This preserves phase and relation
constraints, including optional PDL. Missing/invalid metadata stops the job.
`maint/audit-dependencies.pl` retains the unmodified scanner result under
`stock_report` in each JSON artifact and gates the corrected report. Scanner
errors from either report fail the job. Advisory matching still uses CPAN::Audit
and the current CPANSA::DB; there is no advisory exclusion mechanism.

The adapter corrects two independently reproduced discovery problems in
CPAN::Audit 20261013.002. Installed package declarations with a version, such as
`package Pod::Man v6.1.1;`, are parsed statically with PPI without executing
the module or its version expressions. The scoped substitution preserves the scanner's installed-file
traversal and CoreList fallback. Declared phases and requires/recommends relations
are audited separately, so optional or author minima cannot hide vulnerable
versions still allowed for runtime consumers. Requirements mapping to the same
distribution within one scope are intersected. Perl's explicit minimum is
kept separate from zero-version core-module requirements; a nonzero core-module
or non-main-module version that cannot be mapped safely fails with an error.
The declared scan queries only distributions actually declared, rather than
adding unrelated modules from the runner's CoreList. Database mapping gaps
are recorded under each scope's `unmapped_modules`, never described as a safety result.
Unsupported relation types fail instead of being silently discarded.

The generated manifest is retained with the CVE JSON artifacts for 14 days.
Redacted Gitleaks JSON is retained for 7 days. Artifacts are attempted even after scanner failure. Scanner and
advisory database versions appear in job logs. No `continue-on-error`,
`--exit-zero`, vulnerability exclusion file or secret allowlist is configured.
The existing malformed-WAV, resource-limit, I/O-failure and lifecycle tests
remain in the ordinary test matrix.

## Coverage database

The author job sets `DEVEL_COVER_DB_FORMAT=JSON` for both writing and
reading its fresh coverage database. This keeps coverage records out of
the Sereal decoder even when Devel::Cover detects the optional codecs.
Both codecs remain in the installed audit. This setting does not patch
their bundled miniz code or change the coverage thresholds.

## Public suffix updater, 2026-12-27

The [pull request audit](https://github.com/gipidevdor/ham-cw/actions/runs/52156935156)
reported six installed and thirty declared matches. Two installed matches
concern the list updater in IO::Socket::SSL 2.099. The security job applies the
[upstream patch](https://github.com/noxxi/p5-io-socket-ssl/commit/6e756466cd7005bcdb2e0e18eb140f33a2355c78)
for CVE-2026-129891 and CVE-2026-129892 to the active CI installation.
It verifies the patch and module hashes, checks HTTPS and rejection of an
early data terminator offline on a staging copy, then verifies the module
loaded by a fresh Perl process. The artifact includes the check output.
A new release or unexpected source requires review. Version 2.099 still
matches the database. Installed and declared findings remain blocking.

## Pipeline and update policy

All actions are pinned to complete commit SHAs. Checkouts do not persist Git
credentials. Jobs have read-only repository access; the aggregate gate has no
permissions. Security checks use the normal pull-request event, without
privileged `pull_request_target`, repository secrets, or write tokens. Timeouts
bound every job. Gitleaks and actionlint are built from pinned Go module
versions using Go's checksum verification; zizmor is installed at a pinned
version in a temporary virtual environment (Python 3.11+ is required).
CPAN::Audit and CPANSA::DB deliberately update to the latest available release
on each run rather than freeze the vulnerability feed.

Dependabot checks pinned GitHub Actions weekly. Routine version updates have
a seven-day cooldown; GitHub documents that cooldown does not apply to
security updates. Review the pinned CLI scanner versions periodically; they
are not automatically updated by the GitHub Actions ecosystem integration.
CPAN auditing is separate from Dependabot because CPAN is not covered by
that ecosystem configuration.

## Limits and responses

A CVE match needs an applicability review: version, vendor patches and input
conditions. Perl advisories may require an interpreter upgrade. This audit
runs on Perl 5.44; it does not scan the older interpreters in the test matrix.

Coverage depends on the database's advisories and module-to-distribution
mappings. PDL had no entry in the database used on 2026-10-24, so this audit
could not assess it. Tool and network failures must remain failures.

CodeQL does not support Perl source. Perl::Critic provides targeted source
checks, not full taint/dataflow analysis. zizmor runs without GitHub API access;
API-dependent checks such as commit provenance cannot be established offline.
Secrets found in history require credential rotation and exposure review,
even after removal from the current source.

Any future exception needs an exact advisory/fingerprint, evidence explaining
why it does not apply, an owner and an expiry/review date. Do not add broad
exclusions to make the pipeline green.

## Remote results, 2026-11-07

The [current implementation](https://github.com/gipidevdor/ham-cw/commit/2168dbc6256066d9975bf511f296fea7a269e010)
has the same file tree as the tested `89a5759` revision. Its
[Security run 42372079553](https://github.com/gipidevdor/ham-cw/actions/runs/42372079553)
finished with a failed dependency-audit gate. Complete-history secret scanning,
unsafe-Perl-construct checks and workflow syntax/security checks passed.
No scanner errors were reported.

CPAN::Audit **20261105.001** with CPANSA::DB **20261101.010** reported:

| Scope | Matches | Distributions |
| --- | ---: | --- |
| Installed interpreter/dependencies | 2 | File::Temp 0.2312 and Perl 5.44.0 |
| Declared compatibility ranges | 39 | Perl 29, Encode 3, Storable 3, PathTools 2, File::Temp 1 and URI 1 |

The installed IDs are `CPANSA-File-Temp-2011-4116` and
`CPANSA-perl-2026-15534`. These are scanner matches requiring an applicability
review, not confirmed Ham::CW vulnerabilities. The declared audit includes
historical versions allowed by lower bounds and is distinct from auditing the
installed environment.

Compared with [the previous main revision's scan](https://github.com/gipidevdor/ham-cw/actions/runs/41480294651),
which used the same advisory database, all declared distribution/advisory IDs
are unchanged and no installed IDs were added. That earlier environment also
contained two Sereal/miniz matches absent from this runner; this inventory
difference is not a claimed Ham::CW fix. No advisory exclusion or security-gate
relaxation was introduced.

The [current raw record](current-results.json) retains reports, scopes,
advisory IDs, scanner/database versions, artifact hashes and the baseline
comparison. The [verification guide](verification.md) separately records all
12 required functional/author test jobs passing; that does not make the
security workflow green.

## Remote results, 2026-10-25

[Security run 40187441825](https://github.com/gipidevdor/ham-cw/actions/runs/40187441825)
completed on source `85eb8f3fce614d30cb53eaeb0da6b978dbc3dacc`.
The aggregate gate failed. Complete-history secret scanning, Perl unsafe
construct checks and workflow syntax/security checks passed. Installed and
declared dependency audits both failed, with no scanner errors.

CPAN::Audit 20261013.002 with CPANSA::DB 20261018.001 reported two installed
matches (File::Temp and Perl) and 38 unique declared distribution/advisory
matches: 29 Perl, three Encode, three Storable, two PathTools and one File::Temp.
Applicability to Ham::CW remains unresolved. No advisory exclusion was added.

The [verification record](verification.md) distinguishes this remote source
from the documentation working tree. The [raw summary](verification-20261025-results.json)
retains tool/database metadata, scopes, advisory IDs, job outcomes and SHA-256
hashes of the original audit artifacts. Full reports remain CI artifacts
subject to the configured 14-day retention. Historical local observations
below are not a fresh audit of the developer's environment.

## Historical local verification, 2026-10-24

actionlint 1.7.12 and zizmor 1.31.1 accept both workflows and Dependabot config.
Gitleaks 8.30.1 found no leaks in 21 commits or the local directory scan; output
was redacted. All four targeted Perl::Critic policies passed. Negative controls
confirmed that a synthetic credential is rejected with a redacted report, and
invalid/unsafe workflow fixtures make actionlint and zizmor exit nonzero.
Distribution metadata validation also passed.

CPAN::Audit 20260622.001 with CPANSA::DB 20260923.001 reported three advisory
matches in the local developer environment: CPANSA-perl-2026-15534,
CPANSA-File-Temp-2011-4116 and CPANSA-podlators-2026-82560. The installed
environment audit exits nonzero. The initial declared scan did not discover
Makefile.PL prerequisites; the corrected scan now consumes generated cpanfile
metadata. Its round-trip check preserves all phases/relations and PDL 2.081.
Unlike installed-version matches, a constraint scan can report historical
vulnerable versions permitted by broad lower bounds; its matches need
separate review. No exclusions were added. These are
local database matches awaiting applicability review, not validated Ham::CW
vulnerabilities or results from the GitHub runner. The initial remote workflow also reported three installed-version matches and
67 declared-range matches. Later investigation reproduced the discovery
problems described above. These historical counts are retained as baseline
evidence, not current adapter results.

## Corrective prerequisites

The build/configure minimum is ExtUtils::MakeMaker 7.22, excluding the earlier
current-directory module-search issue. Author prerequisites now require
Archive::Tar >=3.10 (covering known archive extraction/allocation issues),
Perl::Tidy >=20260826, Pod::Man >=v6.1.1 and PPI >=1.291.
Archive utilities enforce their minimum at startup; the package parser
uses static tokens instead of evaluating version assignments. Security CI explicitly installs
the fixed podlators release before auditing. These are author/build updates;
the default runtime uses only core modules and supports Perl 5.20. Exact
large-boundary MIDI arithmetic loads core Math::BigInt only when needed.
File::Temp's advisory has no fixed version in this database, and updating tools
does not patch the interpreter. Remaining matches must continue to fail the gate.

`xt/security-audit.t` supplies vulnerable and fixed package versions, a downgrade,
merged phase requirements, core aliases and unsupported metadata. It requires
vulnerable versions to remain red and fixed versions to clear their advisory.

## Historical corrective local results, 2026-10-24

With CPAN::Audit 20261013.002 and CPANSA::DB 20261018.001, the corrected
installed audit reports two matches (File::Temp and Perl), compared with three
in its retained stock report. Fixed podlators v6.1.1 is inventoried correctly.
The corrected declared audit reports 38 unique distribution/advisory matches;
its stock counterpart reports 57 after the prerequisite updates (the original
baseline was 67). It retains 29 Perl, three Encode, three Storable, two PathTools
and one File::Temp match. Both corrected audits still exit nonzero, with no
scanner errors. This progress does not constitute a clean security gate.

The declared report retains phase/relation/version scopes and deduplicates
only repeated occurrences of the same distribution/advisory. It does not
let author/recommended upgrades erase weaker runtime requirements. Remaining
legacy-version matches and the two installed matches still need remediation
or a source-backed applicability decision; no exception is configured.

## Run the checks locally

Use a disposable Perl environment to install the full dependency set and the
current CPAN::Audit/CPANSA::DB before interpreting results. The commands retain
nonzero exit status when advisories or errors occur:

```sh
cpan-audit --version
perl maint/audit-dependencies.pl installed
task_audit_dir=$(mktemp -d)
perl -MCPAN::Meta -MModule::CPANfile -e 'my $meta = CPAN::Meta->load_file("MYMETA.json"); print Module::CPANfile->from_prereqs($meta->prereqs)->to_string' > "$task_audit_dir/cpanfile"
perl maint/audit-dependencies.pl declared MYMETA.json "$task_audit_dir"
gitleaks git --redact=100
actionlint
zizmor --offline --no-progress .github
for policy in ProhibitStringyEval ProhibitTwoArgOpen ProhibitBarewordFileHandles ProhibitBacktickOperators; do
    perlcritic --single-policy "$policy" lib maint examples Makefile.PL || exit 1
done
```

## Tool references

- [CPAN::Audit commands and exit codes](https://metacpan.org/pod/cpan-audit)
- [Gitleaks](https://github.com/gitleaks/gitleaks)
- [zizmor usage and offline limitations](https://docs.zizmor.sh/usage/)
- [actionlint](https://github.com/rhysd/actionlint)
- [Dependabot cooldown](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference#cooldown)
- [CodeQL supported languages](https://codeql.github.com/docs/codeql-overview/supported-languages-and-frameworks/)
