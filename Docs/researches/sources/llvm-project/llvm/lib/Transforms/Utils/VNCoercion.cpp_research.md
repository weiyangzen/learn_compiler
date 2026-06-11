# Research: sources/llvm-project/llvm/lib/Transforms/Utils/VNCoercion.cpp

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/VNCoercion.cpp`
Purpose: value-numbering utility code for forwarding stored/clobbering values into loads of possibly different types.

Important symbols/configuration:
- `isFirstClassAggregateOrScalableType` blocks unsupported coercions for structs/arrays/scalable types in many paths.
- `canCoerceMustAliasedValueToLoad` is the central legality filter:
  - checks size relationships via `DataLayout`,
  - supports scalable-to-fixed vector extract in a narrow case,
  - rejects aggregate/target-extension types,
  - handles non-integral pointers carefully, with a null-value memset exception.
- `coerceAvailableValueToLoadType` materializes the coerced value using bitcasts, ptr-int casts, shifts/truncs, and `llvm.vector.extract`.
- `analyzeLoadFromClobberingWrite` computes byte offsets when the load is fully covered by a store/load/mem intrinsic to the same base object.
- `analyzeLoadFromClobberingStore`, `...Load`, `...MemInst` wrap the generic analysis for specific producer kinds.
- `getValueForLoad`, `getConstantValueForLoad`, `getMemInstValueForLoad`, `getConstantMemInstValueForLoad` synthesize forwarded runtime or constant values.

Dependencies:
- `DataLayout`, `IRBuilder`, `ConstantFold*` helpers.
- Value-tracking helpers such as `GetPointerBaseWithConstantOffset`, `getUnderlyingObject`.
- Memory intrinsic classes.

Integration role:
- Shared support logic for GVN/memdep-style optimizations that replace loads with known available values.

Risks:
- Heavy dependence on exact type-size and endianness rules.
- Scalable vector support is partial and carefully special-cased.
- Non-integral pointer rules are restrictive; mishandling would be semantically wrong, so many cases intentionally bail out.

Study notes:
- Separate the problem into two phases: “is forwarding legal?” (`canCoerce...`) and “how do we build the forwarded value?” (`coerceAvailableValueToLoadType` / `getValueForLoad`).
- The memintrinsic constant-global path is a notable constant-folding fast path.
