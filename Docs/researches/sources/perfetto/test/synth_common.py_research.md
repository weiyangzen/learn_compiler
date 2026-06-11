# Research: sources/perfetto/test/synth_common.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/synth_common.py`
- Purpose: shared synthetic-trace construction library for many trace-processor tests.
- Important symbols: time helpers `ms_to_ns`/`s_to_ns`, compatibility helper `get_message_class`, large `Trace` builder with methods for ftrace, process tree, atrace, track events, frame timeline, GPU, power, binder, etc., plus `create_trace()` which loads descriptors dynamically.
- Dependencies/integration: depends on Python protobuf reflection (`descriptor_pool`, `message_factory`) and external descriptor-set files passed on the command line; nearly all synthetic `.py` traces in this subset build on it.
- Risks/study notes: API is broad and stateful via `self.packet`; call ordering matters because many helpers append to the current packet. Some methods use mutable default arguments (`[]`, `{}`), which is a Python smell even if harmless here because they are only iterated.
