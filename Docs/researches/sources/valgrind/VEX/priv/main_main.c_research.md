# Research: sources/valgrind/VEX/priv/main_main.c

## Purpose
`main_main.c` is the main private implementation of the LibVEX public translation API. It initializes VEX, performs front-end guest decoding into IR, runs optimization/instrumentation hooks, selects a host back end, performs register allocation and machine-code emission, and exposes patching/chaining utilities and architecture metadata helpers.

## Important APIs/Data Structures
- Public entrypoints include `LibVEX_default_VexControl`, `LibVEX_set_VexControl`, `LibVEX_Init`, `LibVEX_FrontEnd`, `LibVEX_Translate`, `LibVEX_Chain`, `LibVEX_UnChain`, `LibVEX_evCheckSzB`, `LibVEX_PatchProfInc`, `LibVEX_EmNote_string`, `LibVEX_ppVexArch`, `LibVEX_ppVexEndness`, `LibVEX_ppVexHwCaps`, `LibVEX_default_VexArchInfo`, and `LibVEX_default_VexAbiInfo`.
- Architecture-selection macros such as `X86FN`, `AMD64FN`, `S390FN`, and `MIPS32FN` either expose architecture symbols or collapse to `NULL`/`vassert(0)` depending on compile target or `VEXMULTIARCH`.
- `s390_host_hwcaps` is a temporary global handoff for S390 host codegen.
- `VexTranslateArgs`, `VexTranslateResult`, `IRSB`, `VexRegisterUpdates`, `VexGuestLayout`, `HInstrArray`, and `RegAllocControl` are the main data structures moving through the pipeline.

## Control Flow
`LibVEX_Init` installs callbacks, validates control ranges and host type assumptions, records `vex_control`, marks initialization done, and enters temporary allocation mode. `LibVEX_FrontEnd` clears temporary allocation, selects guest decoder/layout/special-helper functions by `arch_guest`, validates hardware capabilities, invokes `bb_to_IR`, sanity-checks IR, runs pre-instrument optimization, invokes optional `instrument1`/`instrument2`, then runs post-instrument cleanup. `LibVEX_Translate` calls the front end and then `libvex_BackEnd`.

The static back end selects guest precise-memory-exception metadata and host codegen hooks by architecture, validates host hardware capabilities, tree-builds IR, optionally calls `finaltidy`, performs instruction selection, register allocation version 2 or 3, emits instructions into `host_bytes`, handles output-full status, records profiling-increment offsets, clears temporary allocation, and sets `res->status`. Chain/un-chain/profile patch APIs dispatch directly to host-specific patchers.

## Dependencies
The file includes all public guest-state headers, private global/util headers, IR optimizer declarations, generic register allocation support, host architecture definition headers, guest decoder headers, and SIMD helper headers. It depends on architecture-specific decoder, selector, emitter, register allocation, chaining, and patching symbols being available according to compile-time architecture macros.

## Integration Points
This file is the integration hub between LibVEX clients and VEX internals. Clients provide `VexTranslateArgs` callbacks for byte access, self-checking, instrumentation, and dispatch addresses. Guest front ends integrate via `disInstr_*`, guest layouts, and special helpers. Host back ends integrate via `iselSB_*`, `emit_*Instr`, register universe, spill/reload/move helpers, and chain/patch routines. `multiarch_main_main.c` reincludes this file with `VEXMULTIARCH` to make every architecture dispatch arm callable.

## Risks
The dispatch tables are maintained manually; adding an architecture or capability requires synchronized changes across front end, back end, chaining, patching, pretty-printing, and hwcap validation. The front end can return `NULL` on access failure, but `LibVEX_Translate` passes the result directly to `libvex_BackEnd`, so callers must expect this code path only when the front end produced an IR block. Global `vex_traceflags`, `s390_host_hwcaps`, and allocator state are not thread-local. Hardware capability validation is conservative and fatal on unsupported combinations.

## Test/Build Signals
Important build signals are successful single-arch and `VEXMULTIARCH` compilation, with no unresolved architecture symbols for the selected mode. Runtime signals include `LibVEX_Init` assertion coverage, successful translations for each supported guest/host pair, correct `VexTransOutputFull` behavior when the output buffer is too small, correct trace output for all trace bits, and architecture-specific chain/un-chain/profile patch tests.
