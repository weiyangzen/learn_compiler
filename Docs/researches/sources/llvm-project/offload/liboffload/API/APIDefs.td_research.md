# Research: sources/llvm-project/offload/liboffload/API/APIDefs.td

## Purpose
This TableGen file defines the meta-model used to describe and generate the liboffload C API, including parameters, returns, enums, structs, typedefs, macros, handles, and validation rules.

## Important APIs and Data Structures
Important TableGen classes include `Param`, `RangedParam`, `TypeTaggedParam`, `Return`, `Function`, `Etor`, `TaggedEtor`, `Enum`, `StructMember`, `Struct`, `Typedef`, `FptrTypedef`, `Macro`, and `Handle`. Helper classes detect handle, callback, and pointer types and add default null-handle/null-pointer return conditions.

## Control Flow
The TableGen logic builds `Function.all_returns` by concatenating default returns and function-specific returns, then augmenting them with generated invalid-null-handle and invalid-null-pointer conditions based on parameter type and optional flags.

## Dependencies
It depends on LLVM TableGen language features and the offload tablegen backend invoked by `offload-tblgen`.

## Integration Points
All API definition files include or build on these classes. Generated headers, entry point lists, function-name tables, implementation declarations, and print helpers derive from this model.

## Risks
Type detection is string-suffix based, so unconventional typedef names may miss automatic validation. Changing `PREFIX` changes generated API naming broadly. Default return augmentation can duplicate or alter documented error behavior if function declarations are imprecise.

## Test and Build Signals
Successful `OffloadGenerate` tablegen output and generated-header compilation validate this file. API documentation/generation diffs are important review signals for changes.
