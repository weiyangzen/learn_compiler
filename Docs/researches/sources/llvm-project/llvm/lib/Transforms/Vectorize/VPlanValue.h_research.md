# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanValue.h

Source group: `group-006703-8febe1c517d3`
Grouped report: `Docs/researches/groups/group-006703-8febe1c517d3_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanValue.h`
- **Purpose:** Defines the core value/use/def model for VPlan, independent of concrete LLVM IR instructions where possible.
- **Important types:**
  - `VPValue`: base node in the VPlan def-use graph; tracks subclass ID, users, and optional underlying IR `Value`.
  - Live-in/symbolic flavors:
    - `VPIRValue` wraps a real IR `Value`.
    - `VPConstantInt` is a typed convenience overlay for constant integers.
    - `VPSymbolicValue` models symbolic quantities like `VF`, `UF`, vector trip count; includes materialization tracking.
  - Recipe-defined values:
    - `VPRecipeValue` base.
    - `VPSingleDefValue` and `VPMultiDefValue`.
  - Region-defined value:
    - `VPRegionValue`, used for region-owned entities like the canonical IV.
  - Graph utilities:
    - `VPUser` owns operands and updates use-lists.
    - `VPDef` owns defined `VPRecipeValue`s.
- **Key behaviors:**
  - `replaceAllUsesWith` / `replaceUsesWithIf` support bulk rewrites during transforms.
  - `getDefiningRecipe`, `getScalarType`, `isDefinedOutsideLoopRegions` are fundamental queries used throughout optimization and verification.
  - `VPSymbolicValue::markMaterialized` intentionally invalidates later user-list access through assertions.
- **Dependencies/integration:** This is the foundational IR substrate for VPlan recipes and transforms. Most files in this subset assume these ownership and use-list semantics are correct.
- **Risks/study notes:**
  - Lifetime invariants are strict: destructors assert that values have no remaining users.
  - Materialized symbolic values are intentionally dangerous to inspect afterward; transforms must replace uses before marking/materializing.
  - `VPUser::setOperand` enforces scalar-type consistency when types are known, which makes type threading important for later passes.
