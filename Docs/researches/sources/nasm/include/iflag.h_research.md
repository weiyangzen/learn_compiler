# Research: sources/nasm/include/iflag.h

## Purpose
`iflag.h` provides inline operations over generated instruction-feature bitsets. These flags represent CPU/vendor features, operand-size matching metadata, and template preference information.

## Important APIs/Data Structures
- `iflag_t` and flag constants are generated in `iflaggen.h`.
- Bit operations: `iflag_test`, `iflag_set`, `iflag_clear`, `iflag_clear_all`, `iflag_set_all`.
- Comparison and mask helpers: `iflag_cmp`, `iflag_xor`, `iflag_cmp_cpu`, `iflag_cmp_cpu_level`, `iflag_cpu_level_ok`, `iflag_set_all_features`.
- Template metadata macros read `insns_flags[itemp->iflag_idx]`, such as `itemp_smask`, `itemp_armask`, `itemp_smmask`, `itemp_arx`, and `itemp_smx`.
- `iflag_pfmask()` extracts preferred vendor bits used by the disassembler.

## Control Flow
All helpers are inline bitset operations. Comparisons scan fields from most significant to least significant so ordering can be used as a preference metric.

## Dependencies
It includes `compiler.h`, `ilog2.h`, and generated `iflaggen.h`. It also references generated `insns_flags`.

## Integration Points
`disasm.c` uses `iflag_pfmask`, `iflag_xor`, and `iflag_cmp` to choose among ambiguous templates based on preferred vendor flags. Assembler matching uses the same flag family to check instruction availability and operand/template modifiers.

## Risks
Generated field counts and bit positions must stay consistent with the inline helpers. CPU level ordering assumes `IF_ANY` is the highest CPU level. Template metadata macros assume `iflag_idx` indexes a valid generated entry.

## Test/Build Signals
Generated-table builds validate symbols and field counts. Behavioral tests should check vendor preference selection, CPU-level comparisons, and size-match metadata for representative instruction templates.
