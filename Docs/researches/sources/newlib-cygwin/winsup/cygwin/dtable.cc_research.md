# Research: sources/newlib-cygwin/winsup/cygwin/dtable.cc

## Purpose

`dtable.cc` implements the Cygwin file descriptor table and the factory that maps paths, devices, and inherited Windows handles to concrete `fhandler_base` subclasses. It manages fd allocation, duplication, standard stream initialization, select registration, archetype fhandlers, and fork/exec handle fixups.

## Important APIs/Data Structures

- `dtable` owns `fds`, `size`, archetype arrays, and descriptor helper methods.
- Global helpers include `dtable_init`, `set_std_handle`, `build_fh_name`, `build_fh_dev`, `build_fh_pc`, and `cygwin_attach_handle_to_fd`.
- `fh_alloc` is the central device-to-fhandler class switch.
- Archetype methods: `find_archetype`, `add_archetype`, `delete_archetype`, and fhandler `archetype` fields.
- Descriptor operations include `find_unused_handle`, `release`, `dup_worker`, `dup3`, `select_read`, `select_write`, `select_except`, `move_fd`, and fork/exec fixups.
- `handle_to_fn` derives POSIX names from inherited Windows handles using NT object names and DOS device mappings.

## Control Flow

`dtable_init` ensures initial fd table capacity. `extend` allocates a larger table with Cygwin heap allocation, copies existing entries, and caps growth at `OPEN_MAX`.

`stdio_init` initializes descriptors 0, 1, and 2 from Windows standard handles for non-Cygwin-started processes. It classifies handles as pipes, sockets, consoles, serial devices, or disk files, constructs the appropriate fhandler, initializes access and binary mode, sets pipe behavior, runs open setup, stores the descriptor, and mirrors it back through `SetStdHandle`.

`build_fh_name` resolves a POSIX path through `path_conv` and returns an error fhandler on path conversion failure. `build_fh_dev` constructs a `path_conv` from a device. Both call `build_fh_pc`, which calls `fh_alloc` to choose the concrete fhandler class, then sets the name or resolves/creates an archetype for shared device state.

`fh_alloc` switches over device major numbers and `FH_*` device constants to instantiate pty, console, disk, socket, pipe, `/proc`, registry, devfs, timerfd, signalfd, mqueue, and other fhandler subclasses. It also handles `/dev/tty` by consulting the controlling terminal and the last tty-capable device.

`dup3` validates descriptors and flags, clones the old fhandler through `dup_worker`, closes/replaces the target fd, grows the table when needed, and updates Windows std handles for fds 0 to 2. Select helpers delegate to the fhandler's select methods and annotate `select_record`s.

Fork/exec paths call `fixup_before_fork`, `fixup_before_exec`, `fixup_after_fork`, and `fixup_after_exec` to duplicate or close handles, honor close-on-exec, clear readahead, fix controlling terminal state, and keep Windows standard handles synchronized.

## Dependencies

- Path and device classification: `path_conv`, `device`, `FH_*`, `DEV_*`, `path.h`.
- Fhandler class hierarchy from `fhandler.h`.
- Process state and controlling terminal: `pinfo.h`, `shared_info.h`, `cygheap`.
- Windows APIs: `GetStdHandle`, `SetStdHandle`, `DuplicateHandle`, `GetFileType`, `GetConsoleScreenBufferInfo`, `GetNumberOfConsoleInputEvents`, `GetCommState`, `NtQueryObject`, `QueryDosDeviceW`, `NtQueryInformationFile`.
- Socket detection uses Winsock `getsockopt`.

## Integration Points

- Almost every POSIX fd syscall depends on `cygheap->fdtab` and the fhandler pointers created here.
- `dir.cc`, `fcntl.cc`, `exec.cc`, and `fhandler/base.cc` all interact with fd table lookup, duplication, or fhandler construction.
- `cygwin_attach_handle_to_fd` exposes a bridge for attaching an existing Windows handle to a Cygwin fd.
- `handle_to_fn` lets Cygwin reconstruct meaningful POSIX names for inherited handles during process startup.
- Fork and exec code use fdtable fixups to preserve POSIX inheritance semantics over Windows handle inheritance.

## Risks

- `fh_alloc` is a large central switch; adding a device without updating it yields `fhandler_nodevice` or failed opens.
- Archetype sharing is subtle: incorrect usecount or delete behavior can close shared device state too early or leak it.
- `handle_to_fn` depends on NT object naming conventions and installation-key pipe prefixes; unknown or LSP socket handles fall back to generic names.
- `dup3` has a special `O_EXCL` internal locking convention, so misuse by callers can leave locking expectations wrong.
- `stdio_init` must infer access rights and type from inherited handles; consoles and debugger-injected fds have special cases.

## Test/Build Signals

- Build signals are broad because this file references many fhandler subclasses; missing class declarations or device constants fail compilation.
- Runtime tests should cover fd table growth, standard fd initialization from console/pipe/socket/file handles, `dup3`, `F_DUPFD` paths, select registration, `/dev/tty` resolution, archetype-backed ptys/consoles, and handle inheritance across fork/exec.
- Integration tests should verify that inherited Windows handles produce usable Cygwin fd names and modes.
