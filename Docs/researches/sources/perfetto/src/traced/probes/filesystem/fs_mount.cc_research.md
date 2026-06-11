# Research: sources/perfetto/src/traced/probes/filesystem/fs_mount.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/fs_mount.cc`
Parses mount-point listings from `/proc/mounts`-style files into a `multimap<BlockDeviceID, std::string>` keyed by `stat(mountpoint).st_dev`. It reads the file wholesale, tokenizes each line on spaces, extracts the second field as mountpoint, and ignores malformed or unstatable lines. Integration role is device-to-mountpoint resolution for inode mapping; risk is simplistic parsing that assumes unescaped space-free mountpoint tokens.
