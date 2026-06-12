# Research: sources/make/src/job.h

## Purpose
`job.h` declares the subprocess management interface used by GNU Make's update engine and related modules. It exposes the child process data model, job lifecycle functions, command argv construction, process execution hooks, and global parallelism counters.

## Important APIs and Data Structures
`CHILDBASE` defines common fields shared by `struct childbase` and `struct child`: `cmd_name`, command environment, optional VMS fields, and `struct output output`. `VMSCHILD` adds VMS-specific process metadata when building for VMS.

`struct child` extends the base with live-chain linkage, target `struct file`, shell batch filename, expanded command lines, current command pointer and index, pid, and flags for remote execution, ignored errors, stdin ownership, deleted targets, recursive commands, job slot ownership, and cached `dontcare`.

The header declares `children`, `job_slots_used`, and `jobserver_tokens`; lifecycle functions such as `new_job()`, `reap_children()`, `start_waiting_jobs()`, `free_childbase()`, and `child_handler()`; command helpers such as `construct_command_argv()` and `is_bourne_compatible_shell()`; and execution helpers `child_execute_job()`, `exec_command()`, and `unblock_all_sigs()`.

## Control Flow
The header has no runtime control flow. It defines the contract followed by `job.c`: create a `struct child`, execute command lines, reap or wait for children, and expose current global scheduling state to other modules.

## Dependencies
It includes `output.h` for `struct output`. It refers to `struct file`, `pid_t`, command flags, and platform macros supplied by surrounding Make headers. The concrete implementation is in `job.c`.

## Integration Points
`implicit.c` includes this header indirectly because command structures refer to `struct child`. The build update logic calls `new_job()` and `reap_children()`. Platform layers and shell/function code interact through `child_execute_job()` and `exec_command()`. Output synchronization uses the embedded `struct output`.

## Risks
Because `struct child` is shared across scheduling, process execution, and cleanup, field ownership must remain clear. `command_lines`, `environment`, `cmd_name`, and `sh_batch_file` are dynamically owned and freed in `job.c`. Bitfields encode lifecycle decisions, so adding flags or changing their meaning can alter cleanup, jobserver accounting, or failure handling.

## Test and Build Signals
Build signals include all supported platform configurations, especially VMS and Windows where the structure layout changes. Runtime signals include correct job counters, child chain cleanup, environment freeing, output lifecycle, and command argv construction through the declared API.
