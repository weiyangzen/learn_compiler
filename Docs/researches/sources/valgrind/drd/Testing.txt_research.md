# Research: sources/valgrind/drd/Testing.txt

## Purpose

`Testing.txt` is a manual checklist for validating Valgrind's DRD tool beyond ordinary compilation. It documents symbol wrapping checks, regression-test maintenance checks, standard regression runs, stress/performance tests, and real-application smoke tests.

## Important APIs/data structures

The file is prose with numbered test steps. Important commands include `nm` checks for DRD symbol prefixes, shell loops checking `drd/tests/Makefile.am` coverage, `perl tests/vg_regtest drd`, `DRD_VERIFY_CONFLICT_SET=1`, direct `vg-in-place --tool=drd` invocations, `drd/scripts/run-matinv`, and `drd/tests/verify-xml-output`.

## Control flow

The recommended sequence starts by compiling DRD, then checking that global symbols in DRD objects are wrapped by the `DRD_()` macro and that preload library globals are redirected functions. It then verifies regression-test file bookkeeping, runs normal and conflict-set regression suites, runs ThreadSanitizer-derived tests, measures slowdown, and exercises large GUI/application workloads such as KDE, GNOME Terminal, GraphicsMagick, Firefox, and Darwin applications. The final step validates XML output against the XSD.

## Dependencies

The document depends on a built Valgrind tree, Unix tools (`nm`, `grep`, `awk`, shell), DRD tests, optional KDE/GNOME/Darwin applications, GraphicsMagick source, GCC/libgomp setup for OpenMP testing, and DRD scripts outside this subset.

## Integration points

It complements `drd/Makefile.am` by validating that the built binaries and preload objects obey naming/intercept conventions. It also references `drd/tests/Makefile.am`, DRD scripts, XML schema files, and the general Valgrind regression harness.

## Risks

Several commands are environment-specific, historically dated, or require external software versions. Some expected results, such as GraphicsMagick counts and timings on an E8400 CPU, are not portable. Replacing system `libgomp` as described is invasive and should be treated as a controlled test-machine operation.

## Test/build signals

Strong signals are empty output from the DRD global-symbol wrapping check, expected limited output from preload symbol checks, no missing regression files from the Makefile loops, passing `vg_regtest drd` with and without `DRD_VERIFY_CONFLICT_SET`, acceptable matinv slowdown, manageable false positives in real applications, and XML output validating against the DRD schema.
