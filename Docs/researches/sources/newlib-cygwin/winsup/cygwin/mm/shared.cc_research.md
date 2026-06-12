# Research: sources/newlib-cygwin/winsup/cygwin/mm/shared.cc

## Purpose

`shared.cc` creates and initializes Cygwin's process-shared runtime memory regions. It manages the global `shared_info` mapping, the per-user `user_info` mapping, shared object namespace directories, and the early `memory_init` sequence needed before user heap, tty, mount, and per-user state can operate.

## Important APIs and Data Structures

- Global pointers and handles: `cygwin_shared`, `user_shared`, `cygwin_shared_h`, and `cygwin_user_h`.
- Namespace helpers: `get_shared_parent_dir`, `get_session_parent_dir`, and overloaded `shared_name`.
- Mapping helper: `open_shared`, with overloads that optionally report whether a mapping was newly created.
- Lifecycle methods: `user_info::create`, `user_info::initialize`, `shared_info::create`, `shared_info::initialize`, `shared_info::init_obcaseinsensitive`, `shared_destroy`, and `memory_init`.
- Address placement uses `next_address` in the `SHARED_REGIONS_ADDRESS_LOW` to `SHARED_REGIONS_ADDRESS_HIGH` range.

## Control Flow

`memory_init` creates global shared memory, initializes the user heap, creates per-user shared memory, and initializes tty session state. `shared_info::create` maps a named `shared` section using `open_shared`, then calls `shared_info::initialize`. Initialization is guarded by `spinlock` against the shared magic value; the first initializer sets the size, creates the session directory, determines object-manager case behavior, initializes tty/tape/loadavg state, seeds pid generation, and records hardlink-support state.

`user_info::create` maps a per-user shared section named from the Windows user id, protects the inherited handle, stores the mapped address in `cygheap->shared_regions`, and optionally reinitializes. `user_info::initialize` checks the per-user magic and, for the first initializer, initializes system fstab mounts, looks up the user through the SID, corrects the Cygwin user name, and then initializes user fstab mounts.

`open_shared` opens or creates a named file mapping and repeatedly attempts `MapViewOfFileEx` in the reserved shared-region address range. It advances `next_address` by allocation granularity and wraps around once before fatal failure.

## Dependencies

The file depends on Cygwin runtime headers for process info, paths, file handlers, descriptor tables, cygheap, heap, registry, versioning, shared magic constants, memory layout, and spinlocks. It uses Windows object-manager and mapping APIs including `NtCreateDirectoryObject`, `NtQueryInformationProcess`, `CreateFileMappingW`, `OpenFileMappingW`, `MapViewOfFileEx`, `UnmapViewOfFile`, and `ForceCloseHandle`.

## Integration Points

- `mountinfo.init` is called from `user_info::initialize`, so shared memory initialization directly drives mount-table setup.
- `internal_getpwsid` and `cygpsid` connect per-user shared initialization to account lookup.
- `cygheap->shared_regions` records mapped addresses for fork/exec awareness.
- `tty_list::init_session`, `tty.init`, `mt.initialize`, and `loadavg.initialize` rely on `shared_info` being ready.
- Namespace directories under `\BaseNamedObjects` or `\Sessions\BNOLINKS` provide stable locations for named Cygwin shared objects.

## Risks

- Shared-region address placement must avoid conflicts with other process mappings; `open_shared` fatal-exits if it cannot find a slot.
- Magic/version/size mismatches indicate multiple incompatible Cygwin DLLs or changed structures and are treated as serious runtime problems.
- Initialization order is fragile: mount setup needs per-user data, but account lookup can need the system mount table first.
- Session directory creation depends on process session id and security descriptors; failures are fatal.

## Test and Build Signals

- Build signals include consistency of `shared_info`/`user_info` layouts, magic constants, and security descriptor helpers.
- Runtime tests should cover first-process initialization, subsequent-process attachment, per-user reinitialization, service/session-zero behavior, multiple Cygwin version mismatch reporting, and fork/exec inheritance of shared-region addresses.
