# Research: sources/newlib-cygwin/winsup/cygwin/exceptions.cc

## Purpose

`exceptions.cc` bridges Windows structured exceptions, console control events, and Cygwin's POSIX signal model. It initializes debugger/dumper commands, produces stack dumps, maps NT exception codes to POSIX `siginfo_t`, delivers signals by manipulating thread contexts and TLS signal stacks, implements legacy signal APIs, and provides `ucontext_t` context switching support.

## Important APIs/Data Structures

- Initialization APIs: `init_console_handler`, `error_start_init`, and `dumper_init`.
- Stack dump APIs and helpers: `cygwin_exception::open_stackdumpfile`, `dump_exception`, `dumpstack`, `cygwin_stackdump`, `stack_info`, and `prettyprint_va`.
- Exception handlers: `exception::myfault`, `myfault_altstack_handler`, and `exception::handle`.
- Signal delivery types: `_cygtls`, `sigpacket`, `siginfo_t`, `struct sigaction`, `global_sigs`, `_main_tls`, and threadlist entries.
- Signal APIs: `handle_sigsuspend`, `set_process_mask`, `sighold`, `sigrelse`, `sigset`, `sigignore`, `set_process_mask_delta`, and `set_signal_mask`.
- Fatal/exit paths: `signal_exit`, `api_fatal_debug`, debugger/dumper command execution.
- Context APIs: `setcontext`, `getcontext`, `swapcontext`, and `makecontext`.

## Control Flow

Startup registers or disables the Windows console control handler and prepares debugger/dumper command lines. `error_start_init` builds a command with the current program name; `dumper_init` locates `dumper.exe` beside `cygwin1.dll`.

When a hardware/software exception reaches `exception::handle`, it ignores unwinding and exit-state cases, translates recognized NT exception codes to POSIX signals and `si_code`, handles mmap no-reserve and stack overflow special cases, optionally starts a debugger, builds a `cygwin_exception`, sets `si_addr`, and self-sends the signal through `sig_send`. Stack overflows get a second default SIGSEGV if the user handler returns.

Stack dumping opens `<program>.stackdump` in the Cygwin cwd, prints exception registers for x86_64 or AArch64, walks frames using Windows unwind metadata and Cygwin signal-stack knowledge, and lists loaded modules. Large core limits may invoke `dumper.exe`; otherwise the stackdump path is used.

Signal processing starts in `sigpacket::process`. It chooses a target thread/TLS, handles `SIGCONT`, stopped-process state, `sigwait`, ignored/default dispositions, stop signals, and terminating signals. It then calls `setup_handler`, which may interrupt the target immediately by suspending the thread, reading its context, and changing its instruction pointer to enter Cygwin's delayed signal machinery.

`_cygtls::call_signal_handler` runs pending handlers, computes masks, builds `ucontext_t` for `SA_SIGINFO`, handles timer overruns, supports alternate signal stacks on x86_64 through inline assembly and `altstack_wrapper`, restores TLS signal stack integrity, restores signal masks and errno, and returns whether `SA_RESTART` applies.

The bottom of the file implements `ucontext_t` routines by capturing/restoring Windows `CONTEXT`, unwinding one frame for `getcontext`/`swapcontext`, and arranging a stack/trampoline for `makecontext`.

## Dependencies

- Windows exception, context, debugger, and process APIs: `RtlCaptureContext`, `RtlVirtualUnwind`, `RtlRestoreContext`, `RtlLookupFunctionEntry`, `CreateProcessW`, `SetConsoleCtrlHandler`, `SuspendThread`, `ResumeThread`, `GetThreadContext`, `SetThreadContext`, vectored exception handlers, and NT PEB loader lists.
- Cygwin TLS, signal, process, tty, timer, mmap, and wait subsystems: `cygtls.h`, `sigproc.h`, `pinfo.h`, `cygheap`, `posix_timer`, `cygwait`, `mmap_is_attached_or_noreserve`.
- Architecture-specific register naming macros from `register.h`; x86_64 inline assembly is present for alternate signal stack and makecontext trampoline.
- `gcc_seh.h` for GCC exception codes that must continue execution.

## Integration Points

- `environ.cc` calls `dumper_init` after environment setup and `CYGWIN=error_start` calls `error_start_init`.
- `external.cc` exposes debugger, stack/error, and exception-record access through `cygwin_internal`.
- `dtable.cc` calls `init_console_handler` when initializing console-backed stdio.
- Process exit, tty job control, pthread suspension, timers, and debugger notifications all route through this signal machinery.

## Risks

- Signal delivery by thread suspension and context mutation is inherently race-prone; the code contains retry loops, single-step workarounds, and kernel/Cygwin deferral checks to reduce but not eliminate risk.
- Alternate signal stack support is architecture-specific and currently implemented with x86_64 inline assembly in the shown path.
- Stack dumping inside an exception handler must avoid allocation-heavy or unsafe operations; some helper paths still depend on Windows APIs that may fail in damaged process state.
- Default signal behavior, stopped-state handling, and `have_execed` captive-process termination have many process-state branches.
- Returning from a stack-overflow handler is not viable on Windows, so Cygwin forces a second default SIGSEGV path for diagnostics.

## Test/Build Signals

- Build signals include architecture guards for x86_64 and AArch64 register dumps; unsupported targets hit `#error`.
- Runtime tests should cover exception-to-signal mappings, `SIGSEGV`/`SIGBUS` `si_addr`, console Ctrl-C/Ctrl-Break handling, ignored/default signal dispositions, `sigsuspend`, `sigset`/`sighold`/`sigrelse`, `SA_SIGINFO`, `SA_ONSTACK`, timer signals, stopped/continued jobs, debugger notification, stackdump generation, and `getcontext`/`setcontext`/`swapcontext`/`makecontext`.
