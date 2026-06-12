# Research: sources/uclibc-ng/ldso/ldso/frv/dl-startup.h

## Purpose
Defines FR-V FDPIC startup assembly, `_dl_start` signature override, bootstrap relocation handling, and final application handoff.

## Important APIs/Data Structures
Defines `_start`, `DL_START`, `GET_ARGV`, `PERFORM_BOOTSTRAP_RELOC`, `and START. Uses struct elf32_fdpic_loadmap`, `struct funcdesc_value`, `__ROFIXUP_LIST__`, `__ROFIXUP_END__`, `and __self_reloc`.

## Control Flow
The assembly computes runtime addresses for ROFIXUP entries, calls `__self_reloc`, passes executable/interpreter load maps and dynamic pointer into `_dl_start`, receives the main function descriptor, clears link register state, and jumps to the executable entry. Bootstrap relocation supports `R_FRV_32` and `R_FRV_FUNCDESC_VALUE`.

## Dependencies
Depends on the FR-V FDPIC startup ABI: `gr16`, `gr17`, `and gr18` carry load maps and dynamic section. Requires linker-provided ROFIXUP symbols.

## Integration Points
Included by common `dl-startup.c` and paired with FR-V relocation interpreter function-descriptor handling.

## Risks
Assumes linker appends a GOT pointer through ROFIXUP semantics. Unsupported bootstrap relocations abort the loader.

## Test/Build Signals
Build must assemble FR-V instructions and resolve ROFIXUP symbols. Runtime tests should validate FDPIC startup and correct executable GOT value in the main function descriptor.
