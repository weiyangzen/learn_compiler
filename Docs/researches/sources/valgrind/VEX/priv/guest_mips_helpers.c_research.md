# Research: sources/valgrind/VEX/priv/guest_mips_helpers.c

## Purpose

This file implements MIPS guest helper support for VEX. It initialises MIPS32/MIPS64 guest state, describes guest-state layout and precise-memory-exception requirements, provides placeholder helper specialisation hooks, and implements dirty helpers for hardware register reads plus FPU/MSA status-register calculation.

## Important APIs/Data Structures

- `LibVEX_GuestMIPS32_initialise` and `LibVEX_GuestMIPS64_initialise` initialise public guest-state structs with zeroed general state, default NaN-like FPU register values, pseudo-registers, LL/SC state, and architecture-specific control fields.
- `guest_mips32_spechelper` and `guest_mips64_spechelper` currently return `NULL`, meaning no optimiser specialisation is provided.
- `guest_mips32_state_requires_precise_mem_exns` and `guest_mips64_state_requires_precise_mem_exns` require precise updates for SP, PC, and FP, with special handling for `VexRegUpdSpAtMemAccess`.
- `mips32Guest_layout` and `mips64Guest_layout` describe total guest-state size, SP/FP/IP offsets and sizes, and always-defined state regions for tools such as Memcheck.
- `mips_dirtyhelper_rdhwr` reads selected MIPS hardware registers on MIPS hosts.
- `mips_dirtyhelper_calculate_FCSR_fp32`, `mips_dirtyhelper_calculate_FCSR_fp64`, `mips_dirtyhelper_calculate_MSACSR`, and `mips_dirtyhelper_get_MSAIR` use inline assembly on supported MIPS builds to execute representative hardware operations and return updated status registers.

## Control Flow

Initialisation is straight-line assignment over every relevant field in `VexGuestMIPS32State` or `VexGuestMIPS64State`. MIPS64 differs in 64-bit register sizing, default `guest_CP0_status = MIPS_CP0_STATUS_FR`, and MSA control initialisation.

Precise-exception checks compute byte ranges for stack pointer, program counter, and frame pointer, then return `True` if the queried guest-state range overlaps any required field. If only stack-pointer-at-memory-access updates are requested and there is no SP overlap, they return `False` early.

The FCSR/MSACSR helpers are mostly switch dispatchers from enum values to inline assembly macros. Each macro saves the current hardware status register, installs the guest status register, moves guest operands into hardware FPU/MSA registers, executes the requested instruction, reads the resulting status, restores the original status, and returns it. On non-MIPS or unsupported compiler/ISA builds, these helpers compile to return zero.

## Dependencies

The file includes public MIPS guest-state headers (`libvex_guest_mips32.h`, `libvex_guest_mips64.h`), core VEX IR/basic headers, `main_util.h`, `main_globals.h`, the generic block-to-IR header, and `guest_mips_defs.h`. It depends heavily on target compiler macros such as `__mips__`, `_MIPSEL`, `_MIPSEB`, `__mips_isa_rev`, `VGA_mips32`, and compiler version checks for MSA support.

## Integration Points

LibVEX clients use the initialisation functions to seed guest states. VEX optimiser/layout code consumes `mips32Guest_layout`, `mips64Guest_layout`, and precise-exception callbacks. MIPS instruction translation emits dirty calls to the RDHWR, FCSR, MSACSR, and MSAIR helpers using enum values declared in `guest_mips_defs.h`. Memcheck and other tools use `alwaysDefd` layout fields to decide which guest-state bytes are considered defined.

## Risks

- Many dirty helpers return zero on non-MIPS hosts or unsupported compiler/ISA configurations, so tests on non-native hosts may not validate real FCSR/MSA semantics.
- Inline assembly clobber lists, fixed registers, and `.set` modes must remain correct for each MIPS ABI and ISA revision.
- The FCSR helpers contain TODO comments noting incomplete instruction coverage; an unhandled enum case asserts on supported MIPS builds.
- MIPS32 endian-specific extraction of floating registers is delicate and can produce wrong status calculations if register layout assumptions change.
- Guest layout `alwaysDefd` lists are tool-visible; missing fields can create false undefined-value reports, while extra fields can hide real undefined data.

## Test/Build Signals

Build on MIPS32/MIPS64, little-endian and big-endian where possible, to validate inline assembly and conditional compilation. Runtime tests should cover guest-state initialisation defaults, SP/FP/IP precise-exception queries, Memcheck definedness expectations for `alwaysDefd` fields, `RDHWR` helper cases, FCSR updates for every implemented `flt_op`, and MSACSR/MSAIR helpers on MSA-capable hardware or emulation.
