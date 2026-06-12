# Research: sources/rust/compiler/rustc_codegen_llvm/src/callee.rs

## Purpose

`callee.rs` resolves Rust function and method instances into LLVM function values. It handles monomorphized function lookup, declaration, symbol naming, cross-codegen-unit references, Windows import-name quirks, external linkage, visibility, DLL import storage classes, and DSO-local assumptions.

The file is intentionally narrow: its main job is to make sure a callee reference has the correct LLVM declaration and linkage semantics before call sites use it.

## Important APIs and Data Structures

- `get_fn(cx, instance) -> &'ll Value` is the only public function in the file.
- `CodegenCx.instances` is used as the instance-to-LLVM-value cache.
- `tcx.symbol_name(instance).name` supplies the backend symbol.
- `cx.fn_abi_of_instance` computes the function ABI used by `cx.declare_fn`.
- `common::get_dllimport` and `common::i686_decorated_name` are used for Windows x86 import-library names.

## Control Flow

`get_fn` starts with sanity assertions that the instance has no inference variables or escaping bound vars. It returns immediately if the instance is already cached. Otherwise it computes the symbol and function ABI.

If a value with the symbol is already declared, that value is used. If not, the code declares a new LLVM function. On x86 Windows with matching DLL import metadata, it may declare the decorated import-library name instead of the Rust symbol. For this special path it also sets DLL import storage class to avoid LLVM treating certain undecorated names as private.

After declaration, the function is marked external because this branch represents an item not defined in the current codegen unit. The code then computes whether the declaration should have hidden visibility. Generic and non-generic instances are handled differently, taking `share_generics`, `InlineAttr::Never`, local reachability, local crate generic export policy, upstream monomorphization, and whether the item is codegened locally into account.

Finally, DLL import storage class may be applied for native libraries, `assume_dso_local` is called, the result is cached, and the function value is returned.

## Dependencies

The file depends on `rustc_middle` instance/type metadata, function ABI helper traits, target `Arch` and `Env`, `rustc_codegen_ssa::common` for MinGW naming helpers, the local `CodegenCx`, and the LLVM wrapper functions for linkage, visibility, and DLL storage class.

## Integration Points

`context.rs` exposes `get_fn` through `MiscCodegenMethods::get_fn` and `get_fn_addr`. Constant pointer lowering in `common.rs` and `consts.rs` can resolve function global allocations through this path. Call construction in `builder.rs` receives the returned LLVM value.

## Risks

Visibility and import decisions are subtle because declarations may point to upstream crates, other codegen units, native libraries, or local monomorphizations. Incorrect hidden visibility can break linking or generic sharing. Incorrect DLL import handling can break Windows x86, especially with decorated names and MinGW/MSVC differences. The cache assumes a single LLVM value per `Instance`; any conflicting declaration type would need to be caught before use.

## Test/Build Signals

Useful signals are cross-CGU and cross-crate codegen tests, generic sharing tests, Windows MSVC and MinGW x86 import tests, dynamic/static linking tests, and LLVM IR checks for `external`, `hidden`, `dllimport`, and DSO-local attributes. Link tests are especially important because many regressions only appear after object emission.
