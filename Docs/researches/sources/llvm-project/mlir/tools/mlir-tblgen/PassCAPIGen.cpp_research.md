# Research: sources/llvm-project/mlir/tools/mlir-tblgen/PassCAPIGen.cpp

## Purpose
`PassCAPIGen.cpp` generates C API declarations and definitions for MLIR passes described by TableGen `PassBase` records. It provides functions to create individual passes, register individual passes, and register all passes in a named pass group.

## Important APIs and Data Structures
- Command-line option category: `passGenCat` for `gen-pass-capi-header` and `gen-pass-capi-impl`.
- `-prefix` / `groupName`: required naming prefix used in emitted symbols such as `mlirCreate<prefix><pass>` and `mlirRegister<prefix>Passes`.
- Templates:
  - `passDecl`: C declarations for one pass create/register pair.
  - `fileHeader` and `fileFooter`: generated C header wrapper with `mlir-c/Pass.h` and `extern "C"`.
  - `passCreateDef`: implementation for one pass create/register pair.
  - `passGroupRegistrationCode`: implementation for the whole group registration function.
- `emitCAPIHeader(const RecordKeeper &, raw_ostream &)`: emits C declarations.
- `emitCAPIImpl(const RecordKeeper &, raw_ostream &)`: emits C++ definitions.
- `GenRegistration` entries: `gen-pass-capi-header` and `gen-pass-capi-impl`.

## Control Flow
Header generation emits the fixed file header, a declaration for `mlirRegister<groupName>Passes`, then iterates all records derived from `PassBase`. For each pass it wraps the record in `mlir::tblgen::Pass`, gets the TableGen definition name, and emits create/register declarations with the configured prefix.

Implementation generation emits a generated-file marker, emits the group registration wrapper that calls `register<groupName>Passes()`, then iterates all `PassBase` records. For each pass it chooses a constructor expression: the pass's explicit TableGen constructor when present, otherwise `create<PassDefName>()`. It emits a C API create function returning `wrap(constructor.release())` and an individual registration function calling `register<PassDefName>()`.

## Dependencies
- MLIR TableGen: `GenInfo.h` for registration and `Pass.h` for the `Pass` wrapper.
- LLVM support: command-line parsing, `formatv`, string extras, TableGen record access, and diagnostics.
- Generated implementation assumes C++ helpers/functions exist in the includer context: `wrap`, pass constructors, individual `register<Pass>()` functions, and group `register<groupName>Passes()`.
- Generated header includes `mlir-c/Pass.h` for `MlirPass` and `MLIR_CAPI_EXPORTED`.

## Integration Points
- Used by build rules that generate MLIR C API pass headers and implementation fragments from pass TableGen files.
- The `-prefix` option avoids symbol collisions across pass libraries by namespacing C symbols.
- Generated C declarations are consumed by C clients; generated C++ implementations bridge to C++ pass factories and registration functions.

## Risks
- `groupName` is not validated in this file. Empty or malformed prefixes can create invalid or colliding C symbols.
- Constructor expressions are inserted as raw C++ strings from TableGen or derived from record names; missing constructors or wrong namespaces will fail at compile time.
- `wrap({2}.release())` assumes constructors return owning smart pointers compatible with `.release()`.
- Iteration order follows `RecordKeeper::getAllDerivedDefinitions("PassBase")`; if deterministic public header order matters, this file does not explicitly sort.
- The source banner says `Pass.cpp`, which is cosmetic but can confuse source tracing.

## Test/Build Signals
- Generator signal: `mlir-tblgen -gen-pass-capi-header -prefix=<Name>` and `-gen-pass-capi-impl` should produce matching declarations/definitions.
- Compile signal: generated implementation should compile when included with the corresponding C++ pass factory and registration declarations.
- ABI signal: generated C symbols should use the configured prefix and expose `MlirPass` creation plus registration functions.
- Runtime signal: calling generated create functions should produce wrapped pass handles, and registration functions should register individual and grouped passes.
