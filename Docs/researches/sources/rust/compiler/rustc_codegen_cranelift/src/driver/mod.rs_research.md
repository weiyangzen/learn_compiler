# Research: sources/rust/compiler/rustc_codegen_cranelift/src/driver/mod.rs

## Purpose

This file defines shared driver utilities for the Cranelift backend and declares the AOT and optional JIT driver modules. Its core job is predeclaring function symbols before codegen and adapting Cranelift timing passes to rustc's measureme profiler.

## Important APIs/Data Structures

- `pub(crate) mod aot`: always-available AOT driver.
- `#[cfg(feature = "jit")] pub(crate) mod jit`: optional JIT driver.
- `predefine_mono_items(tcx, module, mono_items)`: declares non-naked function mono items in a Cranelift module.
- `MeasuremeProfiler(SelfProfilerRef)`: Cranelift timing profiler adapter.
- `TimingGuard`: owns a cloned `SelfProfilerRef` and an optional profiling guard.

## Control Flow

`predefine_mono_items` runs under a profiler activity, checks whether the crate is `compiler_builtins`, and iterates deterministic mono items. Function items compute the symbol name, signature, and Cranelift linkage, then skip naked functions because those are emitted into a separate object and can be declared later. Other functions are declared in the module. Static and global assembly mono items are ignored by this predefinition pass.

`MeasuremeProfiler::start_pass` builds a `TimingGuard`, stores a cloned profiler in `ManuallyDrop`, then starts a rustc generic activity named after the Cranelift pass. `TimingGuard::drop` ends the inner timing guard before manually dropping the profiler clone.

## Dependencies

The file depends on rustc profiling, mono item metadata, codegen function attributes, local ABI signature generation through the prelude, and `crate::linkage::get_clif_linkage`. The profiler adapter depends on `cranelift_codegen::timing::Profiler`.

## Integration Points

Both AOT and JIT drivers call `predefine_mono_items` before function bodies are generated so function references can resolve inside the module. The timing adapter is installed by driver code before Cranelift compilation so Cranelift pass timings appear in rustc self-profiler output.

## Risks

- Naked functions must stay skipped here; declaring them like normal functions would conflict with separate assembly emission.
- Linkage calculation depends on crate type and compiler-builtins status.
- `TimingGuard` uses unsafe lifetime extension around `SelfProfilerRef`; drop ordering is deliberately controlled and must remain correct.

## Test/Build Signals

Signals include successful codegen for functions that reference each other before definition, correct handling of naked functions, and self-profiler output showing Cranelift pass names. Build failures would likely involve duplicate or missing symbol declarations, incorrect linkage, or timing guard lifetime issues.
