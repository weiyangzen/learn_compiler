# Research: sources/llvm-project/llvm/unittests/SandboxIR/RegionTest.cpp

Source group: `group-007255-5667b00b19d4`
Grouped report: `Docs/researches/groups/group-007255-5667b00b19d4_research.md`

## `sources/llvm-project/llvm/unittests/SandboxIR/RegionTest.cpp`

Purpose: unit coverage for `sandboxir::Region`, especially membership bookkeeping, metadata import/export, aux ordering, and callback-driven synchronization with IR edits. The fixture parses inline LLVM IR via `parseAssemblyString`, wraps it in `sandboxir::Context`, and exercises region behavior against real `sandboxir::Function`/`Instruction` objects.

Important symbols/configuration: `RegionTest::parseIR` builds a `Module`; most tests use `sandboxir::RegionInternalsAttorney::add/remove` to mutate otherwise-internal region state. `Region::createRegionsFromMD(*F)` is the key metadata ingestion path, recognizing `!sandboxvec !N` as region tags and `!sandboxaux !N` as ordered auxiliary slots. Debug-only behavior is explicit via `#ifndef NDEBUG`, `EXPECT_DEBUG_DEATH`, and order-independent `operator==`. `clearAux()`, `setAux()`, `contains()`, `insts()`, and `getAux()` are treated as the public observable API.

Dependencies/integration role: depends on LLVM IR parser support, `sandboxir::Context`, `Function`, `Instruction`, and concrete instruction creation (`StoreInst::create`). Integration-wise, this file shows that regions are not just containers: they mirror IR metadata, observe instruction creation/deletion, and round-trip back into printed LLVM IR using `Module::print(..., IsForDebug=true)`.

Risks: behavior is heavily tied to metadata naming and printing details; `DumpedMetadata` compares full IR text, so formatter or metadata emission changes will break it. Aux validation is debug-assert based for several malformed cases, so release/debug behavior differs. Non-contiguous region membership is allowed, which is important but easy for downstream analyses to mishandle if they assume lexical contiguity.

Study notes: the most revealing tests are `CallbackUpdates` and `AuxDeleteInstr`, which show automatic maintenance when instructions are inserted/erased; `MetadataFromIR`, `MetadataRoundTrip`, and `DumpedMetadata`, which define the serialization contract; and `Aux*` tests, which define aux as a gap-free, index-addressed ordered side channel attached to a region rather than a plain set.
