# Research: sources/llvm-project/offload/plugins-nextgen/common/include/ErrorReporting.h

## Purpose
`ErrorReporting.h` provides human-oriented fatal diagnostics for offload memory and kernel execution errors. It formats allocation traces, kernel launch traces, device IDs, allocation kinds, GPU memory access faults, and trap-in-kernel reports before aborting when configured by the caller.

## Important APIs/Data Structures
- `ErrorReporter` is a static utility class in the plugin namespace.
- Color constants map report elements to LLVM `HighlightColor` values.
- `reportDeallocationOfNonAllocatedPtr`, `reportDeallocationOfDeallocatedPtr`, and `reportDeallocationOfWrongPtrKind` report invalid frees and abort.
- `reportMemoryAccessError(GenericDeviceTy &, void *, std::string &, bool)` explains a device pointer fault using allocation-trace metadata when available.
- `reportTrapInKernel(GenericDeviceTy &, KernelTraceInfoRecordTy &, std::function<bool(__tgt_async_info &)>)` finds the likely kernel in a matching async queue and reports a hardware trap.
- `reportKernelTraces(GenericDeviceTy &, KernelTraceInfoRecordTy &)` prints recent kernel launches according to device environment settings.
- Private helpers include `reportStackTrace`, `reportAllocationInfo`, `getAllocTyName`, and printf-style `print`/`reportError` wrappers.

## Control Flow
Invalid deallocation helpers print an error banner, the current stack trace, prior allocation/deallocation trace data, and then call `abort()`. Memory access reporting first prints the provided error string, suggests enabling allocation tracking when disabled, then asks the device for the closest known allocation trace. Depending on whether the pointer is inside, near, or far from known allocations, it prints allocation details and optionally aborts. Kernel trap reporting scans recorded kernel launches, filters by the async-info matcher, prints the prettified kernel name when known, emits a trap message, optionally prints the launch stack, and aborts. Kernel trace reporting counts recorded launches, limits output through `OMPX_TrackNumKernelLaunches`, and prints stack traces for the selected records.

## Dependencies
- `PluginInterface.h` supplies `GenericDeviceTy`, allocation trace records, kernel trace records, kernels, and environment variables.
- `Shared/EnvironmentVar.h` provides tracked environment variable names and values.
- LLVM support for formatting, colors, strings, raw streams, OpenMP name prettification, and fatal assertions.
- C/POSIX basics for `abort`, printf-style formatting, and integer formatting macros.

## Integration Points
- Used by target plugins such as AMDGPU to report GPU memory faults and queue exceptions with kernel context.
- Ties into generic allocation tracking through `AllocationTraceInfoTy` and `GenericDeviceTy::getClosestAllocationTraceInfoForAddr`.
- Ties into kernel launch tracking through `KernelTraceInfoRecordTy` and device settings such as `OMPX_TrackAllocationTraces` and `OMPX_TrackNumKernelLaunches`.

## Risks
- Several paths intentionally abort, so callers must only use these helpers for unrecoverable diagnostics.
- `reportError(ErrorStr.c_str())` treats the error string as a format string; unexpected `%` sequences in generated text could be risky.
- Stack trace formatting assumes LLVM-style `#N binary frame` lines and may degrade on other formats.
- The trap matcher selects the first matching recorded kernel and can only be as accurate as the kernel trace ring and async-info association.

## Test/Build Signals
- Build requires LLVM raw output, color, OpenMP frontend, and plugin interface declarations.
- Diagnostic tests can exercise allocation-trace reporting, disabled tracking suggestions, prior allocation chains, and kernel trace limits.
- Runtime fault tests on real plugins should verify that memory faults and trap instructions print kernel context before aborting.
