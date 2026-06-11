# Research: sources/mold/third-party/zstd/contrib/linux-kernel/test/macro-test.sh

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/macro-test.sh`
- **Purpose / configuration:** Grep-based regression script ensuring that `freestanding.py` fully removed or resolved a fixed set of macros from generated headers and sources.
- **Integration / risks / notes:** This is a sanity check on source transformation quality rather than runtime behavior. It guards against partially-resolved conditional compilation leaking into the kernel port. Risk is false positives/negatives because it is raw text search.
