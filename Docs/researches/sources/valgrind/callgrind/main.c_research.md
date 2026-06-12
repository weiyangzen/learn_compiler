# Research: sources/valgrind/callgrind/main.c

## Purpose
`main.c` is Callgrind's Valgrind tool front end. It registers Callgrind with the core, instruments VEX IR superblocks, handles client requests and gdb-monitor commands, coordinates profiling dumps/zeroing, tracks branch and bus events, toggles instrumentation, wraps optional syscall-time accounting, and performs final statistics reporting.

## Important APIs/Data Structures
- Global state includes `CLG_(clo)`, `CLG_(stat)`, `CLG_(instrument_state)`, `CLG_(current_state)`, and `CLG_(min_line_size)`.
- `CLG_(init_statistics)()` initializes `Statistics` counters for calls, jumps, contexts, BBs, instructions, hash resizes, debug-info coverage, and LRU misses.
- `EventTag`, `Event`, and `ClgState` hold the per-superblock instrumentation queue and state while walking an `IRSB`.
- Event emitters include `addEvent_Ir()`, `addEvent_Dr()`, `addEvent_Dw()`, `addEvent_D_guarded()`, `addEvent_Bc()`, `addEvent_Bi()`, `addEvent_G()`, and `flushEvents()`.
- Runtime helpers `log_global_event()`, `log_cond_branch()`, and `log_ind_branch()` update event counters from instrumented code.
- `CLG_(collectBlockInfo)()` pre-scans a block for instruction and conditional-jump counts; `CLG_(instrument)()` is the main Valgrind instrumentation callback.
- Control and lifecycle APIs include `CLG_(handle_client_request)()`, `CLG_(zero_all_cost)()`, `CLG_(set_instrument_state)()`, `CLG_(fini)()`, `CLG_(post_clo_init)()`, and `CLG_(pre_clo_init)()`.

## Control Flow
Tool setup starts in `CLG_(pre_clo_init)()`, which names the tool, fixes VEX defaults required by Callgrind, registers basic tool callbacks, client-request handling, command-line handling, superblock discard handling, signal hooks, and client-code start tracking. After command-line parsing, `CLG_(post_clo_init)()` initializes dumps, cache simulation, event sets, statistics, cost storage, object/context/BB tables, thread state, and the initial instrumentation state.

When Valgrind translates guest code, `CLG_(instrument)()` copies VEX preamble statements, obtains or creates the `BB` for the first instruction address, emits a `setup_bbcc` helper call, then walks each IR statement. `IMark` creates an `InstrInfo` and instruction-read event; loads, stores, dirty memory helpers, CAS, and LLSC create data events; exits create conditional-branch events and update `current_state.jmps_passed`. The event queue is flushed before exits and at block end, where helpers are selected from `CLG_(cachesim)` or local branch/bus helper functions. At the end, BB jump metadata, cost offsets, instruction lengths, and inverted-branch corrections are finalized.

Runtime requests enter through `CLG_(handle_client_request)()`: dump, dump-at, zero, toggle collection, start/stop instrumentation, and gdb-monitor commands are mapped to dump/zero/toggle helpers. `CLG_(set_instrument_state)()` discards translations, unwinds all thread state, zeros current-state costs, and clears the simulator so newly translated code matches the requested instrumentation mode. Finalization calls `finish()`, drains cache-use state, unwinds threads, writes the final profile dump, and prints event/cache/branch summaries when verbosity requests it.

## Dependencies
This file depends on Callgrind internals declared through `callgrind.h` and `global.h`, including BB lookup, context/call-stack logic, cost/event-set helpers, dumps, options, thread switching, and cache-simulator dispatch. It uses Valgrind public tool APIs for thread state, gdbserver monitor commands, translation discard, client requests, syscall wrappers, signal tracking, VEX IR construction, and tool registration. Branch prediction helpers are compiled in through `cg_branchpred.c`.

## Integration Points
- Valgrind calls `CLG_(instrument)()` for every translated superblock and `clg_discard_superblock_info()` when translations are invalidated.
- Instrumented code calls `CLG_(setup_bbcc)` and the helper functions chosen by `flushEvents()`.
- `CLG_(cachesim)` from `sim.c` supplies cache helper addresses, cache event formatting, and simulator reset/finalization hooks.
- `threads.c` supplies `CLG_(run_thread)()`, signal entry/exit handling, and per-thread state used by instrumentation callbacks.
- Client programs use macros from `callgrind.h` to trigger requests handled here; `callgrind_control` uses gdb-monitor commands for dump, zero, status, and instrumentation switching.
- Optional syscall timing is integrated through Valgrind syscall wrappers and the `EG_SYS` event group.

## Risks
The instrumentation path relies on a precise ordering between VEX statements, event queue flushes, and jump metadata updates; flushing too late can miss side effects before exits, while flushing too early loses event merging and changes performance. Conditional-branch inversion correction is heuristic and assumes Callgrind's disabled block chasing/unrolling policy. Cache helper prototypes must stay aligned with `addEvent_D_guarded()` and `sim.c` helper definitions. Instrumentation toggling discards all translations and resets stacks/simulator state, so partial state preservation would risk inconsistent profiles. Syscall-time counters assume current BBCC state exists when post-syscall accounting runs.

## Test/Build Signals
Build success requires the Valgrind tool API, VEX IR APIs, `cg_branchpred.c`, and Callgrind globals to agree on structure layouts and helper prototypes. Runtime signals include successful Callgrind startup, valid `callgrind.out.*` dumps, stable client requests for dump/zero/toggle/start/stop, clean gdb-monitor `status` output, no assertion failures during CAS/LLSC/guarded memory instrumentation, correct branch/cache summaries, and no stale BB data after translation discard or instrumentation-state changes.
