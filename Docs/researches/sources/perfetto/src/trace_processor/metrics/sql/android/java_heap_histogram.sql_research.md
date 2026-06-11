# Research: sources/perfetto/src/trace_processor/metrics/sql/android/java_heap_histogram.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/java_heap_histogram.sql`
Constructs Java heap histograms by class and a derived “special class” category tree, then serializes per-process samples. Main objects are `android_special_classes`, `heap_obj_histograms`, two proto-building CTEs, and `java_heap_histogram_output`; dependencies include `android.memory.heap_graph.class_relationship`, `heap_graph_object`, `heap_graph_class`, and process metadata. Integration role is histogram-style object-count/size reporting; risks/study notes: category assignment is ancestor-name based, and the metric uses KB units with reachability tracked separately.
