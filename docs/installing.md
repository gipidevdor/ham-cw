# Installation

[Documentation](README.md) · [Overview](../README.md) · [Task guide](usage.md)

## Requirements

Requires Perl 5.20 or later, ExtUtils::MakeMaker 7.22 or later and core
ExtUtils::Manifest. Configuration reads MANIFEST; installation copies only
its listed module paths, excluding local backups and scratch files.
CPAN clients install the required MakeMaker automatically. For a manual build,
upgrade an older copy with `cpanm ExtUtils::MakeMaker` first. The default
backend requires Storable 3.41 and Encode 3.12. Tests require Cwd 3.65
and Digest::SHA 5.96. If your Perl bundles older versions, run
`cpanm --installdeps .` before using the checkout. Building XS modules
from CPAN requires a compiler compatible with your Perl.

## Build and install

From an extracted distribution or repository root:

```sh
cpanm --installdeps .
perl Makefile.PL
make
make test
make install
```

Use the make program supplied with your Perl installation (`gmake` on some
Windows installations). The final command needs write permission to Perl's
library directory. For a user-owned destination, configure with
`perl Makefile.PL INSTALL_BASE=/your/install/directory` and include its
`lib/perl5` directory in `PERL5LIB` when running applications.

To use a checkout without installing, run `perl -Ilib script.pl` from the
repository root. The CPAN distribution is `Ham-CW`; the Perl package is `Ham::CW`.

## Verify the installation

```sh
ham-cw --version
ham-cw encode "SOS"
perldoc Ham::CW
```

The conversion prints `... --- ...`. If the command is not found, check that
Perl's installation `bin` directory is on `PATH`. For a checkout, use
`perl -Ilib bin/ham-cw --version` from the repository root.
