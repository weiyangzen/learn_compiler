# Research: sources/valgrind/coregrind/m_initimg/initimg-solaris.c

## Purpose

`initimg-solaris.c` creates the initial client process image for Solaris and illumos targets. It loads the client, prepares preload environment state, constructs a Solaris-specific initial stack and auxiliary vector, handles direct runtime-linker execution, records initial thread-pointer data, and initializes the first thread's VEX guest state.

## Important APIs/data structures

- `load_client(ExeInfo *info, HChar *out_exe_name, SizeT out_exe_name_size)` resolves and loads the executable, stores the resolved name, updates `VG_(resolved_exename)`, and initializes brk state.
- `setup_client_env(origenv, toolname)` injects `LD_PRELOAD` with Valgrind core/tool preload objects.
- `copy_str()` copies stack strings.
- `find_original_auxv(init_sp)` and `copy_auxv_entry()` are enabled when original Solaris sysstat auxv entries may need to be preserved.
- `setup_client_stack(init_sp, orig_envp, info, clstack_end, clstack_max_size, resolved_exe_name)` builds `argc`, `argv`, `envp`, and a Solaris auxv from scratch.
- `VG_(ii_create_image)(iicii, vex_archinfo)` coordinates load, environment, stack, and data segment creation.
- `VG_(ii_finalise_image)(iifii)` initializes x86 or amd64 guest state and installs initial thread-pointer state.

## Control flow

Creation validates the executable, loads it, captures initial IP, TOC, and thread pointer, and prepares the environment. It chooses the main stack size from the stack rlimit, clamped to at least 1 MiB and normally at most 16 MiB unless `--main-stacksize` overrides it. `setup_client_stack` computes space for interpreter arguments, client arguments, environment strings, platform and execname strings, and Solaris auxv entries; maps the stack; copies strings; and emits auxv entries such as `AT_SUN_PLATFORM`, `AT_SUN_EXECNAME`, `AT_PHDR`, `AT_BASE`, `AT_ENTRY`, `AT_FLAGS`, `AT_PAGESZ`, `AT_SUN_AUXFLAGS`, `AT_SUN_HWCAP`, optional `AT_SUN_HWCAP2`, and optional sysstat addresses.

If the runtime linker itself is being executed, brk setup is deferred because ld.so.1 uses a temporary stack while loading the target executable. Otherwise, `VG_(setup_client_dataseg)()` creates the initial data segment. Finalisation initializes VEX state, sets IP/SP, sets x86 segment or amd64 FS thread-pointer state, and marks startup registers as defined.

## Dependencies

The file is compiled only under `VGO_solaris`. It depends on Valgrind core basics, Solaris `vki` constants, debug logging, libc helpers, assertions, file/proc printing, xarrays, client state, address-space management, malloc/free, UME loading, options, syswrap, tool tracking, thread state, path scanning, and the common init-image interface.

## Integration points

The module implements the common init-image entry points for Solaris. It feeds `VG_(resolved_exename)`, client argument/environment globals, initial SP/IP/TOC/TP values, brk setup, and VEX guest state. It integrates with Solaris libc/runtime-linker startup through its handcrafted auxv and with syswrap through deferred brk setup when `info.ldsoexec` is true.

## Risks

Solaris auxv creation is intentionally custom because static Valgrind startup may not receive a useful kernel-created auxv. Missing or incorrect `AT_SUN_*` entries can break libc feature detection, platform selection, or sysstat access. HWCAP synthesis from `vex_archinfo` must accurately reflect supported x86/amd64 features. Direct ld.so.1 execution has special brk timing constraints. Initial thread-pointer handling differs by architecture and must stay synchronized with syswrap thread setup.

## Test/build signals

Build signals are Solaris x86 and amd64 compilation, including optional sysstat auxv branches. Runtime signals include successful client startup with correct `LD_PRELOAD`, valid `AT_SUN_PLATFORM` and `AT_SUN_EXECNAME`, correct HWCAP values for instruction selection, safe behavior when executing ld.so.1 directly, functioning initial TLS/thread pointer, and clean failure messages if required auxv entries cannot be located.
