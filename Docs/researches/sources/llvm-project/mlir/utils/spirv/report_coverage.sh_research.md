# Research: sources/llvm-project/mlir/utils/spirv/report_coverage.sh

## Purpose
This wrapper reports SPIR-V instruction coverage for the MLIR SPIR-V dialect.

## Important APIs/Data Structures
It invokes `gen_spirv_dialect.py --base-td-path ... --gen-inst-coverage`, which prints YAML summarizing supported and unsupported instructions by capability.

## Control Flow
With `set -e`, the script computes its directory and delegates to the Python generator. Output goes to stdout.

## Dependencies
Requires Bash, `readlink`, Python 3, the sibling generator, network access for the SPIR-V JSON grammar, PyYAML, and the local `SPIRVBase.td`.

## Integration Points
Useful for maintainers assessing SPIR-V dialect coverage against the upstream grammar.

## Risks
Coverage depends on parsing generated opcode markers in `SPIRVBase.td`. Remote spec updates can change reported coverage even when local code is unchanged.

## Test/Build Signals
A successful run should emit valid YAML. Integration checks can compare coverage output against expected structural keys rather than exact percentages.
