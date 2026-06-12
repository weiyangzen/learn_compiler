# Research: sources/rust/compiler/rustc_codegen_llvm/src/builder/autodiff.rs

## Purpose

`builder/autodiff.rs` lowers Rust autodiff attributes into calls expected by the Enzyme LLVM pass. It adjusts user-facing differentiation activity annotations to the LLVM ABI shape, maps the caller's LLVM arguments into Enzyme's vararg calling convention, declares the Enzyme entry point, attaches TypeTree metadata when needed, and stores the Enzyme result back to the destination place.

The file is specific to the experimental `rustc_autodiff` path and exists because Rust source-level function arguments do not always correspond one-to-one with LLVM IR arguments. Slices, scalar pairs, zero-sized values, duplicated/shadow arguments, and vector-width differentiation all need explicit ABI-aware handling.

## Important APIs and Data Structures

- `adjust_activity_to_abi` mutates a `ThinVec<DiffActivity>` so activity metadata matches LLVM ABI argument lowering.
- `generate_enzyme_call` is the public codegen entry for replacing a placeholder autodiff wrapper body with an Enzyme call.
- `match_args_from_caller_to_enzyme` is the core private mapper from outer LLVM arguments and `DiffActivity` entries into Enzyme varargs.
- `DiffActivity` drives metadata choices such as `enzyme_const`, `enzyme_out`, `enzyme_dup`, `enzyme_dupv`, `enzyme_dupnoneed`, and their vector variants.
- `DiffMode` selects `__enzyme_fwddiff` for forward mode and `__enzyme_autodiff` for reverse mode.
- `FncTree` carries TypeTree information used by Enzyme to understand memory layout.

## Control Flow

`adjust_activity_to_abi` first validates that the differentiated type is a function pointer, obtains its signature and function ABI, then walks Rust-level inputs. Slice references get an inserted synthetic `FakeActivitySize` entry for their length argument; duplicated slice activities store the element byte size. Zero-sized arguments with `PassMode::Ignore` have their activity removed. Scalar-pair arguments duplicate their activity so the eventual metadata count matches the two LLVM operands.

`generate_enzyme_call` chooses an Enzyme function name based on mode and appends the outer wrapper name to keep declarations unique. It declares a variadic Enzyme function with the differentiated function's calling convention, seeds the argument vector with the primal function pointer, optional return and width metadata, then delegates argument construction to `match_args_from_caller_to_enzyme`. If TypeTree data is present, it is attached to the primal function. Finally, the builder emits the call and stores any non-void, non-empty result into the destination place.

`match_args_from_caller_to_enzyme` loops over activities and outer LLVM args in parallel. It emits named global markers for Enzyme metadata, adds primal arguments, adds shadow arguments for duplicated inputs, treats duplicated slices as pointer/length pairs, computes vector slice stride for `Dualv`, and advances both activity and LLVM argument positions carefully.

## Dependencies

This file uses `rustc_ast::expand::autodiff_attrs`, HIR `RustcAutodiff`, ABI pass modes, `TyCtxt` layout queries, and the local `Builder`, `SimpleCx`, `declare_simple_fn`, `llvm` wrappers, and `typetree::add_tt`.

## Integration Points

The module is imported by `builder.rs` and is used from codegen paths that see autodiff attributes. It relies on the builder's call and store machinery, on `SimpleCx` for declaring globals/constants, and on the TypeTree subsystem used elsewhere in `builder.rs` for memcpy metadata.

## Risks

The largest risk is ABI drift: any change in Rust argument lowering, slice lowering, scalar-pair representation, or Enzyme's expected convention can make the constructed vararg list wrong. Index arithmetic in `match_args_from_caller_to_enzyme` is deliberately manual and has several assumptions about following shadow arguments. Slice shadow-size checking is noted as future work, so mismatched primal/shadow slice sizes may remain unsafe. The Enzyme declaration is variadic and best-effort for calling convention/visibility, which may be target-sensitive.

## Test/Build Signals

Useful signals include compiler build success with autodiff enabled, LLVM verifier success, Enzyme integration tests for forward and reverse mode, scalar-pair arguments, zero-sized arguments, slice references, duplicated and vector-width activities, and TypeTree-dependent memory operations. Negative tests should cover invalid activity combinations and unsupported variadic differentiation once that support is clarified.
