# Research: sources/newlib-cygwin/include/xtensa-isa.h

## Purpose
Declares the public configurable Xtensa ISA library API for instruction buffers, ISA handles, formats, opcodes, operands, register files, processor states, sysregs, interfaces, and functional units.

## Important APIs/Data Structures
Types include opaque `xtensa_isa`, IDs for opcodes/formats/regfiles/states/sysregs/interfaces/funcUnits, `xtensa_insnbuf`, `xtensa_isa_status`, and `xtensa_funcUnit_use`. APIs create/free ISA handles, allocate/free instruction buffers, query counts, decode/encode formats and opcodes, inspect operands, apply PC-relative relocations, query state/interface/regfile/sysreg properties, and report errors.

## Control Flow
Clients initialize or obtain an ISA handle, allocate instruction buffers, decode a binary instruction format and slots, decode opcodes, inspect or set operands, encode instructions, and query architectural metadata as needed by assemblers/disassemblers/compilers.

## Dependencies
Provides its own `uint32` typedef unless already defined and uses C++ linkage guards. Implementations depend on internal tables declared in `xtensa-isa-internal.h`.

## Integration Points
Primary API for Xtensa binutils target support. Assemblers use lookup/encode/operand functions; disassemblers use decode/name/operand functions; schedulers or analyzers use functional unit and control-flow classification APIs.

## Risks
Many functions return `XTENSA_UNDEFINED` for errors, while others return nonzero error status or null pointers; callers must follow each contract. Public `uint32` macro typedef is broad and can conflict. Instruction buffer sizing must match ISA maximum instruction size.

## Test/Build Signals
Tests should cover ISA initialization, all format/opcode lookups, encode/decode round trips, operand visibility and relocation, register/state/sysreg/interface queries, and error reporting for invalid IDs.
