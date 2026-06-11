# Research: sources/llvm-project/llvm/lib/Target/X86/X86FlagsCopyLowering.cpp

Source group: `group-006616-897a2145dc10`
Grouped report: `Docs/researches/groups/group-006616-897a2145dc10_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86FlagsCopyLowering.cpp`
Purpose: lowers machine-level `COPY` of `EFLAGS`, which cannot be rematerialized directly, by either eliminating the copy through APX NF variants or preserving individual conditions in GPRs via `setcc` and reconstructing flag uses with `test`/condition rewriting.

Important symbols/configuration:
- `X86FlagsCopyLoweringImpl` is the main engine; wrappers provide optional `MachineDominatorTree`.
- Statistics track rewrite style: `NumCopiesEliminated`, `NumSetCCsInserted`, `NumTestsInserted`, `NumAddsInserted`, `NumNFsConvertedTo`.
- `getClobberType` classifies instructions as `NoClobber`, `EvitableClobber`, or `InevitableClobber`; APX relocation compatibility is guarded by external `X86EnableAPXForRelocation`.
- Rewriters are split by consumer kind: `rewriteSetCC`, `rewriteArithmetic`, `rewriteMI`.
- `splitBlock` handles multiple conditional jumps in one block so each rewritten branch gets a clean CFG context.

Dependencies/integration:
- Relies heavily on machine SSA, def-use chains, CFG traversal (`idf_begin`, `ReversePostOrderTraversal`), and dominance.
- Uses target-specific condition helpers like `X86::getCondFromMI`, `X86::getCondFromSETCC`, `X86::GetOppositeBranchCondition`, and NF-variant mapping.
- Mutates live-ins for `EFLAGS` and can convert clobbering ops to NF instruction variants.

Risks:
- PHI-defined flag copies are explicitly unsupported and cause a fatal error.
- The dominance/live-in reasoning is intricate; unsupported non-dominating use patterns also hard-fail.
- The new-PM `run` returns `PreservedAnalyses::all()` when `Changed` is true and machine-pass preserved analyses when unchanged; that looks reversed relative to the normal contract and is worth scrutiny.
- CFG surgery around branch chains and PHIs is correctness-sensitive.

Study notes:
- The two-phase strategy matters: first try cheap NF elimination, then fall back to explicit condition preservation.
- Arithmetic users (`ADC`, `SBB`, rotates through carry, `SETB_C*`) are handled specially by recreating the needed carry state with `ADD8ri`.
- This file is a good example of late machine-level semantic recovery when an architectural register cannot be copied faithfully.
