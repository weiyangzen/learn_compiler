# Research: sources/llvm-project/llvm/utils/TableGen/Common/CodeGenRegisters.cpp

Source group: `group-007277-6ef8f31caa08`
Grouped report: `Docs/researches/groups/group-007277-6ef8f31caa08_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/CodeGenRegisters.cpp`

- Purpose: implements LLVM TableGen’s register-bank analysis: subregister indices, registers, register classes, synthesized tuple registers/classes, register units, lane masks, and pressure-set derivation.
- Important symbols:
  - `CodeGenSubRegIndex`:
    - constructors load namespace/ranges or synthesize unnamed indices;
    - `updateComponents` processes `ComposedOf` and `CoveringSubRegIndices`;
    - `computeLaneMask`, `setConcatenationOf`, `computeConcatTransitiveClosure` derive lane and concatenation structure.
  - `CodeGenRegister`:
    - `buildObjectGraph` wires explicit subregs and symmetric aliases;
    - `computeSubRegs` recursively builds full subregister maps, infers missing composed names, creates native register units, and derives concatenation spellings;
    - `computeSecondarySubRegs` discovers extra covered subregisters from leading superregs;
    - `computeSuperRegs` produces topologically ordered superreg lists and `TopoSig`;
    - `inheritRegUnits` / `getWeight` support later pressure modeling.
  - `TupleExpander`: expands `RegisterTuples` set-theory defs into synthesized `Record`s, copying most prototype fields while replacing `SubRegs`, `AsmName`, `CostPerUse`, and some defaults.
  - `CodeGenRegisterClass`:
    - constructor loads members, alternative allocation orders, type/mode size info, allocatability, priorities, `TSFlags`, and pressure-set participation;
    - `inheritProperties` fills synthesized-class properties from nearest superclass;
    - `computeSubClasses`, `getMatchingSubClassWithSubRegs`, `buildRegUnitSet`, `extendSuperRegClasses` drive class algebra and subreg/superreg relationships.
  - `CodeGenRegBank::CodeGenRegBank` orchestrates the whole pipeline: set expanders, subreg indices, registers, tuples, object graph, subregs/superregs, class creation, inferred classes, and categories.
  - Derived-info pipeline:
    - `computeComposites`
    - `computeSubRegLaneMasks`
    - `computeRegUnitWeights`
    - `enforceRegUnitIntervals`
    - `computeRegUnitSets`
    - `computeRegUnitLaneMasks`
  - Inference helpers:
    - `inferCommonSubClass`
    - `inferSubClassWithSubReg`
    - `inferMatchingSuperRegClass`
    - `computeInferredRegisterClasses`
  - Query helpers:
    - `getRegisterClassForRegister`
    - `regClassContainsReg`
    - `getMinimalPhysRegClass`
    - `getSuperRegForSubReg`
    - `computeCoveredRegisters`
- Dependencies: broad LLVM ADT usage (`BitVector`, `DenseMap`, `IntEqClasses`, graph/postorder utilities, set algorithms, `SetTheory`), TableGen diagnostics/records, `TGTimer`, and `LaneBitmask`.
- Integration role: this is the core semantic engine behind target register description lowering. It turns declarative register/class definitions into the data structures consumed by register-info emitters, allocator pressure modeling, subregister copy logic, and call-preserved mask computation.
- Risks:
  - Many algorithms are recursive or iterative to fixed point; malformed or highly irregular register graphs can trigger fatal errors, warnings, or performance-heavy paths.
  - Comments note at least one subtlety in `computeRegUnitSets`: loop bound `EndIdx` is fixed while new sets are pushed, so “including new ones” is questionable.
  - Ambiguous subregister compositions are only warned in some cases, so downstream behavior may depend on chosen synthesized mappings.
  - Register-unit interval enforcement can fail late after renumbering attempts.
  - Pressure-set and weight normalization rely on approximations/adopted units; exact class-uniform weighting is not strictly guaranteed.
- Study notes:
  - The constructor builds explicit structure; `computeDerivedInfo()` adds the expensive derived model later.
  - `TopoSig` is a key optimization concept: equal signatures mean identical subregister shape.
  - Distinguish native units (aliasing semantics) from adopted units (pressure-only weight correction).
