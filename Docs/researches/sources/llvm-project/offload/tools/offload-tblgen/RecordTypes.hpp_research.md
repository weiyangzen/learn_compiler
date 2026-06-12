# Research: sources/llvm-project/offload/tools/offload-tblgen/RecordTypes.hpp

## Purpose
Typed C++ wrapper layer over raw LLVM TableGen records for the offload API schema.

## Important APIs/data structures
Defines `APIObject`, `HandleRec`, `MacroRec`, `TypedefRec`, `EnumValueRec`, `EnumRec`, `StructMemberRec`, `StructRec`, `ParamRec`, `ReturnRec`, `FunctionRec`, and `FptrTypedefRec`.

## Control flow
Constructors extract lists and optional fields from `Record`; generators use accessor methods instead of raw string/list queries while emitting code and docs.

## Dependencies
Depends on LLVM TableGen records, LLVM Support utilities, local record-wrapper headers, and generated liboffload API schema inputs.

## Integration points
Integrated into the offload TableGen executable that generates liboffload API, documentation, entry-point, print, export, and metadata artifacts.

## Risks
Wrapper assumptions encode schema conventions: enum names ending in `_t`, handle names ending in `_handle_t`, flag bit positions, range/type-info sentinel records, and `OL_ERRC_` prefixes.

## Test/build signals
Indirectly validated by all offload-tblgen actions; malformed schema access usually fails at generator runtime or produces lit check failures.

## Source notes
This report covers only `sources/llvm-project/offload/tools/offload-tblgen/RecordTypes.hpp` (249 source lines) from work item `group_006395`.
