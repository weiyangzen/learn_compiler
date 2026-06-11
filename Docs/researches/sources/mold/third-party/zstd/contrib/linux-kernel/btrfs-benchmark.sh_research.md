# Research: sources/mold/third-party/zstd/contrib/linux-kernel/btrfs-benchmark.sh

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/btrfs-benchmark.sh`
- **Purpose / configuration:** Benchmark script for measuring Btrfs compression/decompression by repeatedly copying the Silesia corpus to a mounted Btrfs filesystem, reporting approximate ratio via `df`/`du`, then timing a tar readback.
- **Integration / risks / notes:** External performance experiment, not build logic. It documents historical zstd-vs-zlib/lzo results and expected invocation style via Btrfs mount options. Risk is environment specificity: hard-coded `/dev/sda3`, `/mnt/btrfs`, `sudo`, and benchmark corpus paths.
