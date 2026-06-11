# Research: sources/perfetto/src/trace_processor/plugins/experimental_annotated_stack/experimental_annotated_stack.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/experimental_annotated_stack/experimental_annotated_stack.cc`
Implements `experimental_annotated_callstack(callsite_id)`, walking the callsite parent chain and annotating frames based on mapping classification and a small FSM for ART/JNI/libart cleanup. Important symbols are `ClassifyMap`, `MapType`, FSM states `kInitial/kEraseLibart/kKeepNext`, and generated `ExperimentalAnnotatedCallstackTable`; risks are heuristic Android-specific classification and reliance on stable frame names like `art_jni_trampoline`.
