# Research: sources/rust/library/std/src/os/fortanix_sgx/arch.rs

## Purpose

`sources/rust/library/std/src/os/fortanix_sgx/arch.rs` exposes SGX architectural instructions through aligned wrapper types and safe-ish result surfaces.

## Important APIs and Data Structures

- Public structs: `Align16`, `Align128`, `Align512`.
- Key methods/functions: `egetkey(request: &Align512<[u8; 512]>) -> Result<Align16<[u8`, `ereport(targetinfo: &Align512<[u8; 512]>, reportdata: &Align128<[u8; 64]>,) -> Align512<[u8`.
- Unstable gates appear in this file: `unstable(feature = "sgx_platform", issue = "56975")`.

## Control Flow

- `Align16`, `Align128`, and `Align512` encode required alignment for SGX request/report buffers.
- `egetkey` and `ereport` delegate to enclave intrinsics and return status/results using SGX ABI conventions.

## Dependencies

- Direct imports/re-exports include `use core::arch::asm`, `use crate::mem::MaybeUninit`.

## Integration Points

- Integrated through the target-specific `std::os` namespace and the surrounding standard-library module tree.
- Depends on shared `crate::sys` or platform ABI modules when the file exposes behavior rather than only declarations.

## Risks

- Alignment guarantees are part of the hardware ABI; relaxing them can fault or corrupt SGX instruction behavior.
- Instruction wrappers must preserve error code semantics and avoid exposing uninitialized report/key buffers.

## Test and Build Signals

- Build signals are Fortanix SGX target compilation and intrinsic availability.
- Runtime signals require enclave execution that can call `EGETKEY`/`EREPORT` and validate status codes and output alignment.
