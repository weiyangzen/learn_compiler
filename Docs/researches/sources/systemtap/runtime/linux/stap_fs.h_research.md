# Research: sources/systemtap/runtime/linux/stap_fs.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/stap_fs.h`
- Filesystem/mount-namespace helper layer, mainly for resolving paths in the traced process’s mount namespace.
- Key globals: `_stp_target_mnt_ns_fd`, `_stp_orig_mnt_ns_fd`, `_stp_fs_struct_unshared`. `has_set_mnt_ns()` caches whether required internal namespace symbols were resolved via `kallsyms_*`.
- `stap_set_mnt_ns()` implements an in-kernel `setns`-like mount namespace switch when `STAPCONF_NSSET_COMPLETE` is available, using internal namespace helpers and IBT wrappers.
- `stap_switch_to_target_mnt_ns_if_needed()` / `stap_switch_to_orig_mnt_ns_if_needed()` bracket namespace-sensitive work; `stap_real_path()` resolves symlinks with `kern_path` + `d_path` and returns a newly allocated canonical path only when it differs from input.
- Risks/study notes: namespace switching mutates thread-local fs/ns state and depends on fragile internal kernel APIs. `stap_real_path()` only returns a non-`NULL` string when a symlink/canonicalization changed the pathname; callers must handle three states: `NULL`, valid pointer, or `ERR_PTR`.
