# Research: sources/llvm-project/llvm/lib/Transforms/IPO/GlobalSplit.cpp

Source group: `group-006647-40338ab1c37f`
Grouped report: `Docs/researches/groups/group-006647-40338ab1c37f_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/GlobalSplit.cpp`
- Purpose: splits certain local constant struct globals into per-member globals when all uses are `inrange` constant GEPs. The motivating comment is vtable splitting for whole-program devirtualization / CFI workflows.
- Important symbols/configuration:
  - `splitGlobal(GlobalVariable &GV)` is the real transform.
  - `GEPInfo` records per-use mapping: original `GEPOperator`, chosen struct member, and offset relative to that member.
  - `splitGlobals(Module &M)` only activates if the module actually uses `llvm.type.test`, `llvm.type.checked.load`, or `llvm.type.checked.load_relative`.
- Dependencies and analyses:
  - Relies on `DataLayout` and `StructLayout` for exact byte offsets.
  - Uses `GEPOperator::getInRange()` plus `accumulateConstantOffset()` to prove every use refers cleanly to one struct member.
  - Preserves some metadata by rebuilding `!type` attachments and copying `MD_vcall_visibility`.
- Integration role:
  - This is a narrowly targeted IPO canonicalization pass that makes large aggregate globals more granular when type metadata consumers benefit from per-slice globals.
  - The transform rewrites each original GEP use to a `ConstantExpr::getPtrAdd` on the corresponding split global, then erases the original global.
- Risks / correctness constraints visible in code:
  - Only local-linkage globals are eligible, so no external address identity can leak.
  - Only `ConstantStruct` initializers are supported; any non-GEP user, missing `inrange`, non-constant offset, mismatched slice range, or invalid member mapping aborts the split.
  - Remaining uses after rewrite are treated as invalid references and replaced with poison before deletion, which is aggressive but intentional.
  - The metadata rewrite contains ABI-specific assumptions about vtable layout, called out explicitly in comments.
- Study notes:
  - This file is much more specialized than `GlobalOpt.cpp`; the interesting part is not profitability but exact structural proof.
  - The key invariant is “every use’s inrange corresponds exactly to one struct member extent”; once that holds, splitting is straightforward.
  - The intrinsic precheck in `splitGlobals` is an optimization to avoid scanning globals when no downstream type-test consumer exists.
