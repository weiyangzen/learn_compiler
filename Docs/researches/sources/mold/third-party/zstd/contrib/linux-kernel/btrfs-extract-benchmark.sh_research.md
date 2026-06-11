# Research: sources/mold/third-party/zstd/contrib/linux-kernel/btrfs-extract-benchmark.sh

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/btrfs-extract-benchmark.sh`
- **Purpose / configuration:** Similar to the previous script, but benchmarks copying and extracting a Linux tarball on Btrfs, then reports compressed ratios before and after extraction and times a readback.
- **Integration / risks / notes:** Another external storage/filesystem benchmark script for evaluating zstd compression in realistic kernel/filesystem scenarios. Same portability risks: fixed device/path assumptions and dependence on privileged host setup.
