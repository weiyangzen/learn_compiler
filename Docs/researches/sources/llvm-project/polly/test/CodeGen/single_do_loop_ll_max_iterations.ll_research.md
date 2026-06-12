# Research: sources/llvm-project/polly/test/CodeGen/single_do_loop_ll_max_iterations.ll

## Purpose
`single_do_loop_ll_max_iterations.ll` is a Polly CodeGen LLVM IR regression test for do-while-style loop bound code generation. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s | FileCheck %s; opt %loadNPMPolly '-passes=polly<no-default-opts>' < %s`. Source comments describe: long long A[N]; int main () { long long i; The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `main`.
- External declarations/intrinsics: none found.
- Global objects: `A`.
- Function parameters and symbolic inputs: none found.
- Important IR constructs: `PHI nodes`, `loads`, `stores`, `conditional/unconditional branches`, `integer comparisons`, `integer adds`, `memory fences`.
- Memory/scalar references observed in loads, stores, or GEPs: `@A`.
- Polly-facing pass/options surface: passes `polly-custom<ast>`, `polly<no-default-opts>` with options/tools `-polly-print-ast`, `%loadNPMPolly`, `opt`, `FileCheck`.
- File-specific note: The loop-bound variant in the filename is the core fixture: Polly must generate equivalent control flow for zero, one, parameterized, signed-int, and 64-bit limit cases.

## Control Flow
The block graph begins at `entry` and visits `do.body`, `do.cond`, `do.end`, `if.then`, `if.else`, `return`. Loop/region-shaped labels include `do.body`, `do.cond`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%exitcond` to `%do.body` or `%do.end`; condition `%cmp4` to `%if.then` or `%if.else`. PHI-carried values such as `%0`, `%retval.0` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly CodeGen's SCoP detection, SCEV expansion, runtime-check generation, dominance repair, and regenerated CFG/SSA form.

## Integration Points
- The file integrates with `polly/test/CodeGen` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- FileCheck uses `CHECK` prefixes and samples expected output such as `for (int c0 = 0; c0 <= 9223372036854775806; c0 += 1)`, `Stmt_do_body(c0);`.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
CHECK lines are intentionally exact around selected diagnostics or generated IR; harmless-looking output or naming changes can break the test. PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. Code generation regressions can surface as invalid IR, changed loop trip counts, misplaced runtime checks, or crashes in SCEV/ScopExpander paths.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s | FileCheck %s; opt %loadNPMPolly '-passes=polly<no-default-opts>' < %s`, and require the expected exit status plus FileCheck match.
- The file contains 2 RUN line(s), 2 CHECK line(s), 1 function definition(s), and 7 labeled block(s).
- A passing run preserves the checked text fragments while still producing verifier-clean LLVM IR unless the test is intentionally checking an error diagnostic.
