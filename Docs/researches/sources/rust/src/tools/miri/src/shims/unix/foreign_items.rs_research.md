# Research: sources/rust/src/tools/miri/src/shims/unix/foreign_items.rs

## Purpose
`foreign_items.rs` is the generic Unix foreign-function dispatcher for Miri. It maps libc and POSIX symbol names to Miri shim implementations, checks ABI/signature expectations, performs target gating, and delegates OS-specific names to platform modules.

## Important APIs and Data Structures
`is_dyn_sym(name, target_os)` decides which Unix symbols may be resolved dynamically through `dlsym`. It handles generic symbols such as `strlen`, `signal`, `getentropy`, and `getrandom`, then delegates to Android, FreeBSD, Linux, macOS, or Solaris/Illumos modules.

`EvalContextExt::sysconf` returns modeled values for page size, CPU count, passwd buffer size, and open-fd limit.

`EvalContextExt::strerror_r` formats a Miri errno into a C string and returns either success or `ERANGE`.

`EvalContextExt::emulate_foreign_item_inner` is the main dispatcher. It receives a symbol, ABI, guest operands, and destination place, and returns `EmulateItemResult`.

## Control Flow
The dispatcher matches `link_name.as_str()` and each arm checks the expected signature with `check_shim_sig`, `check_shim_sig_lenient`, or `check_shim_sig_variadic_lenient`. It then reads guest scalars or pointers, calls a narrower shim method, and writes the result into `dest`.

The file groups behavior by domain: environment, process info, fd I/O, filesystem access, sockets, time, allocation/mmap, dynamic symbol lookup, pthread TLS, synchronization primitives, threading, CPU affinity, randomness, unwinding, identity, and std-only startup stubs.

If no generic arm matches, dispatch falls through to platform-specific modules based on `this.tcx.sess.target.os`. Unsupported targets return `NotSupported`.

## Dependencies
This dispatcher depends on almost every Unix shim family through `crate::shims::unix::*`, plus allocation shims, CPU affinity state, TLS state, thread management, random generation, and target OS metadata. It also depends on Rust compiler ABI types (`FnAbi`, `CanonAbi`, `Ty`) for signature checking.

## Integration Points
Target-specific files such as `linux/foreign_items.rs` and `freebsd/foreign_items.rs` extend this file for symbol variants like `open64`, `stat@FBSD_1.0`, `__errno_location`, and `_umtx_op`.

The generic dispatcher is called by the higher-level Miri foreign-item mechanism. Its dynamic symbol whitelist also controls what `dlsym` may turn into a `DynSym` function pointer.

Many arms are thin adapters into other listed files: `fd.rs` for descriptor I/O, `fs.rs` for filesystem calls, Linux-like modules for epoll/eventfd through platform dispatch, and FreeBSD sync through the FreeBSD module.

## Risks
The central risk is semantic drift between libc ABIs and the shim signatures, especially for lenient signatures and platform-specific aliases. Many filesystem and process calls perform host effects unless isolation rejects them, so isolation checks must remain consistent. Std-only stubs are intentionally incomplete and should not accidentally become available to user code. CPU affinity and randomness behavior are modeled rather than kernel-accurate.

## Test and Build Signals
Useful signals include Miri test suites for libc shims, std startup on each Unix target, dynamic symbol resolution, pthread synchronization, filesystem operations, and isolation mode. Build signals include exhaustive imports for platform modules and compile-time failures when a libc type or constant is unavailable for a target.
