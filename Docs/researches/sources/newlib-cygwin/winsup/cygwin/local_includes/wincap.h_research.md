# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/wincap.h

Purpose: Declares Cygwin's Windows capability detector. It records OS, CPU, architecture, and feature capability information so runtime code can branch on supported Windows behavior.

Important APIs/data structures: `wincaps` is an 8-byte-aligned bitfield set for capabilities such as new PEB/TEB region, unprivileged symlinks, precise interrupt time, POSIX unlink/rename semantics, case-sensitive directories, console color/control quirks, extended memory API, TCP options, shadow stack, alloc-console options, and pcon newline behavior. `wincapc` stores `SYSTEM_INFO`, `RTL_OSVERSIONINFOEXW`, OS name, caps pointer, host/Cygwin machine types, and server flag. Methods expose CPU counts/masks, architecture, page/allocation sizes, OS/build/machine values, guard page size, server status, feature accessors, and `disable_case_sensitive_dirs`.

Control flow: `init()` populates system/version/capability data. Callers query feature methods to decide which Windows APIs or workarounds to use.

Dependencies: Includes `memory_layout.h` and relies on Windows system/version types. `DEFAULT_GUARD_PAGE_COUNT` comes from the memory layout configuration.

Integration points: Filesystem semantics, console handling, memory layout, networking socket options, symlink creation, and platform-specific workarounds depend on `extern wincap`.

Risks: Bitfield alignment is explicitly required on x86_64 to avoid incorrect generated operations. Capability detection drift can enable APIs on unsupported Windows builds or preserve obsolete workarounds. Mutating caps through `disable_case_sensitive_dirs` changes global behavior.

Test/build signals: Build should validate bitfield accessors. Runtime signals include correct detection across Windows builds, case-sensitive directory fallback, console feature behavior, memory guard sizing, CPU information, and architecture-specific capability tables.
