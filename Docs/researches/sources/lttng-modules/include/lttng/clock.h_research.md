# Research: sources/lttng-modules/include/lttng/clock.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/clock.h`
- Declares the plugin interface for registering a trace clock implementation with LTTng.
- `struct lttng_trace_clock` requires callbacks for `read64`, `freq`, `uuid`, `name`, and `description`. `LTTNG_MODULES_UUID_STR_LEN` is fixed at 37, implying space for a UUID string plus terminator.
- Two registration functions, `lttng_clock_register_plugin(...)` and `lttng_clock_unregister_plugin(...)`, take both the clock vtable and the owning `struct module *`.
- Integration role is abstraction of timestamp source and metadata identification away from the core tracer.
- Risks/study notes: plugin lifetime and module ownership are the key concerns. The header only defines the contract, so the callback semantics and error handling have to be studied in the implementation.
