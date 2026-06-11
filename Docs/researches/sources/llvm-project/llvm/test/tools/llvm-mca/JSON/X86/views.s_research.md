# Research: sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/views.s

Source group: `group-007066-c73bdaf16d42`
Grouped report: `Docs/researches/groups/group-007066-c73bdaf16d42_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/views.s`
- Purpose: baseline JSON test for a single implicit code region containing four independent `add` instructions on Haswell x86.
- Important symbols/configuration: same JSON normalization flow as above, with `--timeline-max-iterations=1 --timeline --all-stats --all-views`. No `LLVM-MCA-BEGIN/END` markers appear, so the test expects one unnamed region.
- Dependencies: `llvm-mca`, `FileCheck`, `%python`, and the Haswell scheduling model. The expected JSON covers the same top-level schema as the multi-region tests.
- Integration role: serves as the simplest end-to-end contract for MCA JSON view emission: one region, empty name, four instructions, resource pressure, summary, and timeline present.
- Risks: even this simple test is brittle because it locks exact floating-point values and resource indices. It also implicitly depends on the default iteration count used by `llvm-mca`, since summary counts show 100 iterations even though timeline is capped to 1 iteration of display.
- Study notes: this is the cleanest file for learning the JSON schema before looking at named-region or anonymous-multi-region variants.
