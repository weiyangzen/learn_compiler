# Research: sources/rust/tests/codegen-llvm/virtual-function-elimination.rs

## Purpose
This Rust compiler `codegen-llvm` test exercises trait object vtable and virtual-call optimization coverage. It compiles a small library and uses LLVM IR `CHECK` assertions to pin the expected lowering for exported or test-facing routines such as `used`, `used_through_sub_trait`, `by_rc`, `unused`, `by_rc_unused`; the file contains 22 FileCheck assertion lines centered on `; <virtual_function_elimination::S as virtual_function_elimination::T>`, `; <virtual_function_elimination::S as virtual_function_elimination::T>`, `; <virtual_function_elimination::S as virtual_function_elimination::T>`, `; <virtual_function_elimination::S as virtual_function_elimination::U>`.

## Important APIs/Data Structures
- Named functions: `used`, `used_through_sub_trait`, `by_rc`, `unused`, `by_rc_unused`, `subtrait_used`, `subtrait_unused`, `public_function`, `taking_t`, `taking_rc_t`, `taking_u`, `taking_v`, plus 1 more.
- Exported `#[no_mangle]` entry points: No named items beyond the crate-level test harness.
- Types, aliases, traits, or unions defined locally: `T`, `U`, `V`, `S`.
- Intrinsic or LLVM names referenced: `llvm.type.checked.load`.

## Control Flow
The file exposes focused entry points through `used`, `used_through_sub_trait`, `by_rc`, `unused`, `by_rc_unused`, `subtrait_used`, plus 7 more. These routines keep the Rust surface small so the generated LLVM IR can be matched directly.

## Dependencies
- Direct imports: `std::rc::Rc`.
- Path modules: No `#[path]` helper modules.
- External/test harness dependencies: Rust compiletest `codegen-llvm` FileCheck harness.

## Integration Points
This report belongs to the `codegen-llvm` test surface. The file integrates with compiletest through `//@` directives and with LLVM FileCheck through `// CHECK` comments; downstream compiler work should treat its expected IR as a regression contract for the specific optimization, ABI, intrinsic, or metadata behavior under test. The most visible integration assertions mention `; <virtual_function_elimination::S as virtual_function_elimination::T>::used`, `; <virtual_function_elimination::S as virtual_function_elimination::T>::used_through_sub_trait`, `; <virtual_function_elimination::S as virtual_function_elimination::T>::by_rc`, `; <virtual_function_elimination::S as virtual_function_elimination::U>::subtrait_used`, `; <virtual_function_elimination::S as virtual_function_elimination::V>::public_function`.

## Risks
the main maintenance risk is accidental codegen drift from optimizer, ABI, or library implementation changes.

## Test/Build Signals
Compiletest directives: `compile-flags: -Zvirtual-function-elimination -Clto -Copt-level=3 -Csymbol-mangling-version=v0`; `ignore-32bit`. FileCheck signal: 22 `CHECK` lines validate the emitted LLVM IR. The crate is built as a library so exported symbols are available for IR matching.
