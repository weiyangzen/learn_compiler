# Research: sources/pkgconf/cli/bomtool/main.c

## Purpose
`bomtool/main.c` implements the legacy text SPDX SBOM command line tool for pkgconf. It resolves a set of requested pkg-config modules into a virtual `world` package and emits an SPDX 2.2 tag/value document describing packages, declared licenses, copyright text, download locations, and dependency relationships.

## Important APIs and Data Structures
The file owns process-wide state: `pkg_client`, `want_flags`, `maximum_package_count`, `maximum_traverse_depth`, `error_msgout`, and `sbom_out`. The root dependency solution is represented by a stack `pkgconf_pkg_t world` with `PKGCONF_PKG_PROPF_STATIC | PKGCONF_PKG_PROPF_VIRTUAL`. Important helpers include `sbom_spdx_identity()`, `sbom_name()`, `write_sbom_header()`, `write_sbom_package()`, `write_sbom_relationships()`, and `generate_sbom_from_world()`.

The output macros `OUTPUT_OR_RET` and `OUTPUT_OR_RET_FALSE` wrap `pkgconf_output_file_fmt()` and report I/O failures through `pkgconf_error()`. `pkg_getopt_long_only()` parses `--version`, `--about`, `--help`, `--output`, and `--define-variable`.

## Control Flow
`main()` initializes default output streams, parses options, initializes a default cross personality and pkgconf client, enables private dependency search, and builds the package search path. Positional arguments are parsed into `pkgq`, including three-token version constraints like `foo >= 1.0`. It rejects empty invocations, solves the queue into `world`, and calls `generate_sbom_from_world()`.

SBOM generation writes the document header, traverses the solved graph once for package entries, traverses it again for dependency relationships, and finally writes `DOCUMENT DESCRIBES` relationships for direct query matches. Virtual packages are skipped in package and relationship writers.

## Dependencies
This file depends on libpkgconf client, queue, package traversal, license rendering, buffer, output, tuple, and personality APIs. It also depends on the local `getopt_long` implementation for option parsing and on generated configuration values such as `PACKAGE_VERSION`, `PACKAGE_NAME`, and `PACKAGE_BUGREPORT`.

## Integration Points
The tool integrates with pkgconf resolution through `pkgconf_queue_solve()`, graph walking through `pkgconf_pkg_traverse()`, and SPDX license output through `pkgconf_license_render()`. `--define-variable` feeds global tuple definitions into the client before solving. `--output` redirects SBOM data, while errors continue through `error_msgout`.

## Risks
Several identity helpers use static buffers, so callers must consume returned values before the next identity call overwrites the buffer. The version-constraint parser assumes an operator is followed by another argument; malformed trailing operators can read `argv[pkg_optind + 2]`. `maximum_package_count` uses a `>` check, allowing one more package than the configured maximum. SPDX IDs are built directly from package IDs and versions, so unusual characters may produce invalid tag/value identifiers.

## Test and Build Signals
Build success depends on libpkgconf symbols and the bundled getopt implementation. Useful behavior checks are `bomtool --help`, `bomtool --version`, `bomtool --output out.spdx zlib`, an empty invocation error, and package queries with dependencies and license fields. I/O error handling can be exercised with an unwritable `--output` target.
