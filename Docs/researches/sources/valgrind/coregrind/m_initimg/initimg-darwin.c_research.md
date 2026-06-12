# Research: sources/valgrind/coregrind/m_initimg/initimg-darwin.c

## Purpose

`initimg-darwin.c` creates the initial client process image for Darwin targets. It loads the Mach-O client, builds the environment needed for Valgrind preload libraries and Darwin dyld behavior, constructs the Darwin-specific initial stack including Apple parameters, records special system memory for tools, and initializes thread 1's VEX guest state before entering the client.

## Important APIs/data structures

- `load_client(ExeInfo *info, Addr *client_ip)` resolves `VG_(args_the_exename)`, calls `VG_(do_exec)`, and returns the initial client instruction pointer.
- `setup_client_env(origenv, toolname)` builds a modified environment with `DYLD_INSERT_LIBRARIES`, `DYLD_SHARED_REGION`, optional `PTHREAD_PTR_MUNGE_TOKEN`, and `VYLD_` to `DYLD_` restoration.
- `copy_str()` copies strings into the client stack string table.
- `setup_client_stack(init_sp, envp, info, clstack_end, clstack_max_size, vex_archinfo)` constructs the Darwin stack containing an optional Mach header pointer, `argc`, `argv`, `envp`, executable-path Apple entries, and arm64 `arm64e_abi=all` when needed.
- `VG_(mach_record_system_memory)()` reports Darwin commpage ranges to tools through `VG_TRACK(new_mem_startup, ...)`.
- `VG_(ii_create_image)(iicii, vex_archinfo)` is the top-level image creation entry point.
- `VG_(ii_finalise_image)(iifii)` initializes the root thread's guest registers and shadow state for Darwin x86 or amd64 builds.

## Control flow

Image creation first checks that a client executable was supplied, loads it through `load_client`, optionally prints environment diagnostics under `DEBUG_ENV_APPLE`, and prepares the environment. Unlike Linux-style stack placement, Darwin takes stack bounds from the loaded executable info, then `setup_client_stack` computes string, pointer, and Apple-argument space, aligns the result, records `VG_(clstk_start_base)` and `VG_(clstk_end)`, maps the stack, copies strings, and publishes `VG_(client_argc)`, `VG_(client_argv)`, and `VG_(client_envp)`. After stack creation, the file records system memory metadata and frees interpreter strings.

Finalisation selects the architecture branch, initializes the matching VEX guest state, clears shadow register sets, assigns the initial stack and instruction pointers, and marks registers as defined for tools through `VG_TRACK(post_reg_write, ...)`.

## Dependencies

The file is compiled only under `VGO_darwin`. It depends on core services for executable loading, path lookup, address-space management, malloc/free, libc helpers, options, tool tracking, client state, thread state, and Mach/Darwin constants. Its behavior is heavily conditioned by `DARWIN_VERS`, `SDK_VERS`, `VGA_*`, and `VGP_*` macros.

## Integration points

The module plugs into the common `pub_core_initimg.h` interface through `VG_(ii_create_image)` and `VG_(ii_finalise_image)`. It integrates with the UME loader through `ExeInfo`, with dyld through environment variables and Apple stack entries, with Valgrind preload libraries through `DYLD_INSERT_LIBRARIES`, with stack-change handling through `VG_(clstk_start_base)` and `VG_(clstk_end)`, and with tools through startup memory and register-definedness tracking.

## Risks

Darwin startup ABI details are fragile: dyld environment restrictions, shared cache behavior, Apple parameter layout, `PTHREAD_PTR_MUNGE_TOKEN`, executable path spelling, and arm64e handling can vary by OS and SDK version. Stack alignment and pointer ordering must match what dyld/libSystem expects. The commpage ranges are hardcoded per architecture. The file comments note incomplete handling of all registers from Mach-O thread load commands, so startup state may be narrower than native exec state.

## Test/build signals

Build signals are Darwin-only compilation across x86, amd64, and arm64 macro combinations and version-gated environment branches. Runtime signals include successful preload of Valgrind core/tool dylibs, correct client `argc`/`argv`/`envp`, dyld startup without shared-cache failures, valid executable path Apple entries, tool-visible commpage memory, and a client starting at the expected IP/SP with defined startup registers.
