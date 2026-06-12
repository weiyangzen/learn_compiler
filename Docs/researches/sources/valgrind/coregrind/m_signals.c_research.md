# Research: sources/valgrind/coregrind/m_signals.c

## Purpose

`m_signals.c` implements Valgrind core signal virtualization. It records the signal state the client believes it has installed, translates that into a separate host-kernel signal state suitable for Valgrind, catches synchronous faults, polls or queues asynchronous signals, builds client signal frames, handles default fatal-signal behavior, and manually grows client stacks on eligible stack faults.

The file divides signals into instruction-generated synchronous signals, user-sent variants of those signals, synchronous self-signals, and asynchronous general signals. The core policy is to run generated client code with asynchronous host signals blocked, catch synchronous faults immediately, poll asynchronous signals at scheduler-safe points, and temporarily expose the client's signal mask around blocking syscalls.

## Important APIs and Data Structures

- `VG_(max_signal)`: highest usable signal discovered at startup.
- `SigQueue`: fixed-size per-thread ring buffer of `vki_siginfo_t` entries, with `N_QUEUED_SIGNALS == 8`.
- `SCSS`: static client signal state. `SCSS_Per_Signal` stores the client's handler, flags, mask, restorer, and Darwin trampoline for each signal.
- `SKSS`: static kernel signal state. `SKSS_Per_Signal` stores the handler and flags Valgrind installs in the real kernel.
- `VG_(do_sys_sigaction)`: validates and records client `sigaction` changes in SCSS, returns old SCSS state, and refreshes SKSS.
- `VG_(do_sys_sigprocmask)`: updates a thread's client-visible signal mask.
- `VG_(do_sys_sigaltstack)`: implements client alternate signal stack state in `ThreadState.altstack`.
- `VG_(poll_signals)`: scheduler-side signal polling and queued-signal delivery.
- `VG_(set_default_handler)`: forces a signal to default handling through the virtualized sigaction path.
- `VG_(kill_self)`: temporarily installs the kernel default handler and sends a signal to Valgrind's process.
- Synthetic signal APIs: `VG_(synth_fault_perms)`, `VG_(synth_fault_mapping)`, `VG_(synth_fault)`, `VG_(synth_sigill)`, `VG_(synth_sigbus)`, `VG_(synth_sigtrap)`, and platform-limited `VG_(synth_sigfpe)`.
- Stack/fault APIs: `VG_(extend_stack)`, `VG_(set_fault_catcher)`.
- Startup API: `VG_(sigstartup_actions)`.

Internal handler paths include `sync_signalhandler`, `async_signalhandler`, `sigvgkill_handler`, `deliver_signal`, `push_signal_frame`, `default_action`, `queue_signal`, and `next_queued`.

## Control Flow

Startup begins in `VG_(sigstartup_actions)`. It blocks host signals, snapshots the kernel's existing handlers into SCSS, discovers the maximum usable signal number, marks Valgrind's private kill signal as ignored from the client's perspective, copies the original process mask into thread 1, then calls `handle_SCSS_change(True)` to compute SKSS and install Valgrind's real kernel handlers.

`calculate_SKSS_from_SCSS` maps client state to host state. Synchronous fault signals such as `SIGSEGV`, `SIGBUS`, `SIGFPE`, `SIGILL`, `SIGTRAP`, and optionally `SIGSYS` are always caught by `sync_signalhandler`. Default-ignore signals such as `SIGCHLD`, `SIGWINCH`, `SIGURG`, and `SIGCONT` stay defaulted unless the client catches them. Valgrind's private kill signal uses `sigvgkill_handler`; most other non-ignored signals use `async_signalhandler`. `handle_SCSS_change` compares old and new SKSS and applies only changed entries unless forced.

Client `sigaction`, `sigprocmask`, and `sigaltstack` syscalls update Valgrind's model instead of blindly passing through. Signal masks live in per-thread `ThreadState.sig_mask` and `tmp_sig_mask`; signal handlers live in global SCSS.

When delivering a signal, `deliver_signal` first filters internal SIGCHLD notifications, handles `VG_SIGVGKILL`, coerces ignored forced deliveries to default behavior, and either calls `default_action` or builds a client signal frame through `push_signal_frame`. Handler delivery updates the thread's signal mask according to `SA_NODEFER`/`SA_NOMASK`, handler mask, temporary mask, and the delivered signal. `SA_ONESHOT` resets the client handler to default and refreshes SKSS.

Asynchronous signals normally arrive through `VG_(poll_signals)`: it computes the unblocked set from the client thread mask, blocks all host signals while inspecting queues, checks thread-specific and process-wide queues, falls back to `VG_(sigtimedwait_zero)`, and delivers the selected signal unless `is_sig_ign` suppresses it. If an async signal arrives while a thread is in a blocking syscall, `async_signalhandler` acquires the big lock, sanitizes `si_code`, fixes guest syscall state with `VG_(fixup_guest_state_after_syscall_interrupted)`, optionally delivers the signal, and longjmps back to the scheduler.

Synchronous signals enter `sync_signalhandler`, which distinguishes user-generated from kernel-generated signals with `is_signal_from_kernel`. User-sent sync signals are routed as async if they interrupt a blocking syscall; otherwise they are queued, process-wide by default or thread-specific for Linux `SI_TKILL`. Kernel-generated sync signals first offer the fault to `fault_catcher`, then attempt stack extension for eligible `SIGSEGV` map errors. If the fault came from generated code, the signal is delivered and the scheduler is resumed; otherwise Valgrind reports an internal fatal signal and panics with unwind registers from the host ucontext.

Default fatal behavior is handled in `default_action`: classify terminate/core/ignore defaults, print fatal diagnostics and stack traces, optionally make a Valgrind core dump, nuke other threads, reap them, and mark the current thread's exit reason and fatal signal.

## Dependencies

This file depends on most of the Valgrind core runtime surface: thread state, scheduler, syscall wrapping, client state, address-space manager, error manager, gdbserver, hash tables, libc wrappers, signal wrappers, machine state, malloc/free, options, sigframe creation, stack tracking, stack traces, tool callbacks, and core dumps. It also has extensive platform conditionals for Linux, Darwin, Solaris, FreeBSD, and many architectures.

Important external calls include `VG_(sigaction)`, `VG_(sigprocmask)`, `VG_(sigtimedwait_zero)`, `VG_(get_ThreadState)`, `VG_(get_SP)`, `VG_(get_IP)`, `VG_(sigframe_create)`, `VG_(fixup_guest_state_after_syscall_interrupted)`, `VG_(gdbserver_report_signal)`, `VG_(am_find_nsegment)`, `VG_(am_extend_into_adjacent_reservation_client)`, `VG_(change_stack)`, `VG_(record_ExeContext)`, and `VG_TRACK` hooks.

## Integration Points

- Scheduler integration is central: handlers longjmp through `sched_jmpbuf`, `VG_(poll_signals)` is called at scheduler-safe points, and fatal/default handling drives thread termination.
- Syscall wrappers rely on this module for temporary signal-mask behavior around blocking syscalls and for repairing interrupted syscall state.
- `m_sigframe` creates architecture-specific client signal frames from this module's delivery decisions.
- `m_stacks` is updated when `VG_(extend_stack)` grows the main client stack.
- Tools receive `pre_deliver_signal` callbacks and synthetic stack memory events indirectly through signal frame creation and stack growth.
- GDB server integration can suppress, modify, or report signals and fatal signals.
- Address-space manager integration decides whether a fault is an expandable stack fault and performs the mapping extension.

## Risks

- Signal behavior depends on subtle ordering. In `async_signalhandler`, syscall-state fixup must happen before building the client signal frame.
- `SigQueue` is intentionally small and can drop older queued signals.
- User-vs-kernel signal classification is platform-specific and acknowledged as unreliable on some platforms.
- Stack extension is intentionally narrow: it only handles `SIGSEGV` map errors in reservation segments adjacent to anonymous stack mappings.
- The module installs real kernel handlers and masks; stale SKSS/SCSS assumptions could corrupt host signal behavior.
- Many paths execute in signal-handler context, so allocation, locking, and longjmp behavior are delicate.
- Fatal-signal reporting takes care to avoid invalid stack dereferences, but stack traces remain dependent on valid client SP and address-space metadata.

## Test/Build Signals

Build coverage is highly platform-dependent. Compilation exercises architecture-specific ucontext extraction, custom `my_sigreturn` assembly, signal constants, and OS-specific `sigaction` layouts.

Runtime signals to test include client `sigaction`, `sigprocmask`, `sigsuspend`/temporary masks, `sigaltstack`, ignored/default/caught handlers, `SA_ONESHOT`, `SA_ONSTACK`, fatal synchronous faults, user-sent synchronous signal numbers, async signals during blocking syscalls, internal SIGCHLD filtering, private SIGVGKILL interruption, and stack auto-growth on near-stack `SIGSEGV`.

Useful observable diagnostics are gated by `--trace-signals`, verbosity, XML output, gdbserver signal decisions, fatal signal stack traces, and stack-overflow messages emitted from `VG_(extend_stack)`.
