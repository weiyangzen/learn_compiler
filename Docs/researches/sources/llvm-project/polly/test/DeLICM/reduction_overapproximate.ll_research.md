# Research: sources/llvm-project/polly/test/DeLICM/reduction_overapproximate.ll

## Purpose
`reduction_overapproximate.ll` is a Polly DeLICM LLVM IR regression test for reduction and reduction-like scalar/memory dependences. It is intentionally small and lit-driven: the RUN command path is `opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<flatten;delicm>' -polly-delicm-compute-known=true -polly-delicm-overapproximate-writes=true -polly-delicm-partial-writes=false -polly-print-delicm -disable-output < %s | FileCheck %s --check-prefix=APPROX; opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<flatten;delicm>' -polly-delicm-compute-known=true -polly-delicm-overapproximate-writes=false -polly-delicm-partial-writes=false -polly-print-delicm -disable-output < %s | FileCheck %s --check-prefix=EXACT; opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<flatten;delicm>' -polly-delicm-compute-known=true -polly-delicm-partial-writes=true -polly-print-delicm -disable-output < %s | FileCheck %s --check-prefix=PARTIAL`. Source comments describe: void func(double *A { for (int j = -1; j < 3; j += 1) { /* outer */ double phi = 0.0; The report treats the file as a test fixture rather than production code.

## Important APIs and Data Structures
- LLVM IR definitions: `func`.
- External declarations/intrinsics: none found.
- Global objects: none found.
- Function parameters and symbolic inputs: `%A`.
- Important IR constructs: `PHI nodes`, `stores`, `GEP address calculations`, `conditional/unconditional branches`, `integer comparisons`, `floating-point adds`, `integer adds`.
- Memory/scalar references observed in loads, stores, or GEPs: `%A_idx`, `%A`.
- Polly-facing pass/options surface: passes `polly-custom<flatten;delicm>` with options/tools `-polly-stmt-granularity=bb`, `-polly-delicm-compute-known=true`, `-polly-delicm-overapproximate-writes=true`, `-polly-delicm-partial-writes=false`, `-polly-print-delicm`, `%loadNPMPolly`, `-polly-delicm-overapproximate-writes=false`, `-polly-delicm-partial-writes=true`, `opt`, `FileCheck`.
- File-specific note: The test checks DeLICM's treatment of reduction-carried scalars, including whether a scalar can be mapped back to an array element without creating a self-conflict. Overapproximate write handling is part of the pass contract tested here.

## Control Flow
The block graph begins at `entry` and visits `outer.preheader`, `outer.for`, `outer.inc`, `outer.exit`, `return`. Loop/region-shaped labels include `outer.preheader`, `outer.for`, `outer.inc`, `outer.exit`, which mark the SCoP body, latches, and exits Polly must preserve or regenerate. Key branches route condition `%j.cmp` to `%reduction.checkloop` or `%outer.exit`; condition `%j2.cmp` to `%reduction.preheader` or `%reduction.exit`; condition `%i.cmp` to `%reduction.for` or `%reduction.exit`. PHI-carried values such as `%j`, `%i`, `%phi`, `%val` connect preheader, body, and exit state.

## Dependencies
- The test depends on LLVM's `opt` tool, the `%loadNPMPolly` lit substitution when present, Polly's new-pass-manager pipeline, and `FileCheck` for textual assertions.
- Within the IR it depends on data layout declarations, typed integer/floating operations, pointer arithmetic, and any declared intrinsics such as none found.
- The semantic dependency is Polly DeLICM's access analysis: statement domains, scalar writes, PHI writes, compatible overwrites, and mapping legality.

## Integration Points
- The file integrates with `polly/test/DeLICM` as a lit regression case and is executed by the LLVM test suite rather than by a standalone build target.
- No explicit FileCheck patterns are embedded; the test is mainly a crash/no-crash or pass-existence signal.
- `-polly-print-delicm` makes the pass expose before/after access maps that FileCheck uses as the integration contract.
- The pass pipeline output is the integration boundary: generated LLVM IR or pass diagnostics must remain stable enough for the CHECK patterns.

## Risks
PHI nodes make the case sensitive to SSA repair, incoming-block identity, and dominance after region cloning or edge splitting. Pointer expressions and SCEV-derived addresses must be expanded at insertion points that dominate all generated uses. Non-trivial control flow can expose invalid region exits, missing runtime guards, or stale dominator-tree information. DeLICM legality is easy to overfit: mapping a scalar to memory may remove a scalar dependence but introduce read/write, write/write, lifetime, or occupancy conflicts.

## Test and Build Signals
- Primary build/test signal: run the lit-expanded command(s), especially `opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<flatten;delicm>' -polly-delicm-compute-known=true -polly-delicm-overapproximate-writes=true -polly-delicm-partial-writes=false -polly-print-delicm -disable-output < %s | FileCheck %s --check-prefix=APPROX; opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<flatten;delicm>' -polly-delicm-compute-known=true -polly-delicm-overapproximate-writes=false -polly-delicm-partial-writes=false -polly-print-delicm -disable-output < %s | FileCheck %s --check-prefix=EXACT; opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<flatten;delicm>' -polly-delicm-compute-known=true -polly-delicm-partial-writes=true -polly-print-delicm -disable-output < %s | FileCheck %s --check-prefix=PARTIAL`, and require the expected exit status plus FileCheck match.
- The file contains 3 RUN line(s), 0 CHECK line(s), 1 function definition(s), and 6 labeled block(s).
- Because explicit CHECK patterns are absent, the most important signal is that the Polly pass pipeline completes without crashing or assertion failure.
