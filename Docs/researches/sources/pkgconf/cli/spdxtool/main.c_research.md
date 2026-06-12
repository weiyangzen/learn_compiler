# Research: sources/pkgconf/cli/spdxtool/main.c

## Purpose
`spdxtool/main.c` implements the newer SPDX 3 JSON-LD SBOM command line tool. It resolves pkg-config modules, builds SPDX 3 core/software objects, and emits a JSON-LD `@graph`.

## Important APIs and Data Structures
The file uses process-wide `pkg_client`, `want_flags`, `maximum_package_count`, `maximum_traverse_depth`, `error_msgout`, and `sbom_out`. CLI flags include `--agent-name`, `--creation-time`, `--creation-id`, `--output`, `--spdx-base-id`, `--use-uri`, and `--define-variable`. The traversal callback `generate_spdx_package()` mutates each `pkgconf_pkg_t` by adding tuple variables such as `spdxId`, `creationInfo`, `agent`, `hasDeclaredLicense`, and `hasConcludedLicense`.

## Control Flow
`main()` parses options, initializes the default personality and client, enables private dependency search, builds search paths, handles help/version/about, parses positional packages into a queue, solves them into a virtual `world`, configures SPDX utility globals, then calls `generate_spdx()`.

`generate_spdx()` creates agent, creation info, and document objects; traverses the solved package graph with `generate_spdx_package()`; serializes the full SBOM using `spdxtool_serialize_sbom()`; writes the resulting buffer to `sbom_out`; and frees all SPDX object state.

## Dependencies
The file depends on libpkgconf queue solving, package traversal, tuple insertion, buffer/output, and personality APIs. It also depends on local `getopt_long`, `util`, `core`, `software`, `serialize`, and `simplelicensing` modules.

## Integration Points
This entry point connects package resolution to SPDX object generation. The tuple values inserted into packages are later read by `software.c`, so the traversal pass must run before serialization. Utility settings stored as global tuples control URI roots, separator style, SPDX version, and SBOM license.

## Risks
Unlike `bomtool`, there is no explicit empty-query check before solving; behavior depends on `pkgconf_queue_solve()` handling an empty queue. The version-constraint parser has the same trailing-operator risk as `bomtool`. `generate_spdx_package()` mutates package variable lists, which can affect later consumers of the same package objects within the client lifetime. `sbom_out` opened with `--output` is not closed in this file's cleanup path.

## Test and Build Signals
Run `spdxtool --help`, `--version`, `--about`, package queries with and without `--output`, `--use-uri`, custom `--spdx-base-id`, fixed `--creation-time`, and packages with licenses/dependencies. Validate output by parsing JSON and checking expected `@context`, agent, creation info, SBOM, package, relationship, license, and document nodes.
