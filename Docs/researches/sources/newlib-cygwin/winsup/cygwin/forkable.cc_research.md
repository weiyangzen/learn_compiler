# Research: sources/newlib-cygwin/winsup/cygwin/forkable.cc

## Purpose
Provides the forkable-DLL hardlink mechanism used when ordinary fork cannot safely map executable or DLL images that may be renamed or updated. It creates per-user/per-executable NTFS hardlink directories and `.local` redirection files so children can reload stable image names during fork.

## Important APIs/Data Structures
Key helpers include `dll::stat_real_file_once`, `dll_list::ntopenfile`, `dll_list::read_fii`, `dll::nominate_forkable`, `dll::create_forkable`, `dll_list::forkable_ntnamesize`, `prepare_forkables_nomination`, `request_forkables`, `release_forkables`, and cleanup functions. `forkable_nameparts` defines the path and mutex naming scheme from cygroot, `var/run/cygfork`, user SID, executable file id, and current Windows thread id.

## Control Flow
The code first detects NTFS hardlink support under the cygfork directory. Before fork, it computes directory and mutex names, nominates hardlink paths for each DLL, creates directories and a `.local` file, creates hardlinks by file id, and marks the mutex inheritable while the child is created. Cleanup closes or locks the mutex, denominate paths, and recursively removes unused forkable trees only when no process owns the corresponding mutex.

## Dependencies
The implementation uses NT file APIs (`NtOpenFile`, `NtCreateFile`, `NtSetInformationFile`, `NtQueryDirectoryFile`), Cygwin DLL metadata, cygheap installation root/user SID, filesystem capability checks, process security attributes, and Windows mutex inheritance. It depends on NTFS file ids and hardlink support.

## Integration Points
`fork.cc` calls `dlls.setup_forkables` before process creation and `dlls.release_forkables` afterwards. DLL allocation uses `forkable_ntnamesize` to reserve enough cygheap storage. Exit/cleanup paths call `cleanup_forkables` and `try_remove_forkables` to remove stale trees.

## Risks
Hardlink creation by file id is filesystem-specific and can fail on non-NTFS, readonly, permission-restricted, or remotely hosted filesystems. Mutex naming must match cleanup path decomposition exactly. Race protection is subtle because concurrent processes may create, inherit, release, or remove the same directory hierarchy.

## Test/Build Signals
Tests should exercise fork during DLL rename/update, dynamically loaded DLLs with identical basenames, non-NTFS roots, missing cygfork directories, concurrent forks, cleanup after process exit, and permission failures. Build signals are C++ compilation with NT native structs such as `FILE_LINK_INFORMATION`, `FILE_DIRECTORY_INFORMATION`, and `FILE_INTERNAL_INFORMATION`.
