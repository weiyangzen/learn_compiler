# Research: sources/nasm/travis/test/apx-cond.json

## Purpose
This JSON descriptor registers the `apx-cond.asm` fixture as the test for APX legacy conditional instruction encodings.

## Important APIs/Data Structures
The file contains two test objects. The primary entry has `id: "apx-cond"`, `format: "bin"`, `source: "apx-cond.asm"`, `option: "-O0 -DSRC"`, and a target output `apx-cond.bin`. The reference entry uses `ref: "apx-cond"`, switches to `-O0 -DBIN`, and disables baseline updates with `update: false`.

## Control Flow
The test runner assembles `apx-cond.asm` once as source instructions and once as literal byte data. The ASM macro controls which representation is emitted. The descriptor itself is declarative, but the object order expresses source build first and reference comparison second.

## Dependencies
It depends on the harness understanding binary tests and id/reference pairing. It indirectly depends on APX support in the assembler for `cmovcc` APX forms, `cmpccxadd`, EGPRs, REX2, and EVEX NDD encodings.

## Integration Points
This descriptor ties the conditional-instruction fixture into suite automation under the stable id `apx-cond`. The `target` output name is the artifact compared against the reference pass.

## Risks
The most important descriptor risk is losing the `SRC` or `BIN` define, because that would bypass the dual-mode fixture design. A wrong `source` or `ref` value would also make the test appear present while validating a different artifact.

## Test/Build Signals
Pass means both passes assemble and the binary output matches the byte-reference expansion. Failures implicate either descriptor wiring or the conditional APX encoding matrix in `apx-cond.asm`.
