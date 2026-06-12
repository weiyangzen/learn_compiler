# Research: sources/rust/library/std/src/sys/time/uefi.rs

## Purpose
This file implements UEFI time support. Wall-clock time is converted to and from UEFI `Time`, and monotonic `Instant` is obtained from the timestamp protocol or CPU timestamp fallback.

## Important APIs/Data Structures
`Instant(Duration)` and `SystemTime(Duration)` wrap durations. `UNIX_EPOCH`, `MAX_UEFI_TIME`, `SystemTime::MAX`, and `SystemTime::MIN` encode UEFI representable limits. `SystemTime` provides `from_uefi`, `to_uefi`, and `to_uefi_loose`. The nested `instant_internal` module handles timestamp protocol discovery and RDTSC fallback.

## Control Flow
`Instant::now()` tries UEFI timestamp protocol, then platform-specific RDTSC, then panics. Timestamp protocol lookup caches the last valid handle atomically. `SystemTime::now()` reads PAL system time and validates conversion. Checked add/sub ensures values remain representable in UEFI.

## Dependencies
It depends on `crate::sys::pal::system_time`, `r_efi`, UEFI helper APIs for protocol and handle lookup, `mul_div_u64`, atomics, `MaybeUninit`, and architecture intrinsics for x86/x86_64 RDTSC.

## Integration Points
`sys/time/mod.rs` selects this for `target_os = "uefi"`. Higher-level std time APIs use these types, and UEFI platform code can convert `SystemTime` back to firmware `Time`.

## Risks
`Instant::now()` can panic if no timestamp source is available. RDTSC fallback depends on CPUID leaf 0x15 reporting a usable frequency. Timezone conversion must respect UEFI representable bounds and unspecified timezone handling.

## Test/Build Signals
Builds for UEFI architectures validate cfg paths. Runtime tests need firmware timestamp protocol or CPUID support to exercise `Instant::now`; conversion helpers are good candidates for unit coverage.
