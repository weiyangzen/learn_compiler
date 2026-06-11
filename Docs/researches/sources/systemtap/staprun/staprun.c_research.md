# Research: sources/systemtap/staprun/staprun.c

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/staprun.c`
Purpose: privileged loader/front-end that mounts support filesystems, inserts/removes modules, ships relocation/timezone/credential metadata to the kernel module, and then `exec`s `stapio` as the real user.

Important symbols/configuration:
- Privilege-sensitive helpers:
  - `run_as()`
  - `enable_uprobes()`
  - `insert_stap_module()`
  - `remove_module()` / `remove_all_modules()`
- Kernel-environment tuning:
  - `disable_kprobes_optimization()`
  - `tweak_kptr_restrict()`
- Metadata senders:
  - `send_relocations()`
  - `send_tzinfo()`
  - `send_privilege_credentials()`
  - `send_remote_id()`
- `init_staprun()` orchestrates mount, attach/delete/insert, control-channel setup, and metadata handoff.

Dependencies:
- Shared headers plus `../privilege.h`, `../runtime/k_syms.h`, `transport_msgs.h`.
- Kernel interfaces: `/proc/kallsyms`, `/sys/module/*/sections/*`, `/proc/sys/...`, debugfs/procfs systemtap endpoints.
- `insert_module()` and permission-check helpers defined elsewhere.

Integration role:
- Security boundary entrypoint: setuid-root executable that does privileged setup, then drops to the invoking uid/gid for `stapio`.
- Also handles cleanup/removal paths and compatibility workarounds for kernel behavior.

Risks:
- Heavy dependence on kernel internal/exported files and semantics.
- Relocation sending intentionally keeps one section file open to pin module references; subtle but important lifetime behavior.
- Uses environment variables for build-tree overrides, but strips them when invoked setuid.
- `send_a_relocation()` copies `reloc` using `STP_MODULE_NAME_LEN - 1`; likely meant `STP_SYMBOL_NAME_LEN - 1`.

Study notes:
- The split between `staprun` and `stapio` is the core architecture: privileged setup first, long-lived I/O as caller uid second.
- Many comments document historical kernel regressions; those are part of the design, not noise.
