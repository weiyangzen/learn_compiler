# Research: sources/llvm-project/llvm/unittests/IR/MetadataTest.cpp

Source group: `group-007249-c1e6d934a866`
Grouped report: `Docs/researches/groups/group-007249-c1e6d934a866_research.md`

## `sources/llvm-project/llvm/unittests/IR/MetadataTest.cpp`

- Purpose: very broad regression suite for LLVM IR metadata and debug-info nodes. It exercises uniqued/distinct/temporary metadata lifetimes, operand mutation, printing, RAUW/deletion tracking, debug location merging, discriminator encoding, and many `DI*` node constructors/cloners.
- Important symbols/configuration: `MetadataTest` fixture builds reusable `LLVMContext`, `Module`, and helpers like `getSubprogram()`, `getFile()`, `getDerivedType()`, `getTuple()`. `EXPECT_PRINTER_EQ` centralizes exact text-print assertions. The file also imports `../lib/IR/LLVMContextImpl.h` and directly inspects `Context.pImpl->NextAtomGroup`, plus an external `cl::opt<bool> PickMergedSourceLocations`.
- Dependencies: heavy use of `llvm/IR/Metadata.h`, `DebugInfoMetadata.h`, `DIBuilder.h`, `ModuleSlotTracker.h`, `Verifier.h`, and gtest. Tests couple to internal metadata ownership/tracking machinery such as `ReplaceableMetadataImpl`, `TrackingMDRef`, `ValueAsMetadata`, `MetadataAsValue`, and death-test assertions behind `GTEST_HAS_DEATH_TEST && !NDEBUG && !GTEST_HAS_SEH`.
- Integration role: this file is effectively the behavioral spec for IR metadata semantics. Major clusters are `MDString`/`MDNode` uniquing and printing, `DILocation::getMergedLocation` including atom-group/rank rules, `DIExpression` validation/folding/conversion utilities, constructor equality for many `DI*` node types, function metadata attachments, and tuple resizing/tracking behavior.
- Risks: tests are intentionally brittle in useful ways. They depend on exact printed spellings, pointer-identity uniquing, internal waterline state, and careful cleanup of temporaries to avoid teardown issues. Several cases document prior crash/assertion bugs, so failures here likely indicate deep metadata invariant regressions rather than superficial API changes.
- Study notes: the most valuable subsections are `DILocationTest` for source-location merge policy, `DIExpressionTest` for DWARF-expression rewriting rules, and `MDNodeTest` for temporary/distinct/uniqued transition semantics. `MergedProfMetadata` also captures a special-case distinction: identical `MD_prof` is preserved for supported non-call instructions but summed for `CallInst`.
