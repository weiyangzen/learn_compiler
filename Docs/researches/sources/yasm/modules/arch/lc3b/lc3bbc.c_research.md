# Research: sources/yasm/modules/arch/lc3b/lc3bbc.c

## Purpose
Implements LC-3b bytecode callbacks for instruction lifetime, length calculation, span validation, output, and integer insertion.

## Important APIs/Data Structures
Important APIs are `yasm_lc3b__bc_transform_insn`, bytecode callbacks `lc3b_bc_insn_destroy/print/calc_len/expand/tobytes`, and `yasm_lc3b__intnum_tobytes`.

## Control Flow
Instructions are transformed onto a fixed callback table. Length calculation always adds 2 bytes and registers a span only for 9-bit PC-relative immediates. Expansion always errors because LC-3b has no wider branch form here. Output writes the base opcode little-endian, sets immediate size/sign based on type, adjusts PC-relative immediates by -1 word, calls `output_value`, and advances the buffer by 2 bytes.

## Dependencies
Depends on `util.h`, `libyasm.h`, `lc3barch.h`, bytecode/value/intnum/output callback APIs.

## Integration Points
Integrates parsed LC-3b instructions with Yasm’s generic bytecode optimizer and output pipeline.

## Risks
Risks include mutating `insn->imm.abs` during output, off-by-one PC-relative adjustment, fixed little-endian output assumptions, and branch range errors that cannot be relaxed.

## Test/Build Signals
Build signal is module compilation. Test signals are LC-3b branch range behavior and expected hex output for basic instructions.
