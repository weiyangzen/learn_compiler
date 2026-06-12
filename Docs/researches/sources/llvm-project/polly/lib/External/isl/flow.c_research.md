# Research: sources/llvm-project/polly/lib/External/isl/flow.c

## Purpose
`flow.c` is an isl command-line tool that reads an `isl_union_access_info` object and prints the corresponding data-flow/dependence information.

## Important APIs/data structures
It uses `isl_union_access_info`, `isl_union_flow`, `isl_printer`, `isl_options`, `isl_ctx`, and YAML printer style.

## Control flow
The tool parses isl options, creates a context, reads access information from stdin, computes flow with `isl_union_access_info_compute_flow`, prints the resulting union flow in block-style YAML, frees the flow, and destroys the context.

## Dependencies
It depends on isl flow, schedule, union-map, printer, and option APIs.

## Integration points
It is an external isl test/diagnostic utility for dependence computation. Polly's own dependence analysis also relies on isl flow concepts.

## Risks
The tool assumes valid input and does not separately free `access` after computing flow, relying on ownership transfer semantics. YAML output ordering matters for comparison tools such as `flow_cmp.c`.

## Test/build signals
Tests should feed representative access-info YAML and compare union-flow output. Build signals include flow API availability in bundled isl.
