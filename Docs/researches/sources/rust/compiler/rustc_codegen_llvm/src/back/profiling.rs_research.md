# Research: sources/rust/compiler/rustc_codegen_llvm/src/back/profiling.rs

## Purpose

`back/profiling.rs` adapts LLVM pass-manager callbacks into rustc self-profiler events. It records nested timing guards around individual LLVM passes and labels them with pass names plus demangled IR unit names.

## Important APIs and Data Structures

- `llvm_args_to_string_id` creates an `EventId` from a pass name and one or more IR names.
- `LlvmSelfProfiler` owns an `Arc<SelfProfiler>`, a stack of active `TimingGuard`s, and the event-kind string id for `"LLVM Pass"`.
- `LlvmSelfProfiler::new` initializes the profiler adapter.
- `before_pass_callback` starts and pushes a timing guard for a pass.
- `after_pass_callback` pops the most recent guard.
- `selfprofile_before_pass_callback` and `selfprofile_after_pass_callback` are C ABI callbacks passed to LLVM.

## Control Flow

When LLVM starts a pass, the C callback receives an opaque pointer to `LlvmSelfProfiler`, converts the pass and IR names from C strings, demangles each comma-separated IR name component, allocates a profiling event label, and pushes a timing guard. When LLVM finishes the pass, the after callback pops the guard, ending the measurement. The stack handles nested pass callbacks.

## Dependencies

The file depends on `measureme` event identifiers and separator bytes, `rustc_data_structures::profiling::{SelfProfiler, TimingGuard}`, `rustc_demangle`, `Arc`, and C FFI types. It is used by `back/write.rs` when LLVM pass recording is enabled.

## Integration Points

`write.rs::llvm_optimize` constructs `LlvmSelfProfiler` when `SelfProfilerRef::llvm_recording_enabled()` is true and passes the two extern callbacks plus the profiler pointer into `LLVMRustOptimize`. The generated events appear in rustc self-profile output as `"LLVM Pass"` activities.

## Risks

The unsafe callbacks assume LLVM passes back the same valid `LlvmSelfProfiler` pointer and valid UTF-8 C strings. Unbalanced LLVM before/after callbacks would leave the timing stack inconsistent or pop from an empty stack. The parser for `LazyCallGraph::SCC` names assumes comma-space separation after trimming parentheses.

## Test and Build Signals

Signals include successful optimized builds with self-profiling enabled, self-profile traces containing LLVM pass events, balanced timing with no panics from stack pops, and readable demangled IR names for single functions and SCC-style multi-name pass targets.
