# Research: sources/valgrind/memcheck/mc_machine.c

## Purpose

`mc_machine.c` provides machine-specific support for Memcheck origin tracking. Its main job is to map guest-state accesses produced by VEX IR to equivalent offsets in Memcheck's second shadow guest-state area, where 32-bit origin tags are stored.

The file handles two forms of guest-state access: fixed-offset `Get`/`Put` accesses through `MC_(get_otrack_shadow_offset)` and indexed guest-state-array `GetI`/`PutI` accesses through `MC_(get_otrack_reg_array_equiv_int_type)`. The implementation is selected at compile time for each supported guest architecture.

## Important APIs and Data Structures

- `MC_(get_otrack_shadow_offset)(Int offset, Int szB)`: exported wrapper for fixed guest-state offsets. It delegates to the architecture-specific worker, then verifies that any tracked origin offset is 4-byte aligned and fits within `VexGuestArchState`.
- `get_otrack_shadow_offset_wrk(Int offset, Int szB)`: preprocessor-selected mapping table for the active guest architecture. It returns a shadow offset or `-1` for guest-state fields that should not be origin-tracked.
- `MC_(get_otrack_reg_array_equiv_int_type)(IRRegArray* arr)`: maps indexed guest register arrays to the integer type used for origin tracking, or returns `Ity_INVALID` for arrays intentionally not tracked.
- `host_is_big_endian` and `host_is_little_endian`: small runtime assertions used by architecture cases where byte offsets depend on host endianness.
- `MC_SIZEOF_GUEST_STATE`: wrapper around `sizeof(VexGuestArchState)` used to check returned origin offsets.
- Architecture-local `GOF(field)` and `SZB(field)` macros: short hands for guest-state field offsets and sizes inside each selected architecture block.

The important external data structures visible in this file are `VexGuest*State` structures for each architecture, `VexGuestArchState`, and `IRRegArray`.

## Control Flow

For fixed-offset accesses, callers enter `MC_(get_otrack_shadow_offset)`. The wrapper calls `get_otrack_shadow_offset_wrk`, accepts `-1` as an untracked result, and otherwise asserts origin-tag placement constraints. All substantive logic is in the worker.

`get_otrack_shadow_offset_wrk` is one large `#if/#elif` dispatch over guest architecture macros. Each architecture block checks `offset` and `szB` against known guest-state fields. General-purpose registers and relevant floating/vector registers usually map to their own base field offset. Administrative or derived fields such as program counters, rounding modes, syscall markers, emulation notes, condition-code operation selectors, and redirection metadata often return `-1`.

Some architectures do extra normalization:

- ppc64 and ppc32 account for endian-sensitive 32-bit subaccesses to 64-bit GPRs, VSRs, CR/XER byte fields packed into spare VSR-origin slots, and ppc64 ACC register files.
- amd64 and x86 track low-width subaccesses to GPRs and give high-byte registers `%AH`, `%BH`, `%CH`, and `%DH` independent origin slots by reusing otherwise untracked guest-state fields.
- s390x maps any byte subaccess within a GPR or vector register to the full aligned register-origin slot, reflecting whole-register tracking granularity.
- ARM and ARM64 map core integer registers and SIMD/floating-point registers while excluding PC and several control/status fields.
- MIPS32, nanoMIPS, MIPS64, and RISCV64 map integer, floating, DSP/vector, and load-linked/store-conditional fields according to each guest-state layout, with architecture-specific untracked slots.

If an architecture block sees an unexpected access shape, it prints a diagnostic identifying the architecture, offset, and size, then asserts. That makes unknown guest-state accesses fail loudly during development instead of silently losing origin information.

For indexed register arrays, callers enter `MC_(get_otrack_reg_array_equiv_int_type)`. This function again dispatches by architecture. Only a few arrays are handled as valid indexed accesses: ppc32/ppc64 redirection stacks map to `Ity_I32` or `Ity_I64`, and x86/amd64 FP register arrays map to `Ity_I64` while FP tag arrays return `Ity_INVALID`. Most other architecture cases assert if called, documenting that they should not use indexed guest-state access for origin-tracked arrays in the current VEX lowering.

## Dependencies

This file depends on Valgrind public tool headers for basics, assertions, printing, the tool interface, guest-state declarations, pool allocation, and hash tables. It depends on `mc_include.h` for Memcheck exported names and integration with the rest of the tool.

The architecture mapping depends directly on VEX guest-state struct field names and sizes. Any change in `VexGuest*State` layout, supported register set, vector extension, or VEX access pattern can require a corresponding change here. The file also relies on compile-time `VGA_*` guest architecture macros and endian macros selecting exactly one architecture block.

## Integration Points

- Memcheck instrumentation calls `MC_(get_otrack_shadow_offset)` when translating fixed-offset guest-state reads and writes that need origin propagation.
- Memcheck instrumentation calls `MC_(get_otrack_reg_array_equiv_int_type)` for indexed guest-state arrays so origin tracking can use an integer shadow representation matching each array element.
- The returned offsets are into the second shadow guest-state area used by Memcheck origin tags, so they must be consistent with the shadow-state layout used by the instrumentation and runtime helper code.
- The fixed-offset and array-access functions must agree. The file comments call out cases such as x86/amd64 FP register stacks, where direct and indexed views of the same guest-state section must either both be tracked or both be untracked.
- Architecture porting integrates here: adding a new `VGA_*` target or new guest-state field access requires updating these mapping tables or the build fails through the final `#error`.

## Risks

- The mapping is manually synchronized with VEX guest-state layouts. A renamed, resized, reordered, or newly accessed field can cause assertion failures or incorrect origin propagation.
- Returning `-1` for a field suppresses origin tracking. If a field later carries data values rather than control/admin metadata, uninitialized-origin diagnostics may become incomplete.
- Incorrect subregister handling is high risk on x86/amd64 because byte and partial-register accesses can otherwise alias the wrong origin tag.
- Endianness-sensitive offsets on ppc64 and ppc32 are easy to break if host/guest assumptions change.
- Vector and floating-point register mappings collapse subaccesses to a register-level origin slot in many cases. This is deliberate but can reduce precision.
- Several `MC_(get_otrack_reg_array_equiv_int_type)` architecture paths assert on any call. If VEX starts producing `GetI`/`PutI` for those targets, origin tracking will fail until the array mapping is implemented.
- Diagnostic paths call `VG_(printf)` before `tl_assert(0)`, so unexpected access cases are development-time failures rather than recoverable runtime behavior.

## Test and Build Signals

Build signals include successful compilation for every supported `VGA_*` architecture and no hit of the final "not implemented" preprocessor error. The wrapper assertions require tracked offsets to be 4-byte aligned and within `VexGuestArchState`, catching many malformed table entries.

Runtime and regression signals should exercise origin tracking on each architecture's GPRs, partial GPR accesses, floating/vector registers, condition-code dependencies, ignored control fields, and indexed FP/register-array accesses where supported. x86 and amd64 need specific coverage for high-byte registers. ppc targets need endian and VSR/CR/XER coverage. Any new VEX guest-state access that reaches the diagnostic/assert paths is a direct signal that this file's mapping table is stale.
