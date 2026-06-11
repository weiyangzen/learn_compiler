# Research: sources/systemtap/buildrun.cxx

Source group: `group-007645-5248e495df79`
Grouped report: `Docs/researches/groups/group-007645-5248e495df79_research.md`

## `sources/systemtap/buildrun.cxx`
- Purpose: orchestrates build and run steps for multiple runtime modes: kernel modules, Dyninst usermode runtime, and BPF runtime. It also builds auxiliary probe/query modules and optional SystemTap-provided `uprobes`.
- Important symbols:
  - Build path: `compile_pass`, `compile_dyninst`, `uprobes_pass`, `run_make_cmd`, `make_any_make_cmd`, `make_make_cmd`, `make_make_objs_cmd`.
  - Run path: `make_run_command` plus mode-specific helpers `make_kernel_run_command`, `make_dyninst_run_command`, `make_bpf_run_command`.
  - Query helpers: `make_tracequeries`, `make_typequery`, `make_typequery_kmod`, `make_typequery_umod`.
  - Uprobe cache/build helpers: `kernel_built_uprobes`, `make_uprobes`, `get_cached_uprobes`, `set_cached_uprobes`.
  - Makefile/config emitters: `output_autoconf`, `output_exportconf`, `output_dual_exportconf`, `output_either_exportconf`.
- Configuration and build behavior:
  - Sanitizes kbuild environment via `env -u...` and resets `PATH`.
  - Dynamically chooses `EXTRA_CFLAGS` vs `ccflags-y` based on kernel version (`>= 6.15`).
  - Tunes verbosity, `-j` parallelism, disables `ccache`, suppresses BTF/module-signing/objtool issues, injects many kernel compatibility probes into a generated Makefile, and includes a synthesized `stapconf` header.
  - Kernel build path emits a large auto-generated Makefile in `tmpdir`, then invokes kernel kbuild against `s.kernel_build_tree`.
  - BPF run command is delegated to `stapbpf`; kernel runtime uses `staprun`; Dyninst uses `stapdyn`.
- Dependencies and integration role:
  - Tightly coupled to `systemtap_session` configuration: runtime mode, kernel trees/config/exports, tempdir, module naming, verbosity, cache, signing, namespaces, output redirection, and script arguments.
  - Uses `stap_system`/filesystem helpers from `staputil.h` and interacts with translation output from earlier passes (`translated_source`, `symbols_source`, `auxiliary_outputs`).
- Risks and visible sharp edges:
  - The generated Makefile logic is highly version-sensitive and accumulates many one-off workarounds; regression risk is concentrated in kernel-version conditionals and feature-detection snippets.
  - Command construction relies on string concatenation into make variables/flags; quoting is handled unevenly and called out in comments (`need make-quoting?`, `XXX right quoting?`).
  - `thread::hardware_concurrency()` is used heuristically for `-j`; RLIMIT_NPROC mitigation is only a rough bound.
  - `make_typequery` header validation looks odd: when `regexp_match` succeeds on an apparently safe header pattern, it warns “skipping malformed”; that inversion is suspicious from the visible code.
  - BPF runtime command explicitly omits module arguments (`globalopts`) with a FIXME, so runtime parity differs from kernel/dyninst modes.
- Study notes:
  - The file mixes three concerns: build command synthesis, generated compatibility headers/Makefiles, and runtime launcher command synthesis.
  - The autoconf/exportconf section is effectively a compatibility database for kernel API drift; it is long but structurally repetitive.
  - For ABI/build tooling research, the key artifacts are the generated kbuild Makefile, `stapconf` header aggregation, and the runtime launcher command lines.
