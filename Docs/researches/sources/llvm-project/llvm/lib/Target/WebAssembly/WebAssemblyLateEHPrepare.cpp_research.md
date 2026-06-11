# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyLateEHPrepare.cpp

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyLateEHPrepare.cpp`
Implements a late machine pass that normalizes wasm exception-handling CFG and instructions. Core transformations are: delete unreachable EH pads, record `catchret` blocks, hoist catches into their matching EH pads, synthesize `catch_all`, replace `catchret`/`cleanupret`, optionally convert legacy rethrow flow into `CATCH_REF`/`THROW_REF`, trim dead `unreachable`s after throws, and restore `__stack_pointer` in EH pads. It depends on wasm-specific opcodes, subtarget flags, frame lowering, and helper functions like `WebAssembly::findCatch`; the EH-pad matching logic is a predecessor BFS rather than dominator-based. Risks/study notes: several steps assume structurally valid EH scopes, behavior diverges between legacy and new EH modes (`WasmUseLegacyEH`), and stack-pointer restoration explicitly relies on the backend invariant that `SP32` still holds the latest global SP value at EH entry.
