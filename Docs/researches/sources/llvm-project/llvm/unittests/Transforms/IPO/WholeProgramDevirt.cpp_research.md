# Research: sources/llvm-project/llvm/unittests/Transforms/IPO/WholeProgramDevirt.cpp

Source group: `group-007268-f58f5881dc01`
Grouped report: `Docs/researches/groups/group-007268-f58f5881dc01_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/IPO/WholeProgramDevirt.cpp`
Purpose: tests low-level helpers in whole-program devirtualization for choosing vtable bit offsets and encoding return values.

Important symbols: `VTableBits`, `TypeMemberInfo`, `VirtualCallTarget`, `findLowestOffset`, `setBeforeReturnValues`, and `setAfterReturnValues`. The tests mutate target offsets and return values, then verify byte/bit placement and the `Before`/`After` storage buffers.

Dependencies/integration: depends on `WholeProgramDevirt.h`, `ArrayRef`, and gtest. Integration role is narrow but ABI-relevant: these helpers determine how devirtualization metadata is packed into object/vtable bit regions.

Risks: expectations are byte-exact and sensitive to endianness assumptions; the tests explicitly use `IsBigEndian=false` only. Any packing-policy change would be externally significant for generated layouts.

Study notes: `findLowestOffset` demonstrates the distinction between searching before vs after the address point. `setReturnValues` gives concrete examples of bit-level encoding for 1-, 8-, and 16-bit payloads.
