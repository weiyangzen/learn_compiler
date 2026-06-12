# Research: sources/llvm-project/polly/test/CodeGen/region_exiting-domtree.ll

## Purpose
`region_exiting-domtree.ll` is a Polly CodeGen LLVM IR regression test for dominator-tree preservation around generated regions. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly<no-default-opts>' -verify-dom-info -disable-output < %s`. Source comments describe: Verify that the DominatorTree is preserved correctly for the inserted %polly.stmt.exit.exit block, which serves as new exit block for the generated subregion. In particulat, it must be dominated by %polly.stmt.subregion.enter, The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `func`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%n`, `%A`.
- Important IR constructs: `PHI nodes`, `stores`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`, `multiplication`.
- Memory/scalar references observed in loads, stores, or GEPs: `%A`.
- Polly-facing pass/options surface: passes `polly<no-default-opts>` with options/tools `%loadNPMPolly`, `opt`.
- File-specific note: Region entry and exit structure is central: the generated SCoP may have non-trivial internal blocks or multiple exits that must still reconnect correctly.

## Control Flow
The block graph begins at `entry` and visits `loop`, `body`, `subregion.skip`, `subregion.enter`, `subregion.true`, `subregion.false`, `exit`, `loop.inc`. Loop/region-shaped labels include `loop`, `body`, `exit`, `loop.inc`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%i.cmp` to `%body` or `%return`; condition `%skipcond` to `%subregion.enter` or `%subregion.skip`; condition `%cond` to `%subregion.true` or `%subregion.false`. PHI-carried values such as `%i` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- No explicit FileCheck patterns are embedded; the test is mainly a crash/no-crash or pass-existence signal.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly<no-default-opts>' -verify-dom-info -disable-output < %s`, and require the expected exit status plus FileCheck match.
- The file contains 1 RUN line(s), 0 CHECK line(s), 1 function definition(s), and 10 labeled block(s).
- Because explicit CHECK patterns are absent, the most important signal is that the Polly pass pipeline completes without crashing or assertion failure.
