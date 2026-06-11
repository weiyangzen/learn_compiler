# Research: sources/llvm-project/llvm/tools/verify-uselistorder/verify-uselistorder.cpp

Source group: `group-007220-eb3ae5e955df`
Grouped report: `Docs/researches/groups/group-007220-eb3ae5e955df_research.md`

## `sources/llvm-project/llvm/tools/verify-uselistorder/verify-uselistorder.cpp`
- Purpose: stress-tests LLVM IR use-list order serialization by mutating use-lists, round-tripping through bitcode and assembly, and verifying exact preservation.
- Important symbols: `TempFile` manages temporary `.bc`/`.ll` outputs and reload; `ValueMapping` assigns deterministic IDs to every serializable `Value`, including constants recursively; `matches()` compares use-list users/operand numbers between original and round-tripped modules.
- Mutation logic: `shuffleValueUseLists()` assigns random sort keys per `Use` and repeatedly retries until the order actually changes; `reverseValueUseLists()` uses `Value::reverseUseList()`. `changeUseLists()` walks globals, aliases, ifuncs, functions, arguments, blocks, instructions, and referenced constants in deterministic order.
- Verification path: `verifyUseListOrder()` exercises both bitcode and assembly; `verifyAfterRoundTrip()` reparses into a fresh `LLVMContext`, runs `verifyModule()`, then requires `matches(ValueMapping(M), ValueMapping(*OtherM))`.
- Dependencies/integration: relies on `WriteBitcodeToFile(..., ShouldPreserveUseListOrder=true)` and `Module::print(..., ShouldPreserveUseListOrder=true)`, so it is directly validating LLVM serializer behavior rather than a custom format.
- Risks: strict fatal-error behavior means any parser/verifier mismatch aborts the process; comparisons intentionally skip unmapped dangling constant users for performance, so it validates serialized state rather than every transient in-memory user; mutation order must stay aligned with `ValueMapping` coverage or false failures can appear.
- Study notes: the key invariant is “same mapped values, same mapped users, same operand slots after round-trip.” The deterministic visitation order in both `ValueMapping` and `changeUseLists()` is central to understanding why comparisons are stable.
