# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/fhandler.h

## Purpose

`fhandler.h` is the main declaration surface for Cygwin file descriptor handlers. It defines the polymorphic `fhandler_base` contract used to represent regular files, devices, sockets, pipes, FIFOs, terminals, virtual filesystems, and special Linux-like descriptor types on Windows. The header also carries constants, enums, helper structs, and shared-memory coordination types needed by those handlers.

The file is intentionally broad: it centralizes descriptor operations such as `open`, `close`, `read`, `write`, `lseek`, `fstat`, `ioctl`, `fcntl`, `select_*`, fork/exec fixups, mmap hooks, ACL/xattr hooks, directory iteration, and terminal control. Concrete handler classes then override the subset meaningful for their device or filesystem type.

## Important APIs and Data Structures

The important constants include `PREFERRED_IO_BLKSIZE`, `DEFAULT_PIPEBUFSIZE`, `PIPE_ADD_PID`, `O_TMPFILE_FILE_ATTRS`, and `INREC_SIZE`. `span_sparse_chunk()` is an inline helper for detecting whether a seek past EOF spans at least one sparse-file granularity.

Important enums include `dirent_states`, `bind_state`, `conn_state`, `line_edit_status`, `bg_check_types`, `query_state`, `del_lock_called_from`, and `virtual_ftype_t`. The virtual file type helpers `virt_ftype_isfile()` and `virt_ftype_isdir()` provide common classification for virtual filesystem entries.

`fhandler_base` is the root descriptor abstraction. Its key state includes:

- `status_flags` for binary modes, no-handle descriptors, lseek tracking, query-open mode, close-on-exec, fork fixup, and mandatory locking.
- `ACCESS_MASK access`, `ULONG options`, and `HANDLE io_handle` for Windows handle state.
- `path_conv pc` for path/device metadata.
- `ino`, `_refcnt`, `unique_id`, `read_state`, `select_sem`, `archetype`, and `usecount` for inode identity, sharing, locking, and descriptor lifecycle.
- `rabuf_t` for readahead and CRLF text conversion buffering.

`fhandler_base` exposes the broad virtual API expected by descriptor users: file operations, stat/vfs metadata, ACLs, xattrs, advisory and mandatory locks, vectored I/O, pread/pwrite, mmap lifecycle, termios methods, directory operations, select integration, clone/copy support, fork/exec fixups, and type probes such as `is_socket()`, `is_console()`, `is_signalfd()`, `is_timerfd()`, and `is_mqueue()`.

The socket family starts with abstract `fhandler_socket`, which stores fake POSIX ownership/mode fields, address family, socket type, receive/send buffer settings, and timeout values. `fhandler_socket_wsock` adds Winsock event state, async/shutdown/reuse/connect flags, protocol-info fixups, and common send/receive implementations. `fhandler_socket_inet` handles internet sockets, while `fhandler_socket_local` handles local sockets over Winsock-style mechanisms. Under `__WITH_AF_UNIX`, `fhandler_socket_unix` provides AF_UNIX behavior using shared memory, named pipes, reparse points, abstract links, credentials, and connection state.

Pipe and FIFO support is split through `fhandler_pipe_fifo`, `fhandler_pipe`, `fifo_client_handler`, `fifo_reader_id_t`, `fifo_shmem_t`, and `fhandler_fifo`. The shared FIFO structures track readers, writers, ownership handoff, handler arrays, named events, and spinlocks.

Device and filesystem handlers include `fhandler_dev_raw`, `fhandler_dev_floppy`, `fhandler_dev_tape`, `fhandler_disk_file`, `fhandler_dev`, `fhandler_cygdrive`, `fhandler_serial`, `fhandler_dev_null`, `fhandler_dev_zero`, `fhandler_dev_random`, `fhandler_dev_clipboard`, `fhandler_windows`, `fhandler_dev_mixer`, and `fhandler_dev_dsp`.

Terminal support is layered through `fhandler_termios`, `dev_console`, `fhandler_console`, `fhandler_pty_common`, `fhandler_pty_slave`, and `fhandler_pty_master`. These declarations cover line editing, signal processing, console modes, shared console state, input/output mutexes, pseudo console handover, native pipe switching, and pty master/slave forwarding threads.

Virtual filesystem support starts with `fhandler_virtual`, then specializes into `fhandler_proc`, `fhandler_procsys`, `fhandler_procsysvipc`, `fhandler_netdrive`, `fhandler_registry`, `fhandler_process`, `fhandler_process_fd`, `fhandler_procnet`, `fhandler_dev_disk`, and `fhandler_dev_fd`. These classes model `/proc`, `/proc/sys`, registry views, process views, network drives, `/dev/disk`, and fd symlink-like entries.

Linux-like descriptor handlers include `fhandler_signalfd`, `fhandler_timerfd`, and `fhandler_mqueue`. `fhandler_union` reserves enough storage for every concrete handler class, enabling placement-new allocation and clone behavior across the descriptor table.

## Control Flow

The usual descriptor flow begins with path/device resolution into `path_conv pc`, then a concrete `fhandler_*` instance is constructed or cloned into storage such as `fhandler_union`. `set_name()`, `set_flags()`, `open()`, and `open_setup()` initialize flags, handles, binary/text mode, and handler-specific state. `post_open_setup()` allows descriptor-table integration after an fd number is known.

I/O then dispatches virtually through `read()`, `write()`, `readv()`, `writev()`, `raw_read()`, `raw_write()`, `pread()`, or `pwrite()`. `fhandler_base` provides common defaults and buffering hooks, while subclasses implement behavior such as socket send/receive, pipe/FIFO reads, disk-file random I/O, terminal line editing, virtual file buffer reads, or special-device semantics.

Metadata and control paths dispatch through `fstat()`, `fstatvfs()`, `fchmod()`, `fchown()`, `facl()`, `acl_get()`, `acl_set()`, `ioctl()`, `fcntl()`, `fadvise()`, `fallocate()`, `utimens()`, and `link()`. Disk files have the widest filesystem implementation surface, while many special handlers return errors or simplified semantics.

Event readiness flows through `select_read()`, `select_write()`, and `select_except()`. Sockets, pipes/FIFOs, terminals, audio devices, signalfd, timerfd, Windows messages, and null-like devices each provide specialized readiness decisions.

Fork/exec lifecycle is managed through `fixup_before_fork_exec()`, `fixup_after_fork()`, `fixup_after_exec()`, `set_close_on_exec()`, `set_no_inheritance()`, `fork_fixup()`, and handler-specific duplicated handle sets. Socket protocol info, FIFO shared memory, console/pty handles, timer handles, message queues, and mmap mappings all participate in this lifecycle.

Virtual file flow uses `exists()` to classify entries, `fill_filebuf()` to synthesize file contents, directory methods to enumerate pseudo directories, and `fileid()` through `path_conv` to track virtual table IDs. `/proc/<pid>/fd` style reopen behavior flows through `fd_reopen()` and process fd helper logic.

## Dependencies

The header includes `pinfo.h`, `tty.h`, `mqueue_types.h`, `<cygwin/_socketflags.h>`, `<cygwin/_ucred.h>`, `<sys/un.h>`, and `<sys/param.h>`. It forward-declares `select_record`, `select_stuff`, `fhandler_disk_file`, `inode_t`, `DIR`, `dirent`, `iovec`, ACL types, `tty`, `tty_min`, `pinfo`, and other implementation types.

It depends heavily on Cygwin runtime infrastructure such as `path_conv`, `device`, `fh_devices`, `cygheap_types`, `ccalloc`, `cfree`, `fdclosedir`, `strace`, `user_data`, security attributes, `sec_*` globals, `tty_list`, `cygthread`, `security_descriptor`, and Cygwin errno helpers.

It also depends on Windows NT and Win32 concepts: `HANDLE`, `SOCKET`, `ACCESS_MASK`, `ULONG`, `DWORD`, `LONG`, `UNICODE_STRING`, `PUNICODE_STRING`, `OBJECT_ATTRIBUTES`-style NT paths, console APIs, events, semaphores, mutexes, `Interlocked*` operations, `Sleep`, named pipes, shared memory handles, reparse points, and clipboard/window/audio APIs.

## Integration Points

`fhandler_base` is a core integration point for the descriptor table (`dtable`) and global close handling. Its virtual methods form the syscall boundary for Cygwin's POSIX-like file descriptor behavior.

The header integrates with path resolution through `path_conv`, device dispatch through `fh_devices`, inode/stat generation, advisory locking, ACL/xattr code, mmap implementation, select/poll readiness, termios, process/session/TTY state, fork/exec machinery, and `/proc` fd reporting through `get_proc_fd_name()`.

Sockets integrate with both Winsock and Cygwin-specific AF_UNIX emulation. Pipes and FIFOs integrate with the named pipe filesystem and shared memory. Terminals integrate with Cygwin TTY state and Windows console/pseudo console support. Virtual handlers integrate with `/proc`, `/dev`, `/proc/sys`, registry, network drive, and process introspection code.

`fhandler_union` is an allocation and ABI-sensitive integration point: adding or resizing handler classes changes the union storage requirements and the assumptions of placement-new cloning.

## Risks

The broad virtual API makes behavioral regressions likely if a base default is changed without considering all subclasses. Many operations have POSIX semantics layered over Windows handles, so close-on-exec, inheritance, duplicate handles, text/binary mode, EOF behavior, nonblocking behavior, and errno mapping are high-risk areas.

Concurrency risks are significant. AF_UNIX and FIFO state use shared memory, spinlocks, event ordering, and lock-order comments. Violating the stated lock order for AF_UNIX shared memory can deadlock. FIFO ownership handoff and shared handler arrays are sensitive to stale state and process termination.

Fork/exec fixups are high risk because many handlers own multiple handles or shared resources. Incorrect `copy_from()`, `clone()`, `_copy_from_reset_helper()`, or `set_close_on_exec()` behavior can leak handles, break descriptor inheritance, or duplicate stale pointers.

Terminal and console handling is especially sensitive to Windows version behavior, native versus Cygwin processes, pseudo console handover, signal generation, and line editing. Small changes can affect interactive shells and non-Cygwin subprocesses.

Virtual filesystem handlers synthesize file contents and directory entries. Incorrect `exists()`, `fill_filebuf()`, `readdir()`, or `fileid()` behavior can break `/proc`, `/dev/fd`, registry, and process fd semantics.

Because this is a declaration-heavy header, build risks also include missing includes, incomplete forward declarations, accidental ABI/layout changes, macro collisions, and conditional compilation differences such as `__INSIDE_CYGWIN_NET__` and `__WITH_AF_UNIX`.

## Test and Build Signals

Useful build signals include compiling all Cygwin runtime objects that include this header, especially network, pipe/FIFO, disk file, termios, console, pty, virtual filesystem, signalfd, timerfd, and mqueue implementations. Conditional builds should cover both AF_UNIX-enabled and AF_UNIX-disabled configurations.

Runtime test signals should include open/read/write/close coverage for regular files, pipes, FIFOs, sockets, `/proc`, `/dev/fd`, `/dev/null`, `/dev/zero`, random devices, consoles, ptys, serial-like devices, signalfd, timerfd, and mqueue. Fork/exec descriptor inheritance, `FD_CLOEXEC`, dup/clone behavior, select/poll readiness, nonblocking I/O, ACL/stat behavior, mmap, sparse-file seek/write behavior, and directory iteration are important regression points.

Interactive test signals are important for terminal classes: line editing, signal keys, background process checks, console resize, pseudo console handover, native subprocess I/O, and pty master/slave transfer should be exercised.
