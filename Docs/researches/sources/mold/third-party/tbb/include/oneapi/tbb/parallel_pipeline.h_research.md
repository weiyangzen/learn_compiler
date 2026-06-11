# Research: sources/mold/third-party/tbb/include/oneapi/tbb/parallel_pipeline.h

Source group: `group-007403-78fc811e4af0`
Grouped report: `Docs/researches/groups/group-007403-78fc811e4af0_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_pipeline.h`

Purpose: public pipeline algorithm API based on type-safe filter composition.

Important symbols/configuration:
- `filter_mode` enum: `parallel`, `serial_in_order`, `serial_out_of_order`.
- `filter<InputType, OutputType>` wraps a `filter_node_ptr` chain and supports construction from a body plus mode.
- `make_filter(...)` creates typed filters, with an overload deducing `filter_input<Body>` / `filter_output<Body>`.
- `operator&` composes adjacent filters into a new chain.
- `parallel_pipeline(max_tokens, filter_chain[, context])` executes the composed chain; variadic overload composes filters on the fly.

Dependencies/integration:
- Uses internal pipeline filter machinery from `detail/_pipeline_filters.h`.
- Actual execution is delegated to exported runtime function `r1::parallel_pipeline(task_group_context&, size_t, const d1::filter_node&)`.
- Uses `task_group_context` for cancellation/lifetime control.

Risks:
- Default-constructed filters are invalid in composition; assertions enforce this.
- The visible API is value-semantics over internal heap-allocated nodes, so performance/lifetime depend on `filter_node_ptr` behavior defined elsewhere.
- Behavior of serial vs out-of-order processing is encoded as flag bits from `base_filter`.

Study notes:
- This header is intentionally thin: most interesting behavior is in `_pipeline_filters.h` and the runtime entry point.
- The template deduction guide makes `filter(mode, body)` usable directly in C++17+.
