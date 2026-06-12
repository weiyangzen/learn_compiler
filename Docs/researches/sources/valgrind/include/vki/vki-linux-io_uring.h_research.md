# Research: sources/valgrind/include/vki/vki-linux-io_uring.h

## Purpose

`vki-linux-io_uring.h` mirrors the Linux 5.2 `io_uring` UAPI under Valgrind's VKI naming convention. It defines the submission/completion queue entry layouts, setup parameters, mmap offsets, and register/enter flags needed for Valgrind to understand `io_uring_setup`, `io_uring_enter`, `io_uring_register`, and related memory mappings.

The file is an ABI description only. It does not implement queue management or asynchronous I/O semantics.

## Important APIs and Data Structures

`struct vki_io_uring_sqe` describes a submission queue entry. Important fields are `opcode`, `flags`, `ioprio`, `fd`, `off`, `addr`, `len`, operation-specific flags in a union, `user_data`, and either `buf_index` or padding. The supported operation constants in this header cover the original Linux 5.2 set: NOP, READV, WRITEV, FSYNC, READ_FIXED, WRITE_FIXED, POLL_ADD, POLL_REMOVE, SYNC_FILE_RANGE, SENDMSG, and RECVMSG.

SQE flags are defined as `VKI_IOSQE_FIXED_FILE`, `VKI_IOSQE_IO_DRAIN`, and `VKI_IOSQE_IO_LINK`. Setup flags are `VKI_IORING_SETUP_IOPOLL`, `VKI_IORING_SETUP_SQPOLL`, and `VKI_IORING_SETUP_SQ_AFF`. `VKI_IORING_FSYNC_DATASYNC` describes an operation-specific fsync flag.

`struct vki_io_uring_cqe` describes completion queue entries with `user_data`, result code `res`, and `flags`.

The mmap interface is represented by `VKI_IORING_OFF_SQ_RING`, `VKI_IORING_OFF_CQ_RING`, and `VKI_IORING_OFF_SQES`. `struct vki_io_sqring_offsets` and `struct vki_io_cqring_offsets` describe kernel-provided offsets inside the mapped rings.

`struct vki_io_uring_params` is the setup argument/result structure. It carries queue entry counts, setup flags, SQ poll thread settings, reserved fields, and the SQ/CQ offset descriptors. `VKI_IORING_ENTER_GETEVENTS` and `VKI_IORING_ENTER_SQ_WAKEUP` describe `io_uring_enter` behavior, while `VKI_IORING_REGISTER_*` constants describe buffer, file, and eventfd registration operations.

## Control Flow

This header has no runtime control flow. It is guarded by `_VKI_IO_URING_H_` and provides structs and constants.

The implied syscall flow is: a guest calls `io_uring_setup` with `struct vki_io_uring_params`; on success, the kernel fills ring sizes and offsets; the guest mmaps SQ ring, CQ ring, and SQE areas using the magic offsets; it writes SQEs and advances ring state; `io_uring_enter` submits and optionally waits; completions appear as CQEs; optional `io_uring_register` calls install fixed buffers, fixed files, or eventfd notification.

## Dependencies

The header depends on Valgrind VKI fixed-width integer aliases such as `__vki_u8`, `__vki_u16`, `__vki_u32`, `__vki_u64`, and `__vki_s32`. It assumes those are already available from the surrounding Linux VKI include stack.

It does not include Linux headers directly and intentionally mirrors a specific UAPI snapshot: Linux 5.2 `include/uapi/linux/io_uring.h`.

## Integration Points

The main integration points are Linux syscall wrappers for `io_uring_setup`, `io_uring_enter`, `io_uring_register`, and mmap handling for io_uring file descriptors. The structs allow wrappers to mark queue parameter memory as read/write, recognize ring mappings by offset, and understand fixed-buffer/file registration payloads.

Memory tools can use `struct vki_io_uring_sqe` and `struct vki_io_uring_cqe` layouts to reason about buffers referenced by asynchronous operations, especially `addr`, `len`, iovec counts, and operation-specific flags.

## Risks

This file mirrors the early Linux 5.2 ABI and omits many operations and flags added later. Modern applications may use newer SQE fields, opcodes, setup flags, register commands, personalities, provided buffers, multishot operations, or extended CQE behavior that this header cannot describe.

Asynchronous I/O has delayed memory effects. Even with correct struct layouts, wrappers must avoid assuming that all referenced memory is consumed synchronously by `io_uring_enter`.

The SQE union fields are operation-dependent. Misinterpreting `rw_flags`, `fsync_flags`, `poll_events`, `sync_range_flags`, or `msg_flags` can cause wrong validation for a specific opcode.

## Test and Build Signals

Build signals are straightforward: Linux targets including this header should compile and should be able to reference the setup, enter, and register constants.

Runtime signals should include basic `io_uring_setup`, mmap of SQ/CQ/SQE regions using the defined offsets, simple READV/WRITEV or NOP submissions, completion consumption, and registration/unregistration of files, buffers, and eventfd. Newer `io_uring` workloads are also useful as negative/coverage signals because unknown newer opcodes indicate where this ABI mirror is stale.
