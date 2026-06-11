# Research: sources/perfetto/src/trace_processor/util/annotated_callsites.cc

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/annotated_callsites.cc`
- Purpose: annotates stack-profile callsites, especially Android ART/JNI frames, using parent-state propagation and mapping classification.
- Important symbols: `AnnotatedCallsites::GetState`, `Get`, `GetMapType`, `ClassifyMap`; FSM states `kInitial/kEraseLibart/kKeepNext`; JNI trampoline handling via `"art_jni_trampoline"`.
- Dependencies/integration: depends on `TraceProcessorContext`, trace storage tables, string pool, mapping/frame tables; feeds higher-level profiler views with semantic annotations like interpreted/JIT/AOT/common-frame.
- Risks/study notes: heuristics are naming/path based (`/memfd:jit-cache`, `.dex`, `.apk`, `libart.so`, interpreter symbol prefixes), so platform naming changes can silently affect classification.
