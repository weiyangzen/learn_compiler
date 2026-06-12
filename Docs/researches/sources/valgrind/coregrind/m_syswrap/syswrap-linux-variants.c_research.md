# Research: sources/valgrind/coregrind/m_syswrap/syswrap-linux-variants.c

## Purpose

`syswrap-linux-variants.c` is a Linux-only extension point for minor, non-vanilla Linux syscall variants. Its header comment explains that the standard Linux syscall model lives in the generic, Linux, architecture-specific Linux, and VKI header files, while this file is reserved for custom kernel or kernel-module extensions that should not pollute the normal model.

In the current file, the only implemented variant hook is for BProc. The BProc pre-hook always returns `0`, meaning the syscall should be handed to the real kernel, and the post-hook performs no work.

## Important APIs/Data Structures

The file exports two functions through the `ML_` namespace:

- `ML_(linux_variant_PRE_sys_bproc)(UWord arg1, ..., UWord arg6)` returns an `Int` status. Its contract is documented directly above the function: return `0` to pass the syscall to the kernel, or a nonzero value to fail with that value.
- `ML_(linux_variant_POST_sys_bproc)(UWord arg1, ..., UWord arg6)` is the post-syscall hook for the same variant and currently has an empty body.

No variant-specific structs, constants, or enums are defined yet. That is notable because the file comment says this file should contain all constants and types needed by non-vanilla wrappers rather than adding them to the normal `vki*.h` headers.

## Control Flow

The whole file is compiled only when `VGO_linux` is defined.

The BProc path is intentionally pass-through:

- The pre-hook receives six raw syscall arguments.
- It returns `0` unconditionally.
- The syscall dispatcher or Linux wrapper layer interprets that as "let the kernel handle this syscall".
- The post-hook receives the same six raw arguments and does nothing.

There is no memory annotation, file descriptor tracking, address-space notification, status rewrite, or tool callback in this file today.

## Dependencies

The include list mirrors much of the syscall wrapper environment:

- Core basics and ABI types: `pub_core_basics.h`, `pub_core_vki.h`, `pub_core_threadstate.h`, `pub_core_syscall.h`.
- Address-space and mapping helpers: `pub_core_aspacemgr.h`, `pub_core_debuginfo.h`, `pub_core_transtab.h`.
- Runtime utilities: `pub_core_debuglog.h`, `pub_core_libcbase.h`, `pub_core_libcassert.h`, `pub_core_libcfile.h`, `pub_core_libcprint.h`, `pub_core_libcproc.h`, `pub_core_mallocfree.h`.
- Tool, options, scheduling, and signal interfaces: `pub_core_tooliface.h`, `pub_core_options.h`, `pub_core_scheduler.h`, `pub_core_signals.h`.
- Local private contracts: `priv_types_n_macros.h` and `priv_syswrap-linux-variants.h`.

Most of these headers are not used by the current no-op implementation, but they establish the expected environment for future variant wrappers that may need normal syscall wrapper services.

## Integration Points

The direct integration point is `priv_syswrap-linux-variants.h`, which should declare these hooks for whichever Linux syscall dispatch code calls them.

The functional integration is with Linux syscall wrapping for custom variants. The return convention of `ML_(linux_variant_PRE_sys_bproc)` gives the caller a simple policy decision: continue to the kernel on `0`, or synthesize a failure for a nonzero return value.

Because the post-hook is empty, this file currently does not integrate with Valgrind's memory tracking, fd tracking, aspacem notifications, debuginfo notifications, or error manager beyond being compiled into the same subsystem.

## Risks

The main risk is false confidence from the broad include list. Future changes may assume normal wrapper behavior exists here, but the current BProc hooks do not validate arguments, annotate client memory, or update any Valgrind state.

The pre-hook return contract is compact but easy to misuse: `0` means pass through, while nonzero means fail with that value. A caller and callee must agree whether the nonzero value is a positive errno, a negative errno, or another wrapper-specific failure code.

If BProc or another variant syscall returns file descriptors, maps memory, changes signal/thread state, or reads/writes client buffers, this no-op pattern would be insufficient. Such syscalls would need the same kinds of `PRE_MEM_*`, `POST_MEM_*`, `ML_(fd_allowed)`, fd recording, and aspacem/tool notifications used in the generic wrappers.

Keeping non-vanilla constants local is intentional, but it can duplicate ABI knowledge if multiple variant files or architecture wrappers need the same extension definitions.

## Test/Build Signals

Build signals are straightforward: this file should compile only for Linux builds with `VGO_linux` defined, and it should be excluded from non-Linux builds.

The minimum behavioral signal is that a BProc syscall routed through these hooks still reaches the kernel because the pre-hook returns `0`.

If future variant handlers are added, tests should verify the pre-hook failure convention, syscall status propagation, client memory annotations, file descriptor tracking, and any address-space or debug-info notifications required by the specific variant.

Because the current post-hook is empty, there are no current post-call state changes to validate beyond ensuring the hook can be called safely.
