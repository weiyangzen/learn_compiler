# Research: sources/llvm-project/llvm/unittests/Transforms/Utils/CodeExtractorTest.cpp

Source group: `group-007269-148a05bbbe6b`
Grouped report: `Docs/researches/groups/group-007269-148a05bbbe6b_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Utils/CodeExtractorTest.cpp`

- Purpose: validates outlining/extraction of code regions into helper functions, focusing on exits/PHIs, input-output discovery, return-vs-output conventions, EH/invoke cases, assumption cache invalidation, aggregate argument packing, dedicated alloca blocks, address-space handling, and debug-info relocation.
- Important symbols:
  - `CodeExtractor`, `CodeExtractorAnalysisCache`.
  - helpers `getBlockByName`, `getInstByName`.
  - APIs/features exercised: `isEligible`, `extractCodeRegion`, `findAllocas`, `findInputsOutputs`, `excludeArgFromAggregate`, `verifyAssumptionCache`.
- Dependencies/configuration: uses `AssumptionCache`, verifier, IR parser/reader, debug metadata/records, and many constructor options on `CodeExtractor` (`AggregateArgs`, `AllowVarargs`, `AllowAlloca`, `ArgsInZeroAddressSpace`, `VoidReturnWithSingleOutput`, custom `AllocaBlock`).
- Integration role:
  - documents how extracted functions model exits via `.exitStub` blocks and integer return selectors;
  - shows when outputs become stores to synthetic output args versus direct return values;
  - validates argument aggregation can partially exclude chosen inputs/outputs;
  - covers correctness under EH pads and `invoke` result propagation.
- Risks:
  - tests assume exact stub naming and output ordering, so changes to extraction naming/ordering conventions will break them;
  - several cases verify only structural validity, not call-site ABI details beyond argument counts/types;
  - EH extraction is notoriously fragile; the tests mainly guard against malformed IR/crashes.
- Study notes: `ExitStub`, `InputOutputMonitoring`, and `InputOutputReturnMonitoring` show the core output-contract variants; `PartialAggregateArgs` and `OpenMPAggregateArgs` cover ABI-sensitive aggregate behavior; `ArgsDebugInfo` is the main debug-record relocation test.
