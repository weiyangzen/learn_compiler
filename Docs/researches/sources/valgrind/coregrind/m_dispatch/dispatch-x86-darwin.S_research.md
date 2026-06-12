# Research: sources/valgrind/coregrind/m_dispatch/dispatch-x86-darwin.S

## Purpose

This file is the 32-bit x86 Darwin dispatch loop for Valgrind. It saves host integer state, normalizes x87/SSE state for generated code, jumps into translated code, and provides Darwin-assembled continuation labels for returns from generated code.

## Important APIs/Data Structures

- `VG_(disp_run_translations)(UWord* two_words, void* guest_state, Addr host_addr)` uses stack-passed i386 arguments.
- `%ebp` is the generated-code guest-state pointer.
- `%eax` and `%edx` hold the dispatch TRC and optional patch address.
- Continuations include slow/fast chain, xindir, xassisted, and evcheck-fail labels.
- `VG_(tt_fast)` is a four-way fast cache addressed via `FCS_g0/h0` through `FCS_g3/h3`.

## Control Flow

The preamble saves all general registers, initializes x87 control word to `0x027F`, initializes MXCSR to `0x1F80` if `VG_(machine_x86_have_mxcsr)` is true, clears the direction flag, places `guest_state` in `%ebp`, and jumps to `host_addr`.

The postamble checks that x87 and MXCSR invariants still hold, except for the x87 check under `ENABLE_INNER`, and converts violations to `VG_TRC_INVARIANT_FAILED`. It then writes `%eax/%edx` into `two_words`, restores registers, and returns. Chain continuations pop the generated return address, subtract seven bytes for the x86 call template, and return the slow or fast chain TRC. `xindir` reads `OFFSET_x86_EIP(%ebp)`, hashes it into the four-way cache, promotes way hits, and returns `VG_TRC_INNER_FASTMISS` on miss.

## Dependencies

- `pub_core_basics_asm.h`, `pub_core_dispatch_asm.h`, and `pub_core_transtab_asm.h`.
- `libvex_guest_offsets.h` for `OFFSET_x86_EIP`.
- `VG_(machine_x86_have_mxcsr)` for SSE control handling.
- Compilation is gated by `VGP_x86_darwin`.

## Integration Points

The file integrates with x86 Darwin generated translations through the `%ebp` guest-state convention and continuation labels. It also integrates with the C dispatcher through `two_words` and with the translation table through the shared `FastCacheSet` layout. Darwin-specific assembly spelling appears mainly in symbol visibility choices such as `.globl`.

## Risks

x87/MXCSR invariant checks can turn translated-code state leaks into `VG_TRC_INVARIANT_FAILED`; generated code must preserve the expected modes. Chain patch offsets depend on the exact `movl immediate; call *%edx` sequence. The cache lookup mutates way order and must remain synchronized with C definitions. Darwin assembler/linker symbol behavior can differ from ELF variants.

## Test/Build Signals

Build signals include successful Darwin i386 assembly and resolution of `VG_` symbols. Runtime signals include correct FPU/MXCSR initialization, no invariant failures in normal runs, correct indirect-branch hit/miss stats, and valid chain patch addresses.
