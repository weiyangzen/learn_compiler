# Research: sources/llvm-project/polly/test/CodeGen/scev.ll

## Purpose
`scev.ll` is a Polly CodeGen LLVM IR regression test for ScalarEvolution expressions and their expansion/reuse by Polly. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect < %s`. The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `f`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: none found.
- Important IR constructs: `conditional/unconditional branches`, `multiplication`.
- Memory/scalar references observed in loads, stores, or GEPs: none found.
- Polly-facing pass/options surface: passes `polly-custom<detect>` with options/tools `-polly-print-detect`, `%loadNPMPolly`, `opt`.
- File-specific note: ScalarEvolution expansion is central: expressions must be materialized in blocks that dominate their uses and remain valid after Polly rewrites the SCoP.

## Control Flow
The block graph begins at `entry` and visits `bb.nph.i`, `bb3.i2`, `bb5.i`, `exit`. Loop/region-shaped labels include `exit`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `false` to `%bb5.i` or `%bb.nph.i`; condition `undef` to `%bb3.i2` or `%bb5.i`.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- No explicit FileCheck patterns are embedded; the test is mainly a crash/no-crash or pass-existence signal.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect < %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 0 CHECK line(s), 1 function definition(s), and 5 labeled block(s).
- Because explicit CHECK patterns are absent, the most important signal is that the Polly pass pipeline completes without crashing or assertion failure.
