# Research: sources/mold/third-party/zstd/contrib/linux-kernel/squashfs-benchmark.sh

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/squashfs-benchmark.sh`
- **Purpose / configuration:** Benchmarks SquashFS creation and readback using a prepared root tree and `mksquashfs`, then reports approximate compression ratio.
- **Integration / risks / notes:** External performance script for filesystem-level evaluation of zstd options. Same caveats as the Btrfs scripts: host-specific paths, `sudo`, and benchmarking-only value.
