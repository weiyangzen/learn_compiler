# Research: sources/llvm-project/mlir/utils/spirv/define_opcodes.sh

## Purpose
This script updates the SPIR-V opname-to-opcode TableGen mapping in `SPIRVBase.td`.

## Important APIs/Data Structures
It forwards all command-line op names to `gen_spirv_dialect.py --new-opcode` with `--base-td-path` set to the relative SPIR-V base TableGen file.

## Control Flow
With `set -e`, it computes the script directory and delegates all substantive work to the Python generator. No names means existing opcodes are refreshed.

## Dependencies
Requires Bash, `readlink`, Python 3, the sibling generator, and the relative `SPIRVBase.td` file.

## Integration Points
Called directly by maintainers or indirectly by `define_inst.sh` after adding operations.

## Risks
Live spec-based regeneration can reorder or update generated sections. The comment says `define_opcode.sh` in places while the file is `define_opcodes.sh`.

## Test/Build Signals
Review `SPIRVBase.td` diffs, then run TableGen/build checks and SPIR-V tests.
