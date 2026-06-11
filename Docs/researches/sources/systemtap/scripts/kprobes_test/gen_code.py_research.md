# Research: sources/systemtap/scripts/kprobes_test/gen_code.py

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/scripts/kprobes_test/gen_code.py`
- Purpose: generates a kernel kprobe test module source fragment and Makefile, then builds the module against the running kernel.
- Important symbols/configuration: `gen_files()` writes `kprobe_defs.h` with one `kp_data` entry per target symbol and emits a simple `Makefile`; `gen_module()` reads `probes.current`, cleans entries, generates files, and runs kernel-module build.
- Dependencies: Python 2, kernel build tree in `/lib/modules/<release>/build`, and config options from `config_opts.py`.
- Integration role: build step for the kprobes test harness’s native-module mode.
- Risks/study notes: clears several environment variables before build to avoid Kbuild interference; generated `Makefile` is minimal and fixed to `kprobe_module.o`.
