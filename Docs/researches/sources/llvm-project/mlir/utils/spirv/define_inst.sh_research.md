# Research: sources/llvm-project/mlir/utils/spirv/define_inst.sh

## Purpose
This shell wrapper adds or refreshes SPIR-V operation definitions and then updates opcode mappings.

## Important APIs/Data Structures
It expects `<filename> <baseclass> (<opname>)*`. A `case` statement validates the base class against supported SPIR-V op categories before invoking `gen_spirv_dialect.py --op-td-path ... --inst-category ... --new-inst`.

## Control Flow
The script validates arguments, shifts filename and baseclass, computes its directory, generates/updates operation definitions, then calls `define_opcodes.sh` with the same operation names.

## Dependencies
Requires Bash, Python 3, `readlink`, the sibling generator scripts, relative SPIR-V TableGen files, and network access via the generator.

## Integration Points
Used to add entries to specific `SPIRV*Ops.td` files and keep `SPIRVBase.td` opcode definitions in sync.

## Risks
The allowed-baseclass help text omits some accepted classes listed in the `case`. Generated operation templates still require manual review of traits, arguments, and results.

## Test/Build Signals
After running, review TableGen diffs, run TableGen generation, and execute SPIR-V dialect tests for the touched op category.
