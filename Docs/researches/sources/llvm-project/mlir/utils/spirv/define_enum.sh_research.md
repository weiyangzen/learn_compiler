# Research: sources/llvm-project/mlir/utils/spirv/define_enum.sh

## Purpose
This shell wrapper updates or adds SPIR-V enum attributes in `SPIRVBase.td` using the SPIR-V generator.

## Important APIs/Data Structures
It accepts an optional enum class name as `$1`, computes its own directory with `readlink -f`, and invokes `gen_spirv_dialect.py --base-td-path ... --new-enum`.

## Control Flow
With `set -e`, the script exits on command failures. If no enum name is supplied, it passes an empty string to request updating existing enum definitions.

## Dependencies
Requires Bash, `readlink`, Python 3, the sibling `gen_spirv_dialect.py`, network access through the Python generator, and the relative MLIR TableGen path.

## Integration Points
Used by SPIR-V dialect maintainers when adding or refreshing enum attr definitions in `include/mlir/Dialect/SPIRV/IR/SPIRVBase.td`.

## Risks
It rewrites generated sections of a TableGen file based on live upstream spec data. The script assumes GNU-compatible `readlink -f`.

## Test/Build Signals
Run on a clean tree and review the TableGen diff. Follow-up build signals include TableGen generation and SPIR-V dialect tests.
