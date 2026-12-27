# Contributing

[Overview](README.md) · [Task guide](docs/usage.md) · [Release procedure](docs/releasing.md)

## Working principles

Show a working example before advanced options. Keep API contracts in POD and
diagnostics on stderr. Preserve existing files unless replacement is requested.

Ham::CW supports Perl 5.20 or later. Keep the default backend dependent only
on core modules available with that Perl. Optional features must declare their
requirements separately. The public symbolic encoder/decoder are implemented
in this distribution; avoid mandatory external audio programs or device APIs.

## Set up a source checkout

Run commands from the repository root. Ordinary tests need the prerequisites
listed by `Makefile.PL`; they can run without PDL:

```sh
cpanm --installdeps .
perl Makefile.PL
make
make test
```

Use your Perl's make program (`gmake` on some Windows installations). `prove -lr t`
is an alternative that reads `lib` directly and needs no installation.

Installation copies only the `lib/*.pm` paths listed in `MANIFEST`, including
private helpers. Keep that inventory current when adding modules; local
backups, editor files and unlisted modules must not enter an installation.

Author checks additionally need PDL, Perl::Critic, the pinned Perl::Tidy release,
Devel::Cover and the POD/metadata tools declared under development prerequisites.
These commands use `cpanm` from App::cpanminus. Install it through your Perl
package manager or with `cpan App::cpanminus` if needed.

```sh
cpanm --notest Perl::Tidy@20260826
cpanm PDL
cpanm --installdeps --with-develop .
perl Makefile.PL
make
make distmeta
prove -lr t xt
```

`make distmeta` creates the distribution metadata and candidate staging tree
used by the author tests. Metadata checks validate JSON and legacy YAML, public
indexing/version consistency and required release files. Release-tool tests
exercise a valid candidate archive and reject a deliberately mismatched indexed
version.
After another distribution command removes its staging directory, run it again
before repeating metadata checks. Source archives contain the formatter and
critic configurations needed for the same checks.

## Changing behavior

For a behavior fix, add a regression that distinguishes the old result from
the intended one. DSP tests should include an independent signal source or
a fixture with provenance, rather than relying only on generator/decoder
round trips. Recordings need redistribution permission. Keep error codes,
resource ceilings, validation atomicity and block-independent generation clear.

Use `perltidy -b path/to/file.pm` with `.perltidyrc`; the pinned formatter is
checked by `xt/tidy.t`. `xt/critic.t` uses `.perlcriticrc` severity 3 (including
levels 4 and 5). Existing source suppressions are narrow exceptions for public
names that match Perl builtins, such as `reset`, `state`, `read` and `write`.
Document any additional exception and its reason; do not disable a policy to
mask a correctness problem.

## Documenting the public API

POD embedded in each public module is the installed API reference. Every
public method/function needs its own `=head2` section, a signature, input and
return types, defaults/units/ranges, relevant errors and lifecycle behavior.
Each module needs a standalone `SYNOPSIS` with imports and initialized variables.
Define technical terms before using them; distinguish accepted ranges from
measured reception performance.

README and `docs/usage.md` are entry points and recipes. Their Perl code blocks
are standalone programs, not fragments relying on earlier examples. Keep
reference details in POD and link to them to avoid competing option tables.
`xt/documentation.t` checks method headings and executes all module synopses
and guide recipes independently in temporary directories with warnings fatal.
`xt/pod.t` validates POD syntax. Preview installed-style output with
`perldoc lib/Ham/CW.pm` or the corresponding module path.

## Building the documentation website

`maint/build-site.pl` builds the [documentation site](https://gipidevdor.github.io/ham-cw/)
from the files in MANIFEST: POD, Markdown, examples, release notes and licenses.
It includes corpus audio and raw results, with local links between pages.

The site builder requires Perl 5.26 or later; the library still supports 5.20.

```sh
cpanm Markdown::Perl@1.14 Pod::Simple@3.48 HTML::Tree@5.07 URI@5.40 PPI@1.291
perl maint/build-site.pl --output _site
perl maint/build-site.pl --check _site
```

Use a new or empty output directory. `_site/` is ignored by Git and excluded
from archives. Serve it with a static HTTP server to preview the site.
`prove -lv xt/site.t` checks rendering, reproducibility, page coverage and local links.

The **Documentation** workflow builds every PR and push to `main`. Only `main`
deploys, through the `github-pages` environment and the pinned Pages Actions.
Set the Pages source to **GitHub Actions**. PR builds have read-only access;
the deploy job alone receives Pages/OIDC write permissions. Manual dispatch
rebuilds and republishes `main`.

PPI highlights Perl examples without executing them. The layout and CSS use
Artistic 2.0; recording credits and licenses are linked from every page.

## Executable examples

Keep `examples/routes.json` synchronized with runnable examples and public
methods. Each catalog entry must execute independently from an empty working
directory and use the supported public API. Numerical examples accept an
optional `perl`, `auto` or `pdl` argument. Use temporary output and check expected
results/errors explicitly. Recordings need the same provenance/license care as
tests. `t/29-examples.t` runs the catalog across available backends, checks its
method/command inventory and smoke-tests the runner. The isolated installation
check also runs the complete catalog against the installed library.

## Coverage and release checks

Statement/branch targets are 95%/90% for all production modules, including PDL.
Install PDL for the full coverage gate. Set `DEVEL_COVER_DB_FORMAT=JSON` for
both collection and merging with JSON::MaybeXS, as in CI.
Use one consistent source tree per database; do not mix old `blib` output with current `lib`. The CI workflow shows
the collection command and `maint/coverage.pl` validates both module inventory
and percentages. Coverage does not replace independent assertions or field data.

Public changes also need tests where appropriate and a concise `Changes` entry.
Keep `MANIFEST` and prerequisites synchronized. `make distcheck` reports missing
or unexpected files. See [release procedure](docs/releasing.md) for archive,
installation and publication checks. Submit changes through a pull request and
review all checks on the candidate commit; local tests alone do not establish
that another platform passes.

## Additional portability checks

The **Portability** workflow runs every Monday at 06:41 UTC and can also be
started from GitHub Actions with **Run workflow**. Pull requests that change
its workflow or runner script exercise it before integration. These jobs are
additional checks, separate from the required Tests workflow.

It covers Linux Perl 5.22, 5.24, 5.26, 5.28, 5.30, 5.32, 5.36, 5.38 and 5.42,
plus FreeBSD 14.3/15.0, Solaris 11.4 and Cygwin with their available native
Perls. Together with the required Linux jobs, this covers stable Perl series
from the supported minimum 5.20 through 5.44. Each job records `perl -V`,
installs declared prerequisites, builds, runs all ordinary tests with fatal
warnings, and exercises the installed command. Logs record the actual guest
interpreter rather than assuming a version from its operating-system name.

The workflow and POSIX shell runner are original Ham::CW material under
Artistic License 2.0. They do not incorporate or call `nicomen/perl-matrix`,
which had no explicit license at the inspected revision
`228a38a93d39571bf07a5c64c0b8a736b9e012d7`. External Actions use pinned commit
references; the cpanm bootstrap has a fixed source revision and checksum.

These checks do not install optional PDL or collect timing/RSS measurements.
The existing Tests workflow retains its dedicated PDL, macOS/Windows, coverage
and distribution checks. Adding a platform here is a test configuration, not
evidence of a passing run; inspect its completed job logs before reporting
compatibility.

## Dependency updates

Dependabot checks GitHub Actions weekly, retaining a seven-day cooldown for
new releases. All routine version updates, including major releases, share
one grouped pull request, with at most one open at a time. Security updates
use a separate group so that a pending routine update does not block them.
See the [Dependabot configuration reference](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference).

Each update pull request needs a temporary branch. Merge it through the
required checks; the repository deletes its remote branch after merging.
Run `git fetch --prune origin` to remove stale local tracking references.
Keep Actions pinned to full commit hashes and review compatibility before
merging major updates.

## Recording measurements

Keep local results in `docs/current-results.json` and CI platform artifacts in
`docs/platform-results.json`, with the source revision,
measurement date, environment, exact commands and hashes of the measured inputs.
Run timing workloads sequentially without concurrent tests or coverage collection.
Report the timer (CPU or wall), repetitions, message, sample rate, block size,
tone-search mode and excluded work. Keep generation, reception and WAV conversion
separate. `auto` selects availability, so never describe it as a speed selector.

For peak resident memory, run `perl maint/benchmark.pl --rss --json` on macOS
or Linux with `/usr/bin/time`. Each operation/backend runs in a fresh Perl
process; Perl-only workers do not load PDL. RSS includes interpreter startup,
loaded modules, necessary input preparation and all iterations. It is a process
peak in bytes (also reported in MiB), not a per-call average or allocation delta.
Operation CPU/wall timers exclude startup and input preparation. Keep these
isolated runs separate from the historical shared-process timing protocol.
Use `--backend perl|pdl` and `--operation NAME` to select a case. Retain local
resource baselines in `docs/resource-results.json` and before/after optimization
comparisons in `docs/optimization-results.json`; link the records from the
verification and performance guides. Do not claim RSS support on an
unmeasured platform; Windows retains the ordinary timing-only benchmarks.

Update `docs/benchmarks.md`, `docs/verification.md` and corpus claims together.
Retain earlier raw results as explicitly historical data; never relabel an old
measurement as current. Date each verification result separately. A test pass
is not a timing, coverage, platform, installation or security result. Report
unmeasured areas explicitly instead of carrying forward an earlier PASS.
