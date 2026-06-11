# Research: sources/systemtap/scripts/kprobes_test/stap_gen_code.py

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/scripts/kprobes_test/stap_gen_code.py`
- Purpose: alternative code generator that emits a SystemTap script rather than a native kprobe module, then compiles it into `probe_module.ko`.
- Important symbols/configuration: `gen_files()` emits `probes.stp` with one global and one `probe kernel.function(...).call` per target plus a reporting `probe end`; `gen_module()` runs `stap -g ... -m probe_module`.
- Dependencies: Python 2, installed `stap`, config paths.
- Integration role: SystemTap-based variant of the probe-test generation pipeline.
- Risks/study notes: generated script scales linearly with probe count and may become expensive to compile; build errors are redirected to `build.log` only.
