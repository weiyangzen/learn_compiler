# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_api.c

## Purpose

`hl_api.c` implements the high-level ARC hostlink message packing API. It converts libc-style operations into typed packets sent through the low-level hostlink gateway.

## Important APIs and Data Structures

Important APIs are `_hl_message`, `_user_hostlink`, `_hl_pack_int`, `_hl_pack_ptr`, `_hl_pack_str`, `_hl_unpack_int`, `_hl_unpack_ptr`, `_hl_unpack_str`, and `_hl_get_ptr_len`. Internal data includes `struct _hl_user_info` and parameter type tags `PAT_INT` and `PAT_STRING`.

## Control Flow

`_hl_message_va` starts a payload with the syscall number, optionally adds vendor/opcode/format for user hostlink, packs arguments described by the format string until `:`, sends the packet, receives the reply, then unpacks return values described after `:`. Public variadic wrappers build the `va_list` and expose standard or user messages.

## Dependencies

It depends on `hl_gw.h` for payload buffers and send/receive, `hl_api.h` for syscall numbers, string functions, stdarg, and toolchain attributes from `hl_toolchain.h`.

## Integration Points

All `hl_*.c` syscall wrappers use this file to communicate with the simulator or debugger hostlink implementation.

## Risks

Format strings and variadic arguments must match exactly. Payload bounds are checked, but callers must provide large enough output buffers and respect 16-bit packed length limits.

## Test and Build Signals

Build signals are inclusion in `libhl.a`. Runtime signals include successful open/read/write/lseek/fstat/user packets and graceful NULL returns on malformed formats or oversized payloads.
