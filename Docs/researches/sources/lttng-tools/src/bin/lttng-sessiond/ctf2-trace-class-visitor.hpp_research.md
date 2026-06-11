# Research: sources/lttng-tools/src/bin/lttng-sessiond/ctf2-trace-class-visitor.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ctf2-trace-class-visitor.hpp`
- Purpose: declares the CTF 2 metadata visitor interface.
- Important symbols: `append_metadata_fragment_function` callback type and `ctf2::trace_class_visitor`, a concrete `trace_class_visitor` implementation over trace/clock/stream/event classes.
- Dependencies: trace model headers plus `nlohmann::json` and `std::function`.
- Integration role: decouples metadata generation from output transport by pushing string fragments through an injected callback.
- Risks: callback is the only output channel, so ordering/lifetime guarantees are external; no explicit error channel besides exceptions.
- Study notes: pair with the `.cpp` file to see exact fragment payloads and sequencing.
