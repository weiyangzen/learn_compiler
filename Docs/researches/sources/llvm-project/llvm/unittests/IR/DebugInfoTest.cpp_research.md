# Research: sources/llvm-project/llvm/unittests/IR/DebugInfoTest.cpp

Source group: `group-007247-b02021be6070`
Grouped report: `Docs/researches/groups/group-007247-b02021be6070_research.md`

## `sources/llvm-project/llvm/unittests/IR/DebugInfoTest.cpp`
Purpose: broad IR debug-info regression suite covering metadata flag parsing, debug-info stripping, `DbgVariableRecord`/`DbgMarker` behavior, assignment tracking, DIBuilder construction APIs, format conversion between legacy `dbg.value` intrinsics and new debug-record form, and a few metadata utility invariants.

Important symbols/configuration: local `parseIR`; `DINode::getFlag/getFlagString/splitFlags`; `stripNonLineTableDebugInfo`; `findDbgValues`, `findDVRDeclares`, `findDVRValues`; `DbgVariableRecord`, `DbgMarker`, `DbgValueInst`; assignment-tracking helpers under `at::` (`getDVRAssignmentMarkers`, `getAssignmentInsts`, `RAUW`, `deleteAssignmentMarkers`, `deleteAll`); `Instruction::mergeDIAssignID`, `dropUnknownNonDebugMetadata`; `Module::convertToNewDbgValues/convertFromNewDbgValues`; many `DIBuilder` creators for files, arrays, strings, fixed-point types, composite types, labels, etc.

Dependencies: IR parser, verifier, `DIBuilder`, `DebugInfoMetadata`, `DebugProgramInstruction`, `IRBuilder`, debug intrinsics, `Transforms/Utils/Local.h`, and internal context impl. Tests use embedded textual IR heavily, including `#dbg_value`/`#dbg_assign` records and `!DIAssignID` attachments.

Integration role: this file is effectively the behavioral contract for LLVM IR debug metadata manipulation. It ties together parsing/autoupgrade, verifier expectations, mutation helpers, metadata ownership/lifetimes, and DIBuilder front-end APIs.

Risks: many tests depend on subtle ordering and ownership semantics, especially use-list order of dbg records, marker absorption/trailing-record sinking, and destructive updates like `eraseFromParent`. These are brittle around representation changes. The strip test also assumes loop metadata rewrites correctly preserve CU reachability and verifier validity.

Study notes: useful clusters are flag parsing tests first, then `DbgVariableRecord` deletion/conversion tests, then assignment-tracking utilities, then DIBuilder construction APIs. The conversion tests are especially important because they encode compatibility expectations between intrinsic-based and record-based debug info.
