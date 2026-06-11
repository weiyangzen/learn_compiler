# Research: sources/systemtap/staprun/staprun_funcs.c

Source group: `group-007665-f70dc04735be`
Grouped report: `Docs/researches/groups/group-007665-f70dc04735be_research.md`

## `sources/systemtap/staprun/staprun_funcs.c`
- Purpose: low-level `staprun` helpers for loading kernel modules, optionally renaming the main script module, mounting debug/relay filesystems, checking signatures, and enforcing privilege/path rules before `init_module()`.
- Important symbols: `insert_module()`, `rename_module()`, `mountfs()`, `assert_stap_module_permissions()`, `assert_uprobes_module_permissions()`, `check_signature()`, `check_groups()`, `get_module_required_credentials()`, `check_stap_module_path()`, `moderror()`.
- Dependencies/configuration: Linux module loading via `init_module`; ELF parsing/editing via `libelf`/`gelf`; signature verification via `verify_module()` when `HAVE_NSS`; privilege model via `privilege_t`, `get_privilege_credentials()`, `pr_contains()`, `STAP_PRIVILEGE_SECTION`; runtime globals/macros from `staprun.h` such as `modname`, `modpath`, `rename_mod`, `DEBUGFSDIR`, `RELAYFSDIR`.
- Integration role: `insert_module()` is the runtime choke point. It canonicalizes and opens the module, reads it fully to avoid TOCTOU between verification and loading, calls a caller-supplied `assert_permissions` hook, optionally rewrites the embedded module name, exports `SYSTEMTAP_MODULE`, and finally hands the in-memory image to `init_module()`.
- Security model visible here: unsigned modules are allowed only through module-specific path checks; signed modules are further gated by embedded required privilege metadata; root can override real UID/GID through environment variables.
- Risks: `find_section_in_module()` creates an `Elf*` with `elf_memory()` but never calls `elf_end()`, so section lookups appear to leak ELF descriptors; `insert_module()` leaks `module_file` on the `rename_module()` failure path; `rename_module()` mutates a supposedly trusted section by raw byte search/replace and assumes the old name appears uniquely and contiguously; `mountfs()` temporarily switches UID/GID to 0 for directory creation, which is operationally delicate.
- Study notes: the privilege path is layered: signature status -> required privilege section -> group credentials -> fallback blessed-path authorization. The module rename flow is only intended for the main script module, not helper modules like uprobes.
