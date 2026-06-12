# Research: sources/nasm/travis/test/pinsr16.asm

## Purpose
Exercises 16-bit mode encodings for `pinsrw`, including MMX/XMM register and memory operands with immediate lane selectors.

## Important APIs/Data Structures
- Assembly entry surface: NASM source file with 52 line(s) and no host-language functions.
- Mode/layout directives: `bits 16`.
- Preprocessor/macros/conditionals: macros none visible; conditionals none visible; directive tokens `bits`.
- Instruction/data vocabulary starts with `pinsrw`, `pinsrb`, `pinsrd`, `xmm0,eax,0`, `xmm1,bl,0`, `xmm2,[bx],0`, `xmm3,byte`, `xmm1,si,0`, `xmm3,word`, `xmm1,esi,0`, `xmm3,dword`, `xmm4,xmm0,eax,0`.
- Labels/symbols visible near the front of the file: `vpinsrb`, `vpinsrw`, `vpinsrd`.

## Control Flow
- NASM processes the file top to bottom: directives establish mode/sections or macro state, then instruction/data lines emit bytes, relocations, warnings, or errors.
- Coverage themes inferred from the visible source are SIMD/vector encoding, memory addressing, prefix/size selection.

## Dependencies
- Depends on NASM parser, preprocessor, expression evaluator, instruction encoder, and selected output-format backend.
- No paired JSON descriptor is included in this worker file list.

## Integration Points
- Integrated as an input fixture consumed by the NASM Travis test runner described by adjacent JSON descriptors.
- The source validates assembler behavior through generated binary/object/stderr artifacts rather than by executing the generated code.

## Risks
- Risk concentrates in operand-size/address-size inference and warning/error expectations, because small parser or encoder changes can alter bytes or diagnostics.
- Golden-output sensitivity is high: optimization, encoding, relocation, or diagnostic wording changes can fail the paired test.

## Test/Build Signals
- Build signal requires an external descriptor or harness entry not visible in this worker scope.
- Important outputs include instruction bytes, object records or relocations, section offsets, and stderr warnings/errors where applicable.
