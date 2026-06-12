# Research: sources/valgrind/coregrind/m_stacktrace.c

## Purpose

`m_stacktrace.c` captures, formats, and applies stack traces for client threads. It provides architecture-specific unwind workers and architecture-independent wrappers that obtain starting registers, ask `m_stacks` for stack bounds, perform unwinding, remove selected syscall helper frames, and print or iterate over the resulting instruction pointers.

The implementation favors DWARF/CFI unwinding where available, with architecture-specific fallbacks such as frame-pointer chains, link registers, stack scanning, and syscall stubs.

## Important APIs and Data Structures

- `VG_(get_StackTrace_wrk)`: platform-specific worker defined under architecture conditionals. It fills instruction pointer arrays and optional stack/frame pointer arrays.
- `VG_(get_StackTrace_with_deltas)`: public wrapper that accepts first-frame IP/SP deltas.
- `VG_(get_StackTrace)`: public wrapper with only first IP delta.
- `VG_(pp_StackTrace)`: prints a stack trace.
- `VG_(get_and_pp_StackTrace)`: captures and immediately prints a trace.
- `VG_(apply_StackTrace)`: calls a callback for each visible IP, optionally hiding frames below `main`.
- `RECURSIVE_MERGE`: optional recursive-frame compression controlled by `VG_(clo_merge_recursive_frames)`.
- x86-only `fp_CF_verif_cache`, `FPO_info_present`, and `fp_CF_verif_generation`: cache verification of frame-pointer unwinding against CFI.
- `D3UnwindRegs`: architecture-specific register bundle passed to `VG_(use_CF_info)`.
- `UnwindStartRegs`: starting register set produced by `VG_(get_UnwindStartRegs)`.

ARM-specific helpers such as `looks_like_RA`, `looks_like_ARM_call`, `looks_like_Thumb_call32`, and memory permission checks support optional stack scanning.

## Control Flow

`VG_(get_StackTrace_with_deltas)` obtains starting registers from the thread, applies x86 `_dl_sysinfo_int80` syscall adjustment when needed, calls `VG_(stack_limits)` to refine stack bounds, applies requested first-frame deltas, and invokes the selected `VG_(get_StackTrace_wrk)` implementation. On Linux it then trims top frames that are known glibc syscall-cancellation helpers when the thread is in a syscall.

Every worker starts by recording the current IP as frame zero and establishing lower and upper bounds for safe stack/frame-pointer access. Most workers round the high stack limit up to a page boundary and subtract one word to allow safe return-address probing.

The x86 worker combines frame-pointer unwinding with CFI verification. It caches whether future unwinds for an IP can use fast FP unwinding, have no CFI, or must use CFI. It falls back carefully when stack bounds look bogus.

The amd64 worker first tries CFI. If CFI fails, it tries the conventional saved-RBP chain. As a last resort it treats the current stack pointer word as a return address. Darwin and older FreeBSD syscall stubs get special handling because syscall wrappers may lack normal prologues.

The ppc worker uses the stack backchain and LR save slots, with special handling for ppc64 TOC/function redirection stubs and hidden redirect stacks. It uses debuginfo names to decide whether the initial LR is actually the first return address.

The ARM worker first uses CFI. If enabled by `--unw-stack-scan-*` thresholds, it may scan the link register and nearby stack words for plausible ARM or Thumb return addresses. The plausibility checks inspect executable/translated memory and call-instruction encodings.

The ARM64, s390x, and RISC-V workers primarily use CFI and have small first-frame or link-register fallbacks. The MIPS/nanomips worker uses CFI, then inspects function prologue instructions to infer stack adjustment, and finally falls back to the return address register for the first frame.

Printing uses `VG_(apply_StackTrace)`, which can truncate frames below `main` unless `VG_(clo_show_below_main)` is set. `printIpDesc` expands inlined frames through `InlIPCursor` and formats either XML or user messages.

## Dependencies

This module depends on thread state, debuginfo, address-space manager, libc helpers, assertions, printing, machine register capture, options, stack limits, syscall state, xarray/inlined-IP helpers, client state, trampoline symbols, and generated platform configuration.

Important external APIs include `VG_(get_UnwindStartRegs)`, `VG_(stack_limits)`, `VG_(use_CF_info)`, `VG_(current_DiEpoch)`, `VG_(get_fnname_raw)`, `VG_(get_fnname_kind_from_IP)`, `VG_(describe_IP)`, `VG_(new_IIPC)`, `VG_(next_IIPC)`, `VG_(delete_IIPC)`, `VG_(is_in_syscall)`, and `VG_(am_find_nsegment)`.

On Darwin the file declares and uses `ML_(safe_to_deref)` to reduce unwinder faults while probing frame pointers.

## Integration Points

- `m_signals.c` uses stack traces for fatal-signal diagnostics and signal tracing.
- Error reporting and suppression logic consume stack traces through `VG_(record_ExeContext)` paths outside this file.
- `m_stacks.c` supplies stack bounds that prevent unwinding from reading beyond valid client stack memory.
- `m_debuginfo` supplies CFI, function names, inline frame expansion, and function-kind classification for hiding below-main frames.
- Syscall wrapping influences both start-register adjustments and post-processing removal of syscall helper frames.
- Architecture ports integrate by providing `UnwindStartRegs` fields, `D3UnwindRegs` layouts, and `VG_(use_CF_info)` support.

## Risks

- Unwinding necessarily reads client memory. Bounds checks reduce but do not eliminate risk from corrupted stack/frame pointers, hence several platform-specific guard paths.
- Return addresses are adjusted by subtracting one byte or instruction-width-specific offsets to refer to call sites; wrong adjustment can affect symbolization and CFI lookup.
- Architecture-specific fallbacks are heuristic. ARM stack scanning and MIPS prologue inspection can produce incomplete or approximate traces.
- x86's frame-pointer-vs-CFI cache trades correctness and performance; stale or colliding cache entries are mitigated by debuginfo generation checks but remain subtle.
- Stack traces very early in process startup, during pthread setup, or in syscalls can have intentionally shallow output.
- Platform conditionals are dense, so build success on one target does not strongly validate another target's unwinder.

## Test/Build Signals

Build coverage should include all supported architecture/OS combinations because each has a separate `VG_(get_StackTrace_wrk)` body and register layout assumptions.

Runtime tests should include ordinary CFI unwinds, frame-pointer-only code, omitted-frame-pointer code, recursive frame merging, traces during blocking syscalls, traces from signal/fatal paths, traces with invalid or near-boundary stack pointers, `--show-below-main` behavior, XML and text formatting, and architecture-specific fallbacks such as ARM stack scanning or MIPS return-address fallback.

Useful diagnostics include debug prints guarded by local `debug` booleans, user-visible stack traces, XML `<stack>` output, and changes in trace depth after syscall helper trimming.
