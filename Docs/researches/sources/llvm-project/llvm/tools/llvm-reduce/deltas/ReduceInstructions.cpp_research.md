# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructions.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceInstructions.cpp`
Deletes non-terminator IR instructions inside function bodies, replacing uses with poison/default values first. `shouldAlwaysKeep` preserves EH pads, token-typed instructions, and Swift error values to avoid obvious verifier failures. Dependencies are `Utils::getDefaultValue`, `PoisonValue`, and instruction iteration. Main risk is semantic invalidation despite verifier validity; the pass is intentionally aggressive.
