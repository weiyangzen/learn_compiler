# Research: sources/llvm-project/llvm/test/tools/obj2yaml/XCOFF/truncated-file-header.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/XCOFF/truncated-file-header.yaml`
Purpose: single-purpose regression that `obj2yaml` rejects a truncated XCOFF file header. Dependency: external binary fixture `Inputs/aix_xcoff_truncated_file_header.o`. Integration role: smoke test for top-level file-size validation. Study note: minimal test, but it anchors an important first-read failure message.
