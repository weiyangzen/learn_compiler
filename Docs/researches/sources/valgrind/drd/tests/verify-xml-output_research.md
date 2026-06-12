# Research: sources/valgrind/drd/tests/verify-xml-output

## Purpose
This shell script runs DRD test descriptors with XML output enabled and validates the generated XML against DRD's XML schema. It is a focused conformance check for DRD's machine-readable report format.

## Important APIs/data structures
The script scans `*.vgtest` files in its own directory. For each descriptor it extracts `prereq:`, `prog:`, `args:`, and `vgopts:` fields using `sed`. It invokes `../../vg-in-place --tool=drd --xml=yes` and validates the resulting `$b-${USER}.xml` file with `xmllint --schema ../docs/drd-xml-output.xsd`.

## Control flow
The script changes to its own directory, iterates over `.vgtest` files, skips descriptors whose basename already ends in `_xml`, evaluates the prereq command or defaults to `true`, runs DRD with XML output and a `<runBy>` user comment, then pipes schema-validation output through `tee` into `$b.xmllint`. If a prereq fails, it reports the skip reason.

## Dependencies
It depends on POSIX shell behavior, `sed`, `eval`, `xmllint`, the in-tree `vg-in-place` launcher, `.vgtest` descriptor syntax, test executables named by those descriptors, and `../docs/drd-xml-output.xsd`.

## Integration points
This is a test utility for DRD's test directory. It bridges regular `.vgtest` metadata and XML schema validation, producing both XML files and `.xmllint` logs for each eligible descriptor.

## Risks
The script uses `eval` for prereq commands, so malformed descriptor content can execute arbitrary shell fragments in the test environment. Output filenames include `${USER}`, so missing or unusual user names can affect path expectations. It assumes `xmllint` is installed and that the schema path remains valid relative to the tests directory.

## Test/build signals
The strongest pass signal is `xmllint` producing no schema errors for each generated XML file. Skipped tests are explicit. Failures surface as nonzero tool/schema commands and captured `.xmllint` diagnostics.
