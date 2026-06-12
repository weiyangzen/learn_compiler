# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/path.h

Purpose: Declares Cygwin's core path conversion and classification interface. It bridges POSIX paths, Win32/NT native paths, mount metadata, device identity, filesystem capabilities, symlink/reparse handling, and executable discovery.

Important APIs/data structures: `pathconv_arg` controls conversion behavior such as symlink following, POSIX output, open semantics, handle retention, and `/proc/PID/fd` treatment. `path_types` records discovered properties: symlink, reparse point, socket, app execution alias, ctty/open state, and proc-fd resolution. `path_conv_handle` owns an optional file handle plus either NT `FILE_ALL_INFORMATION` or NFS `fattr3`. `path_conv` stores file attributes, case sensitivity, `fs_info`, wide/Unicode/native/POSIX paths, mount and path flags, suffix, device, conversion handle, and virtual-file id.

Control flow: Consumers construct `path_conv` or call `check()` with source path, options, and suffixes. The result is queried through methods such as `exists`, `isdir`, `issymlink`, `is_winapi_reparse_point`, `isremote`, `exec_state`, `get_nt_native_path`, `get_object_attr`, `get_finfo`, and `get_ino`. Helpers declare executable search, path normalization, matching, prefix checks, and symlink creation.

Dependencies: Includes `devices.h`, `mount.h`, `cygheap_malloc.h`, `nfs.h`, mount/ioctl/fcntl headers, and Windows NT file information types. It uses Cygwin allocation helpers and `fs_info`.

Integration points: File open/stat/unlink, process exec, symlink, socket, FIFO, NFS, mount, and virtual filesystem code all consume `path_conv`. `pathfinder.h` uses it for PATH-style lookup criteria.

Risks: Flag interactions are subtle; mixing `PC_*` input flags with `PATH_*` result flags is explicitly forbidden. Copying `path_conv` must duplicate owned strings, device internals, and handles correctly. Reparse points that WinAPI cannot handle require special treatment to avoid hidden system-call failures.

Test/build signals: Build should catch missing NT/NFS/device dependencies. Runtime signals include relative/absolute normalization, symlink and trailing-slash semantics, `/proc/PID/fd`, NFS inode attributes, executable suffix search, filesystem capability detection, and handle cleanup/duplication.
