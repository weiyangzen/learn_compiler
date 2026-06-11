# Research: sources/perfetto/src/traced/probes/common/cpu_freq_info_for_testing.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/common/cpu_freq_info_for_testing.h`
Defines the thin test helper that owns a `base::TmpDirTree` and materializes a `CpuFreqInfo` instance against it. Important dependency is `src/base/test/tmp_dir_tree.h`. Study note: this helper encodes Android-like little/big core fixtures, so tests reflect expected mobile layouts more than generic Linux ones.
