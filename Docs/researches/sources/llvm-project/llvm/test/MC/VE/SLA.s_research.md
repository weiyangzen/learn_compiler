# Research: sources/llvm-project/llvm/test/MC/VE/SLA.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/SLA.s`
Scalar left-arithmetic-shift family for word `.sx/.zx` and long, using register, immediate, and parenthesized literal sources with shift counts up to `127`. Role is locking down shift-count encoding and signedness mode bits. Risk/study note: VE uses the same common boundary counts `63/64/127` across shift files to catch width-boundary handling.
