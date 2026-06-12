# Research: sources/nasm/travis/test/apx-ctestscc.json

## Purpose
This descriptor registers the APX `CTESTscc` binary fixture for automated comparison.

## Important APIs/Data Structures
The JSON array has a primary test object and a reference object. The primary entry uses `id: "apx-ctestscc"`, `format: "bin"`, `source: "apx-ctestscc.asm"`, `option: "-O0 -DSRC"`, and output `apx-ctestscc.bin`. The reference entry points back with `ref: "apx-ctestscc"` and uses `-O0 -DBIN`.

## Control Flow
The harness assembles the ASM file in instruction mode first, then assembles it again in literal-byte mode. The descriptor relies on the ASM fixture's macro to make those two passes comparable.

## Dependencies
It depends on NASM test-runner support for `format`, `target`, `id`, `ref`, and `update`. The APX-specific dependency lives in the source pass, where the assembler must accept `CTESTscc`, EGPRs, and `{dfv=...}` syntax.

## Integration Points
The stable id `apx-ctestscc` makes this fixture addressable from suite manifests and CI logs. The reference pass is connected through `ref`, not a separate filename, so the descriptor and ASM macro must stay in sync.

## Risks
If `update` were enabled or the `BIN` define removed, the intended fixed-byte comparison would weaken. The descriptor also assumes the output name `apx-ctestscc.bin` is unique within the test run.

## Test/Build Signals
Success is a clean binary comparison between the source and reference passes. Failure indicates descriptor wiring trouble or a regression in `apx-ctestscc.asm` assembly/encoding behavior.
