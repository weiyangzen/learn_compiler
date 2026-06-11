# Research: sources/systemtap/scripts/kprobes_test/gen_code_all.sh

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/scripts/kprobes_test/gen_code_all.sh`
- Purpose: convenience wrapper to generate probe targets from `/proc/kallsyms` and build the kprobe test module.
- Important symbols/configuration: extracts all text symbols excluding module-qualified entries into `probes.current`, then calls `python gen_code.py`.
- Dependencies: readable `/proc/kallsyms`, shell tools, Python 2 environment.
- Integration role: quick-start script for large-scale all-symbol kprobe generation.
- Risks/study notes: extremely aggressive; it produces a module intended to probe a vast set of kernel functions and explicitly warns “if you dare.”
