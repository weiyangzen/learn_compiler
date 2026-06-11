# Research: sources/perfetto/python/perfetto/protos/perfetto/trace/perfetto_trace_pb2.pyi

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/perfetto/python/perfetto/protos/perfetto/trace/perfetto_trace_pb2.pyi`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/perfetto/python/perfetto/protos/perfetto/trace/perfetto_trace_pb2.pyi/chunk-285fc98a99e8-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/perfetto/python/perfetto/protos/perfetto/trace/perfetto_trace_pb2.pyi/chunk-285fc98a99e8-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/perfetto/python/perfetto/protos/perfetto/trace/perfetto_trace_pb2.pyi/chunk-285fc98a99e8-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/perfetto/python/perfetto/protos/perfetto/trace/perfetto_trace_pb2.pyi/chunk-285fc98a99e8-00004-of-00005_research.md` |
| 5 | 1048576-1173023 | `Docs/researches/chunks/sources/perfetto/python/perfetto/protos/perfetto/trace/perfetto_trace_pb2.pyi/chunk-285fc98a99e8-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-285fc98a99e8-00001-of-00005`

## `sources/perfetto/python/perfetto/protos/perfetto/trace/perfetto_trace_pb2.pyi`

Partial Python type stub for Perfetto trace protobuf bindings. This chunk defines exported enum wrappers, module-level enum constants, and many `_message.Message` subclasses that describe Perfetto tracing configuration and descriptor schemas. It is generated-style `.pyi` surface, not runtime implementation.

Purpose:
- Provides static typing for generated protobuf module `perfetto_trace_pb2`.
- Models Perfetto trace configuration objects such as `TraceConfig`, `DataSourceConfig`, `FtraceConfig`, `PerfEventConfig`, `HeapprofdConfig`, `SysStatsConfig`, and many Android/Chrome/GPU tracing configs.
- Exposes large enum vocabularies for Android stats atoms, ftrace parse status/clock values, clocks, log levels, GPU units/groups, perf counters, buffer policies, and tracing modes.

Important symbols:
- Global `DESCRIPTOR: _descriptor.FileDescriptor` is the protobuf file descriptor entry point.
- Enum wrappers inherit from `int` with `_enum_type_wrapper.EnumTypeWrapper`, matching protobuf Python enum behavior.
- `AtomId` is very large and maps Android statsd atom names into typed constants.
- `MeminfoCounters` and `VmstatCounters` enumerate Linux memory/vmstat counters used by `SysStatsConfig`.
- `DataSourceDescriptor` describes producer-advertised data source capabilities, including `VmProgram`, GPU counter, track event, and ftrace descriptors.
- `DataSourceConfig` is the main per-source config union-like message. Visible fields cover ftrace, process stats, sys stats, heapprofd, Java hprof, Android power/log, GPU, perf events, Chrome/V8, ETW, QNX, journald, and test configs.
- `TraceConfig` begins the top-level trace session config, with visible fields for buffers, data sources, duration, guardrails, output file behavior, triggers, compression, UUIDs, filters, priority, flush behavior, multi-machine tracing, and notes.
- `TraceConfig.BufferConfig` starts near the end of the chunk and defines buffer sizing/fill behavior plus experimental buffer modes.

Dependencies:
- Depends on `google.protobuf` internals: `containers`, `enum_type_wrapper`, `python_message`, `descriptor`, and `message`.
- Uses `collections.abc.Iterable`/`Mapping` and typing helpers for constructor type signatures.
- Message fields use protobuf container types such as `RepeatedScalarFieldContainer` and `RepeatedCompositeFieldContainer`.

Integration role:
- This file is the typed Python API boundary for Perfetto protobuf users. Python code can construct configs like `TraceConfig(data_sources=[...])`, `FtraceConfig(ftrace_events=[...])`, or `PerfEventConfig(timebase=...)` with type checker support.
- Nested message classes mirror protobuf nesting, so callers must use qualified symbols such as `FtraceConfig.KprobeEvent`, `PerfEvents.Timebase`, or `GpuCounterConfig.InstrumentedSamplingConfig.ActivityNameFilter`.
- Field number constants preserve protobuf wire-schema identity for generated message reflection and compatibility checks.

Risks:
- This is a generated stub: manual edits would likely be overwritten and could desynchronize static types from runtime `perfetto_trace_pb2.py`.
- The file relies on protobuf internal modules, so protobuf package version changes can affect typing/runtime expectations.
- Several configs expose high-impact tracing options: ftrace/kprobe/function graph settings, perf raw events, heap profiling, process scanning, system logs, packet tracing, and guardrail controls. Incorrect configs can increase overhead, collect sensitive data, or fail on unsupported platforms.
- The chunk is incomplete; `TraceConfig.BufferConfig.__init__` is cut off, and later message definitions may add important top-level trace fields or packet payload schemas not visible here.

Study notes:
- Treat this as schema surface, not business logic. The key learning path is understanding how `TraceConfig` contains repeated `DataSourceConfig`, and each data source selects one specialized config message.
- Pay attention to enum defaults ending in `UNSPECIFIED`/`UNKNOWN`; generated protobuf code often maps absent enum fields to zero-valued defaults.
- Repeated fields are protobuf containers, not plain lists after construction.
- Constructor signatures accept either message instances or mappings for composite fields, which is useful for ergonomic config construction but can hide schema mistakes until protobuf validation/serialization.

### Chunk 2: `chunk-285fc98a99e8-00002-of-00005`

## `sources/perfetto/python/perfetto/protos/perfetto/trace/perfetto_trace_pb2.pyi`

This chunk is a generated Python typing stub for Perfetto trace protobuf messages. It exposes `_message.Message` subclasses, enum wrappers, field-number constants, typed fields, and constructor signatures for trace configuration, trace metadata, Android/Winscope/Chrome/V8/ETW/ftrace packet payloads, and protobuf descriptor support. It is not implementation logic itself, but it is ABI/schema-relevant because field names, numeric field constants, enum symbols, and nested message shapes define how Python code type-checks and constructs serialized Perfetto trace data.

Important visible symbols include `TraceConfig` and nested configuration messages for buffers, data sources, guardrails, triggers, trace filtering, Android reporting, flush modes, UUIDs, session semaphores, and notes. Runtime trace health is represented by `TraceStats`, with nested `BufferStats`, `WriterStats`, `FilterStats`, and `FinalFlushOutcome`; notable ABI/diagnostic fields include `abi_violations`, packet loss, discarded chunks/patches, flush counters, and final flush state. System and metadata records include `Utsname`, `SystemInfo`, `TraceAttributes`, `AndroidAflags`, package/user lists, system properties, and Chrome benchmark/background tracing metadata.

A large visible section models Android graphics and window tracing: `FrameTimelineEvent`, `GraphicsFrameEvent`, `LayersTraceFileProto`, `LayersSnapshotProto`, `LayersPatchProto`, `LayerProto`, `TransactionTraceFile`, `TransactionTraceEntry`, `TransactionState`, `LayerState`, and `DisplayState`. These types encode SurfaceFlinger/layer state, transactions, display transforms, regions, buffers, frame timing, jank enums, fences, blur/corner/shadow settings, trusted overlay state, and input-window metadata. For study, `LayerState.what` plus `ChangesLsb`/`ChangesMsb` and `flags`/`mask` are key because they indicate which fields in a transaction are meaningful.

The chunk also defines Chrome/V8 trace payloads: `ChromeEventBundle`, `ChromeTraceEvent`, `ChromeTracedValue`, metadata packets, string table entries, triggers, and V8 interned strings/scripts/functions/isolates plus code records such as `V8JsCode`, `V8InternalCode`, `V8WasmCode`, `V8RegExpCode`, and `V8CodeMove`. These are relevant to binary/tooling workflows because they carry instruction addresses, code sizes, machine-code bytes, bytecode blobs, source-position encodings, isolate ids, script ids, and JIT tier enums.

Windows ETW and Linux/Android ftrace event schemas are also visible. ETW types include context switches, ready-thread events, memory info, file I/O, disk I/O, stack walks, and bundles. Ftrace types include Android filesystem reads/writes/fsync, binder transactions/locks/commands, block I/O lifecycle events, cgroup lifecycle events, clock changes, CMA allocation, memory compaction, CPU hotplug, devfreq, DMA fences/heaps, and DPU tracing events. These classes are mostly flat records with kernel-derived integer/string fields and no validation logic in the stub.

Dependencies are the protobuf Python runtime typing surface: `_message.Message`, `_containers` repeated/map containers, `_enum_type_wrapper.EnumTypeWrapper`, `_python_message._ExtensionDict`, `_Optional`, `_Union`, `_Iterable`, `_Mapping`, and `_ClassVar`. Constructors accept either concrete nested message instances or mappings for composite fields, and enum parameters often accept either enum values or strings.

Integration role: downstream Python code imports this stub alongside the generated `perfetto_trace_pb2.py` module to get static type information for constructing, parsing, and inspecting Perfetto trace protos. Repeated fields use protobuf container types, map fields use scalar/message maps, and `*_FIELD_NUMBER` constants preserve schema-level access for reflection or compatibility-sensitive code.

Risks: this is generated schema surface, so manual edits would be brittle and likely overwritten. Type hints do not enforce runtime semantic constraints such as oneof exclusivity, valid timestamp domains, enum compatibility with platform versions, or consistency between parallel repeated fields like ids/timestamps/lengths. Many fields are raw `int`, `bytes`, or `str` even when they represent bitmasks, addresses, encoded machine code, file paths, or kernel enums; consumers must preserve unsigned-width and platform-specific meaning themselves. Because this is a partial chunk, top-level imports, earlier enum definitions, later message continuations, and actual descriptor registration are not visible here.

### Chunk 3: `chunk-285fc98a99e8-00003-of-00005`

## `sources/perfetto/python/perfetto/protos/perfetto/trace/perfetto_trace_pb2.pyi`

This chunk is a generated Python type stub for Perfetto trace protobuf messages, specifically a large portion of ftrace event message types. It exposes static typing for `_message.Message` subclasses: field names, `*_FIELD_NUMBER` constants, constructor keyword parameters, nested message/enum types, and protobuf repeated-field container types. The chunk starts mid-file around DPU/DRM display events and ends mid-definition in V4L2 buffer events, so this is only a partial view.

Important symbols are the many `*FtraceEvent` classes representing kernel tracepoint payload schemas. Visible domains include DPU/DRM display, DWC3 USB gadget, ext4 and f2fs filesystem operations, fastRPC/ION/DMA/IOMMU memory allocation, fences/sync, generic ftrace/kprobe events, hypervisor/KVM/Trusty calls, I2C/SMBus, IRQ/softirq/timers, KGSL/Mali/MDP/SDE GPU/display events, scheduler/process lifecycle, syscall enter/exit, networking, thermal, SCSI/UFS, and V4L2 buffer events. `GenericFtraceEvent` is notable because it provides a dynamic fallback shape with repeated `Field` entries carrying string, signed, and unsigned values. `KprobeEvent` defines a nested enum `KprobeType` with begin/end/instant variants.

There is no runtime logic in this chunk; configuration is schema-like. The `__slots__`, field attributes, constructor signatures, and `*_FIELD_NUMBER` constants mirror protobuf descriptors. Some generated signatures use `**kwargs` where proto fields would collide with Python reserved words or awkward names, such as `FROM_FIELD_NUMBER` without a direct `from` parameter in classes like `Ext4FindDelallocRangeFtraceEvent`, `Ext4RemoveBlocksFtraceEvent`, `F2fsTruncateBlocksEnterFtraceEvent`, and `IommuIdmapFtraceEvent`.

Dependencies are protobuf typing/runtime helpers: `_message.Message`, `_containers.RepeatedCompositeFieldContainer`, `_containers.RepeatedScalarFieldContainer`, `_enum_type_wrapper.EnumTypeWrapper`, plus typing helpers such as `_Optional`, `_Iterable`, `_Union`, `_Mapping`, and `_ClassVar`. Integration-wise, this file is consumed by Python type checkers and IDEs for the generated `perfetto_trace_pb2` module; actual serialization/parsing behavior is not visible here.

Risks and study notes: treat this as generated ABI/schema surface, not hand-authored code. Field names and field numbers are compatibility-sensitive. Many fields are plain `int` even when semantically addresses, flags, counters, timestamps, enum-like values, or booleans, so callers need domain knowledge from the source proto/tracepoint. Several names shadow Python builtins or common identifiers (`type`, `str`, `len`, `min`, `max`, `id`), which is legal but can hurt readability. Bytes fields such as command buffers, SCSI commands, and I2C payloads must stay distinct from string fields. Since this is a partial stub view, relationships to enclosing trace packet messages or oneof dispatch fields should not be inferred from this chunk alone.

### Chunk 4: `chunk-285fc98a99e8-00004-of-00005`

## `sources/perfetto/python/perfetto/protos/perfetto/trace/perfetto_trace_pb2.pyi`

**Purpose:** This chunk is a generated Python type stub for Perfetto trace protobuf messages. It exposes static typing for runtime classes in `perfetto_trace_pb2.py`, especially kernel ftrace, GPU, Vulkan, Chrome track-event, interned-data, symbolization, and compositor scheduling schemas. It contains declarations only: no executable parsing or serialization logic is visible here.

**Important symbols/configuration:** The central visible type is `FtraceEvent`, a large protobuf message with common metadata fields (`timestamp`, `pid`, `common_flags`) plus hundreds of typed event payload fields such as scheduler, block I/O, ext4/f2fs, binder, KVM, DRM, virtio, memory reclaim, timers, USB DWC3, hypervisor, and display/GPU vendor events. Nearby concrete event messages include `VirtioGpuCmdQueueFtraceEvent`, `VirtioVideoResourceQueueFtraceEvent`, `MmVmscan*`, `MmShrinkSlab*`, and `Workqueue*`. `FtraceStats`, `FtraceCpuStats`, `FtraceKprobeStats`, and `FtraceEventBundle` model collection health, per-CPU event bundles, compact scheduler encoding, parse errors, generic event descriptors, and `broken_abi_trace_page` bytes.

The later chunk defines higher-level trace payload schemas: GPU frequency/counters/logs/render stages, Vulkan API and memory events, interned strings, mappings, frames, callstacks, symbol tables, debug annotations, log messages, Chrome compositor state, begin-frame state, frame reporting, latency info, screenshots, and `TrackEvent`. `InternedData` aggregates intern tables for event categories, names, source locations, mappings, frames, callstacks, Vulkan keys, GPU specs, V8 metadata, protolog/viewcapture strings, and GPU counter descriptors.

**Dependencies:** All classes inherit `_message.Message` and use protobuf typing helpers: `_containers.RepeatedCompositeFieldContainer`, `_containers.RepeatedScalarFieldContainer`, `_Optional`, `_Union`, `_Iterable`, `_Mapping`, `_ClassVar`, `_enum_type_wrapper.EnumTypeWrapper`, and `_python_message._ExtensionDict`. Many visible fields reference message or enum types declared outside this chunk, such as `PrintFtraceEvent`, `FtraceClock`, `FtraceParseStatus`, `GpuCounterDescriptor`, `NetworkPacketContext`, V8 interned types, and several Chrome/Perfetto enums.

**Integration role:** This file is the Python typing surface for Perfetto trace protobuf ABI. Downstream Python code can construct, inspect, and type-check trace packet fields without hand-written schema classes. Field number constants such as `TIMESTAMP_FIELD_NUMBER` and repeated container types preserve the generated protobuf contract, while interned IDs (`iid`, `*_iid`) connect compact trace events to shared string/symbol tables.

**Risks:** This is generated code, so manual edits are likely to be overwritten and may desynchronize from the `.proto` source or runtime `*_pb2.py`. Field numbers are ABI-relevant; renaming, removing, or reusing them would break binary trace compatibility. The stub exposes many optional constructor arguments, but protobuf presence/default semantics are not fully explained by the `.pyi`. Some names intentionally preserve schema quirks, for example `did_perform_impl_side_invalidaion`, and should not be “corrected” locally. The huge `FtraceEvent.__init__` and `__slots__` surface can stress type checkers and makes accidental wrong-field usage easy.

**Study notes:** Treat this as schema documentation rather than implementation. For ftrace analysis, start with `FtraceEventBundle.event -> FtraceEvent` and then inspect the specific payload field that is set. For compact scheduler traces, study `FtraceEventBundle.CompactSched` and its intern table. For symbolization, follow `InternedString`, `Mapping`, `Frame`, `Callstack`, `SourceLocation`, and `ModuleSymbols`. For Chrome/track events, focus on `TrackEvent`, `InternedData`, `DebugAnnotation`, and the Chrome-specific nested messages.

### Chunk 5: `chunk-285fc98a99e8-00005-of-00005`

## `sources/perfetto/python/perfetto/protos/perfetto/trace/perfetto_trace_pb2.pyi`

**Purpose:** This chunk is a generated Python typing stub for Perfetto trace protobuf messages. It exposes `google.protobuf` message classes, enum wrappers, field-number constants, field attributes, and typed `__init__` signatures so Python code can construct and type-check Perfetto trace packets without reading `.proto` definitions directly.

**Important symbols/configuration:** The central visible symbols are `TracePacket` and `Trace`. `Trace` contains repeated `TracePacket`; `TracePacket` is the wide envelope for nearly all trace payload kinds, including track events, process/thread descriptors, CPU/GPU/system stats, profiling packets, heap graphs, Android power data, service events, journald events, compressed packets, and test payloads. Field-number constants like `TIMESTAMP_FIELD_NUMBER` and `TRACE_PACKET_DEFAULTS_FIELD_NUMBER` are ABI-relevant because they correspond to protobuf wire tags.

Major visible data groups include memory/profiling (`MemoryTrackerSnapshot`, `HeapGraph`, `ProfilePacket`, `StreamingAllocation`, `PerfSample`, `SmapsPacket`, `ProcessStats`), system topology/stats (`ProcessTree`, `SysStats`, `CpuInfo`, `GpuInfo`, `InterruptInfo`), power/energy (`BatteryCounters`, `PowerRails`, `AndroidEnergyEstimationBreakdown`, `EntityStateResidency`), descriptors/defaults (`TrackDescriptor`, `ProcessDescriptor`, `ThreadDescriptor`, `CounterDescriptor`, `TracePacketDefaults`), translation/deobfuscation (`TranslationTable`, `DeobfuscationMapping`, `ObfuscatedClass`), and test/VM support (`TestEvent`, `TracePacket.ProtoVms`).

**Dependencies:** All classes inherit `_message.Message`; repeated fields use `_containers.RepeatedCompositeFieldContainer` or `_containers.RepeatedScalarFieldContainer`; maps use `_containers.ScalarMap`; enums use `_enum_type_wrapper.EnumTypeWrapper`. Many constructor annotations reference message types not defined in this chunk, such as `TrackEvent`, `ClockSnapshot`, `TraceConfig`, `FrameTimelineEvent`, `V8CodeDefaults`, and others, so this is only a partial view of the complete stub.

**Integration role:** This file is the Python type surface for serialized Perfetto trace data. Consumers likely import these classes from `perfetto_trace_pb2` at runtime and use this `.pyi` for editor/type-checker awareness. The envelope-style `TracePacket` integrates many independent trace domains into one protobuf stream, while `InternedString`, defaults, sequence flags, and descriptor packets support compact incremental encoding across packet sequences.

**Risks:** This appears generated; manual edits are fragile and can diverge from the runtime `.py` or upstream `.proto`. The stub exposes field presence poorly for scalar proto fields: many attributes are typed as always present even though wire data may omit them and protobuf defaults apply. Several structures use parallel repeated scalar arrays, such as `StreamingAllocation`, `StreamingFree`, and `PackedSmaps`; callers must preserve matching lengths themselves. Recursive structures are visible in `TracePacket.ProtoVms.Instance.state: TracePacket`, which can be expensive or confusing for traversal code. The visible `ChromeHistorgramTranslationTable` spelling looks like a generated symbol typo that consumers must treat as API if it matches runtime.

**Study notes:** Treat `*_FIELD_NUMBER` constants as schema compatibility anchors. For analysis tooling, start from `Trace.packet[]`, then inspect each `TracePacket` payload field and descriptor/default state. Pay special attention to interned IDs, delta fields, and `continued`/`index` markers in heap/profile packets because they imply multi-packet reconstruction rather than standalone records.
