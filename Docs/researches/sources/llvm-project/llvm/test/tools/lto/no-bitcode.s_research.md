# Research: sources/llvm-project/llvm/test/tools/lto/no-bitcode.s

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/lto/no-bitcode.s`
Purpose: negative robustness test ensuring `libLTO.dylib`/`ld64` do not assert when given an archive containing a non-bitcode AArch64 object. Important configuration is the RUN-only flow: assemble an empty object, archive it, then link it into an x86_64 macOS dylib via `-lto_library %llvmshlibdir/libLTO.dylib`. Dependencies are Darwin `ld64`, `libLTO.dylib`, `llvm-ar`, and AArch64 target support. Integration role is crash-resistance coverage for invalid inputs; risk is that there is no FileCheck, so only hard failures are observable.
