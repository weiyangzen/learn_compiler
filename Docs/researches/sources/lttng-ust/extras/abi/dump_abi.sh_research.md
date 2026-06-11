# Research: sources/lttng-ust/extras/abi/dump_abi.sh

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/extras/abi/dump_abi.sh`
Purpose: dumps ABI XML for shared libraries under an input directory. Key behavior: loops over `liblttng-ust*.so.?`, runs `abidw` with `--annotate` and `--no-corpus-path`, then strips the current working directory from output via `sed -i`. Dependencies are `bash`, `abidw`, `sed`; risks are the single-digit soname glob, GNU-style `sed -i`, and dependence on being run from a path worth scrubbing.
