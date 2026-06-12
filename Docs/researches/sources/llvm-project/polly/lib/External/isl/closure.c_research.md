# Research: sources/llvm-project/polly/lib/External/isl/closure.c

## Purpose
`closure.c` is an isl command-line utility that reads a map, computes its transitive closure, and prints both the raw and coalesced result.

## Important APIs/data structures
It uses `isl_options`, `isl_ctx`, `isl_map`, `isl_printer`, and `isl_bool exact` returned by `isl_map_transitive_closure`.

## Control flow
The tool parses isl options, reads a map from stdin, computes transitive closure, prints `# NOT exact` if needed, prints the closure, computes divs and coalesces the map, prints a `# coalesced` marker and the simplified map, then frees all resources.

## Dependencies
It depends on isl map parsing, transitive closure, div computation, coalescing, and printing APIs.

## Integration points
This is an external isl diagnostic/test utility and can be used to validate closure behavior of the bundled isl library.

## Risks
The tool assumes input is a valid map. Non-exact closures are still printed and may be misread by callers that ignore the marker.

## Test/build signals
Tests should feed maps with exact and non-exact closures and check both printed sections. Build signals include availability of transitive-closure support in isl.
