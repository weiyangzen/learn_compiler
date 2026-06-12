# Research: sources/ninja/misc/packaging/ninja.spec

## Purpose

`ninja.spec` is an RPM spec template for packaging Ninja. It defines package metadata, build requirements, build/install steps, installed files, cleanup, and a placeholder changelog section populated by `rpmbuild.sh`.

## Important APIs/Data Structures

- RPM macros `%{ver}`, `%{rel}`, `%{name}`, `%{version}`, `%{buildroot}`, `%{_bindir}`, and `%{_docdir}` parameterize the package.
- `%prep`, `%build`, `%install`, `%files`, `%clean`, and `%changelog` are the main RPM sections.
- `BuildRequires: asciidoc` records the documentation build dependency.

## Control Flow

During RPM build, `%setup` unpacks the source archive, `%build` bootstraps Ninja with `./configure.py --bootstrap` and builds the manual via `./ninja manual`, `%install` creates target directories and copies the `ninja` executable into the build root, and `%files` declares the binary plus documentation files to include.

## Dependencies

The spec depends on RPM tooling, Python for `configure.py`, a compiler toolchain sufficient to bootstrap Ninja, `asciidoc` for the manual, and source files including `COPYING`, `README.md`, and `doc/manual.html`.

## Integration Points

`rpmbuild.sh` substitutes `%{ver}` and `%{rel}` placeholders before invoking `rpmbuild`, then appends a changelog generated from Git history. The spec is therefore a template rather than a fully standalone versioned package definition.

## Risks

The hard-coded `Version` and release placeholders must be replaced correctly by the wrapper script. The `Group` tag is legacy in newer RPM ecosystems. Only the `ninja` binary and selected docs are packaged, so completions or auxiliary scripts are not included. Manual generation depends on documentation tooling being present.

## Test/Build Signals

Run `sources/ninja/misc/packaging/rpmbuild.sh` from a Git checkout with RPM tools installed. Success creates source and binary RPMs, and `rpm -qp --filesbypkg` should show the `ninja` executable and declared documentation.
