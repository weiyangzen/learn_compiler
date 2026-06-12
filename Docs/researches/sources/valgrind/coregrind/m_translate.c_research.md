# Research: sources/valgrind/coregrind/m_translate.c

## Purpose

`m_translate.c` is Valgrind coregrind's interface to `LibVEX_Translate`. It decides whether a guest address may be translated, applies function redirection, configures VEX guest/host ABI details, installs tool and optional gdbserver instrumentation callbacks, adds a second stack-pointer update pass when tools request stack events, records translation statistics, and inserts generated host code into the normal or no-redirection translation tables.

## Important APIs/Data Structures

- `VG_(translate)(ThreadId tid, Addr nraddr, Bool debugging_translation, Int debugging_verbosity, ULong bbs_done, Bool allow_redirection)` is the main translation entry point.
- `VG_(print_translation_stats)(void)` reports guest instruction, trace-chasing, stack-update, and register-update statistics.
- `SP_Alias`, `SP_aliases[N_ALIASES]`, and `next_SP_alias_slot` implement a small circular alias tracker for stack-pointer deltas in the second instrumentation pass.
- `vg_SP_update_pass(...)` is VEX's second instrumentation pass used to insert tool stack-new/die callbacks around detected SP updates.
- `needs_self_check(...)` returns the self-modifying-code check bitset for VEX guest extents and can adjust precise-exception register update policy for file-backed code.
- `chase_into_ok(...)` tells VEX whether basic-block chasing into another guest address is allowed.
- PPC/TOC helpers such as `gen_PUSH`, `gen_POP`, `mk_preamble__ppctoc_magic_return_stub`, `mk_preamble__set_NRADDR_to_zero`, and `mk_preamble__set_NRADDR_to_nraddr` generate IR preambles for redirection and wrapped-function return handling.
- `tmpbuf[N_TMPBUF]` is the fixed host-code buffer populated by VEX before insertion into translation tables.

## Control Flow

`VG_(translate)` lazily initializes LibVEX, resolves redirection with `VG_(redir_do_lookup)` when allowed, and classifies the translation as normal, wrapper redirection, replacement redirection, or no-redirection. It logs redirection and trace information when requested, tracks a one-byte translator read for tools, and rejects translation from non-executable/non-readable-invalid segments by synthesizing permission or mapping faults.

For valid addresses, it selects an optional preamble: replacement translations clear `guest_NRADDR`, wrapper translations set it to the original address, and PPC64 magic-return-stub translations generate a whole block that restores hidden redirect-stack state and branches to LR. It gathers architecture details from `VG_(machine_get_VexArchInfo)`, fills `VexAbiInfo` with platform-specific redzone, TLS, PPC, MIPS, ARM64, RISC-V, and fallback-LLSC settings, then builds `VexTranslateArgs`. The primary instrumentation callback is either the tool's `tool_instrument` callback or a wrapper that also applies gdbserver instrumentation. The secondary instrumentation callback is `vg_SP_update_pass` only if `m_tooliface.c` computed that stack tracking is needed.

After `LibVEX_Translate` returns, the function updates statistics, marks source segments as containing translations, and either discards the result for debugging translations, adds it to the normal translation table, or adds it to the unredirected translation table for no-redirection translations.

## Dependencies

This file depends on VEX IR and translation APIs, address-space management, machine/ABI information, options, assertions and printing, debug info, redirection, signals, stacks, tool interface state, translation table insertion, dispatch continuation points, thread state, trampoline symbols, execontext/origin support, gdbserver instrumentation, and PPC emulation warnings. It reads global command-line settings such as SMC checking, trace flags, vgdb mode, profiling, precise-exception policy, and simulation hints.

## Integration Points

The translator is the meeting point between core execution and tool instrumentation. Tools provide `VG_(tdict).tool_instrument`, optional final tidy passes, and stack tracking callbacks through `m_tooliface.c`. Redirection metadata from `m_redir.c` determines whether a guest address maps to a wrapper or replacement. Address-space metadata determines executability and self-check policy. Signal synthesis reports invalid instruction fetches. Translation tables receive finished code through `VG_(add_to_transtab)` or `VG_(add_to_unredir_transtab)`. Dispatch continuation pointers embedded in VEX output connect translated code back to the core dispatcher.

## Risks

Translation policy is highly cross-cutting. Incorrect segment checks can either execute invalid code or reject valid code. Redirection preambles must preserve ABI-visible registers, especially `guest_NRADDR`, MIPS `t9`, and PPC64 TOC/LR state. The SP-update pass relies on recognizing VEX IR patterns for `GET(SP)`, constant arithmetic, aliases, and `PUT(SP)`; missed patterns fall back to generic helpers, but wrong recognition could corrupt stack-event reporting. The self-check policy balances performance against self-modifying-code correctness and must stay consistent with address-space permission changes. `tmpbuf` has a fixed capacity and depends on VEX respecting `host_bytes_size`.

## Test/Build Signals

Build coverage should include platforms with unique ABI branches: amd64 Linux/FreeBSD/Darwin/Solaris, PPC64 big/little endian, MIPS/nanomips, ARM64, RISC-V, and s390x. Runtime signals include successful basic-block translation into the normal table, no-redirection translations for explicit unredirected execution, correct synthesized faults for non-executable or unmapped addresses, redirection logs for wrappers/replacements, and stable execution under `--smc-check` modes. Tool-focused tests should register stack tracking callbacks and verify fast known-size and generic unknown SP-update paths. Debugging translation should produce trace output without adding code to translation tables.
