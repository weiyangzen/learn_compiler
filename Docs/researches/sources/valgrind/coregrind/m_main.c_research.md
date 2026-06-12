# Research: sources/valgrind/coregrind/m_main.c

## Purpose
`m_main.c` is the stage-2 Valgrind core startup and shutdown driver. It parses Valgrind and tool options, creates the initial client image, initializes core subsystems in strict dependency order, hands execution to the scheduler, performs process-wide shutdown actions, and supplies platform-specific `_start` entry code for libc-free builds.

## Important APIs/Data Structures
- `usage_NORETURN()` prints core and tool usage, including dynamic options and debug options, then exits.
- `struct process_option_state` tracks early/main option parsing side effects such as help/version requests, log/XML sink choices, temporary fds, and whether verbosity-derived defaults were explicitly set.
- `process_option()`, `VG_(process_dynamic_option)`, `early_process_cmd_line_options()`, and `main_process_cmd_line_options()` implement staged command-line parsing for early-only, normal, and dynamic option modes.
- `setup_file_descriptors()` raises the soft fd limit when possible and reserves Valgrind-private descriptors above `VG_(fd_soft_limit)`.
- `VG_(interim_stack)` is the guarded temporary stack used before the scheduler switches the main thread to a managed Valgrind stack.
- `the_iicii` and `the_iifii` carry initial-image creation/finalization state between OS entry stubs, `VG_(ii_create_image)`, and `VG_(ii_finalise_image)`.
- `valgrind_main()` is the central startup routine that initializes core services, loads the client, initializes the selected tool, reports initial memory to tools, starts scheduling, and never returns in normal operation.
- `shutdown_actions_NORETURN()`, `tid_exit_code()`, and `final_tidyup()` implement final client cleanup, reports, tool finalization, gdbserver exit, and OS-level termination.
- Platform `_start_in_C_*()` functions decode kernel-provided argc/argv/envp, initialize image-info structs, record the original startup stack, and call `valgrind_main()`.
- `VG_(get_client_stack_max_size)`, `VG_(get_initial_client_SP)`, and FreeBSD `VG_(get_usrstack)` expose final image stack facts to other core code.

## Control Flow
Startup begins in an OS/architecture assembly `_start` stub that switches from the kernel stack to `VG_(interim_stack)` and calls `_start_in_C_linux`, `_start_in_C_darwin`, `_start_in_C_solaris`, or `_start_in_C_freebsd`. The C entry function extracts argc, argv, and envp, zeros `the_iicii` and `the_iifii`, records the original startup stack, performs any very early page-size or inner-Valgrind stack registration work, then enters `valgrind_main()`.

`valgrind_main()` first makes environment access possible, starts platform-specific Mach support on Darwin, pre-scans critical options, starts debug logging, validates the interim stack and original startup stack, and initializes address-space management and allocation. It then initializes debuginfo, resolves `VG_(libdir)`, records launcher and rlimit state, probes machine capabilities through `VG_(machine_get_hwcaps)`, records the startup working directory, splits argv into Valgrind and client parts, and performs early option processing.

If help was not requested, the initial client image is created with `VG_(ii_create_image)`. After fd setup and fake `/proc/<pid>/cmdline`, `/proc/<pid>/auxv`, or Solaris psinfo descriptors, the selected tool runs `VG_(tl_pre_clo_init)`. Help exits at this point if requested. Normal option processing then validates configuration, initializes output sinks, adds default suppressions, and sets dynamic option mode.

The main initialization tail prints the preamble, calls the tool's post-option init, initializes translation tables, redirects, inherited-fd tracking, syswrap on Solaris, and initial debuginfo. It changes trampoline helper ownership to client executable memory, emits XML running status if needed, initializes thread structures, lazily initializes Darwin dyld cache when needed, initializes the scheduler in two phases, notifies tools about initial memory and stack permissions, finalizes the image, starts signal handling, loads suppressions, registers the client stack, records the shutdown continuation pointer, and calls `VG_(main_thread_wrapper_NORETURN)(1)`.

When the scheduler reaches process termination, `shutdown_actions_NORETURN()` optionally runs `final_tidyup()` for normal exits, services final gdbserver stop points, marks the exiting thread empty, prints final status, file-descriptor summaries, tool finalization output, error lists/counts, stats, heap/profile data, flushes messages, exits gdbserver, then calls `VG_(client_exit)` or re-raises a fatal signal according to the scheduler return code.

## Dependencies
- Almost every core subsystem participates: command-line splitting, options, debug logging, address-space manager, allocator, debuginfo, init image, machine probing, tool interface, translation cache, redirection, scheduler, signals, stacks, syswrap, gdbserver, error manager, suppressions, and client state.
- `m_machine.c` supplies hardware capability detection and VEX architecture info before image creation.
- `VG_(ii_create_image)` and `VG_(ii_finalise_image)` consume `IICreateImageInfo`/`IIFinaliseImageInfo` and populate client stack, auxv, brk, executable, and freeres wrapper details.
- Tool callbacks are invoked through `VG_(tl_pre_clo_init)`, `VG_TDICT_CALL(tool_post_clo_init)`, `VG_TDICT_CALL(tool_fini)`, and `VG_TRACK(...)`.
- OS wrappers provide rlimit, fd, proc-file, signal, sysctl, temporary-file, unlink, and process-exit operations.
- Platform sections include raw assembly and replacement libc/compiler helper symbols for Linux, Darwin, Solaris, and FreeBSD libc-free linking.

## Integration Points
- This file is the integration spine for Valgrind startup: most core modules are initialized here in an explicitly documented prerequisite order.
- Tools observe and influence startup through pre/post command-line callbacks, `VG_(needs)`, usage text, dynamic option handling, memory-permission notifications, and finalization.
- LibVEX integration happens through default VEX control setup, option-driven `VG_(clo_vex_control)` changes, translation-cache initialization, and machine `VexArchInfo`.
- Client-observable emulation details include fake proc files, fd-limit virtualization, auxv/page-size handling, initial stack permissions, signal setup, and freeres calls at exit.
- Gdbserver integrates at startup/shutdown via options, stop-at events, final calls, and termination after output is flushed.
- Platform build/link integration is provided by `_start` symbols, ABI notes on FreeBSD, and local replacements for `memcpy`, `memmove`, `memset`, ARM EABI helpers, Darwin checked-memory helpers, and x86-Darwin 64-bit division routines.

## Risks
- Initialization order is fragile; comments repeatedly mark prerequisites, and moving machine probing, image creation, signal setup, translation cache, or tool callbacks can break startup.
- Option parsing is multi-pass; an option may be recognized early but intentionally ignored until the main pass, so mode flags and side effects must remain consistent.
- Help/version paths exit before full image or tool initialization, so new code on those paths must tolerate partially initialized globals.
- `final_tidyup()` rewrites guest registers and signal handlers to call freeres wrappers while the process is already exiting; architecture-specific calling convention mistakes can corrupt shutdown.
- File descriptor reservation and fake proc files must not leak client-visible Valgrind internals or collide with descriptors inherited from the launcher.
- Platform entry assembly is sensitive to stack alignment, ABI argument placement, page-size discovery, and symbol naming.
- The shutdown path holds the scheduler lock and intentionally avoids releasing it for process-exit cases, so blocking or reentrant operations in finalization are hazardous.

## Test/Build Signals
- A normal run should progress through debug-log milestones from stage-2 startup, address-space manager, machine capabilities, image creation, tool pre/post init, scheduler phase 1/2, signal startup, and thread 1 execution.
- `valgrind --version`, `--help`, `--help-debug`, and `--help-dyn-options` exercise early exits and staged option parsing.
- Builds should cover Linux, Darwin, Solaris, and FreeBSD entry sections plus supported architectures because much of this file is platform-specific assembly or compiler-runtime replacement code.
- Runtime tests should cover XML output, log/xml fd/file/socket routing, fd tracking, suppressions, gdbserver stop-at events, trace-children-related options, and dynamic option changes via `VG_(process_dynamic_option)`.
- Shutdown validation should check normal exit, process exit, fatal signal replication, nonzero `--error-exitcode`, leak/tool finalization output, freeres execution, and final stats/profile output.
- Assertion failures around interim stack plausibility, missing launcher env vars, unsupported CPU, image stack bounds, or initial-memory tool notifications are strong startup regression signals.
