# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/shared_info.h

Purpose: Declares Cygwin shared memory state visible across processes and per-user shared state. It centralizes tty tables, console windows, mount info, tape info, load average, PID source, and shared memory opening helpers.

Important APIs/data structures: `user_info` stores version, size, warning flags, and `mount_info`. `shared_info` stores version/size, `tty_list`, console HWND table, bindresvport state, object case sensitivity, `mtinfo`, load average, pid source, and hardlink support. `shared_locations` enumerates shared mapping kinds and creation/opening modes. Externs expose `cygwin_shared`, `user_shared`, `mount_table`, and `cygwin_user_h`.

Control flow: Static `create` functions and `initialize` methods prepare shared sections. `memory_init`, `shared_destroy`, `user_shared_create`, `open_shared`, and `shared_name` create/open/name shared mappings. `shared_align_past` aligns addresses to allocation granularity.

Dependencies: Includes `tty.h`, `security.h`, `mtinfo.h`, `limits.h`, `mount.h`, and `loadavg.h`; relies on Windows mapping handles, security attributes, and `system_info`.

Integration points: Process startup, mount table access, tty/session handling, load average, tape drive state, shared console areas, and cross-process object naming use this header.

Risks: The `shared_info` layout is explicitly compatibility-sensitive and checksummed, so gratuitous reordering breaks version compatibility. Shared section security and naming must be correct to avoid cross-user leaks or failed attachment. Address alignment matters for mapping layout.

Test/build signals: Build should resolve all embedded shared-state types. Runtime signals include first-process creation, later-process attach, per-user mount visibility, tty table sharing, shared object security, version mismatch handling, and cleanup on process exit.
