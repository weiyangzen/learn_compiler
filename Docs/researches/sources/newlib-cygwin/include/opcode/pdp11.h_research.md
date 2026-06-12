# Research: sources/newlib-cygwin/include/opcode/pdp11.h

## Purpose
`pdp11.h` defines the PDP-11 opcode metadata contract shared by GDB and GAS. It classifies operand forms and instruction-set extensions for table-driven assembly and disassembly.

## Important APIs/Data Structures
Opcode type constants describe no-operand, register, generic operand, register-plus-operand, reversed syntax, FPU accumulator combinations, two operands, PC-relative displacements, immediates of 8/6/3 bits, illegal instructions, and mixed integer/FPU forms. Extension constants identify basic PDP-11 support plus CSM, CIS, EIS, FIS, FPP, LEIS, MFPT, multiprocessor, MXPS, SPL, and microcode instructions; `PDP11_EXT_NUM` gives the extension count.

`struct pdp11_opcode` contains `name`, `opcode`, `mask`, `type`, and `extension`. Extern tables are `pdp11_opcodes[]`, `pdp11_aliases[]`, with counts `pdp11_num_opcodes` and `pdp11_num_aliases`.

## Control Flow
Disassembly matches instruction bits through `opcode/mask`, then formats operands based on `type` and filters by enabled extension. Assembly selects opcode or alias rows, validates the syntax implied by `type`, and emits fixed and operand bits.

## Dependencies
The header is standalone in the inspected file and relies on external opcode/alias table definitions. Extension values are documented as array indices, so consumers likely allocate extension-state arrays using these constants.

## Integration Points
It integrates PDP-11 assembler parsing, disassembler formatting, alias selection, and CPU/extension availability controls.

## Risks
Extension numbers must remain low and stable because they index arrays. Alias handling requires deterministic ordering in external tables. Several similar operand type names encode subtle syntax differences, especially FPU accumulator ordering.

## Test/Build Signals
Signals include PDP-11 target builds, extension enable/disable tests, alias disassembly tests, immediate-width tests, and FPU operand-order round trips.
