# Research: sources/lttng-tools/src/bin/lttng-sessiond/context-configuration.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/lttng-tools/src/bin/lttng-sessiond/consumer.cpp`
- Purpose: implements the sessiond-side transport/control layer for consumer daemons: socket lifecycle, message marshalling, fd passing, trace-chunk operations, metadata/channel commands, relayd hookup, and newer bulk memory-usage/reclamation requests.
- Important symbols: `consumer_request()` is the C++ exception-throwing request/reply helper; `consumer_socket_send/recv()` invalidate dead fds on I/O failure; `consumer_init_*_comm_msg()` populate ABI structs; `consumer_create_trace_chunk()` / `consumer_close_trace_chunk()` / `consumer_trace_chunk_exists()` drive trace-chunk protocol; `lsc::get_channels_memory_usage()` and `lsc::reclaim_channels_memory()` parse packed reply payloads with `binary_view`.
- Dependencies: heavy coupling to `lttcomm_consumer_msg` protocol structs, `lttng_trace_chunk`, relayd APIs, URCU hash/list iteration, global sessiond consumer fds/locks, and `health_code_update()` heartbeat instrumentation.
- Integration role: this is the boundary between high-level session/orchestrator logic and the consumer daemon ABI; most domain runtime operations eventually translate into one of these commands.
- Risks: many functions require caller-held socket locks or RCU read locks and only assert that discipline; protocol parsing assumes reply ordering/grouping by channel key; `consumer_copy_sockets()` reuses `fd_ptr` and lock pointers across outputs, so lifetime assumptions are non-local; network URI path sanitization only blocks `"../"` substring, not broader normalization issues.
- Study notes: read alongside the consumer protocol struct definitions and caller sites in UST/kernel orchestrators; the newer vector-returning APIs are the clearest examples of the modern C++ wrapper style layered over legacy C transport.

## `sources/lttng-tools/src/bin/lttng-sessiond/consumer.hpp`
- Purpose: declares the consumer transport model and public sessiond-side consumer API.
- Important symbols: `consumer_socket` stores an fd pointer plus external mutex, registration flags, and hashtable node; `consumer_data` owns global consumer process state; `consumer_output` models local vs network destinations and reference-counted socket sets; `lttng::sessiond::consumer::{channel_memory_usage, stream_memory_reclamation_result_group}` define typed results for newer memory-management commands.
- Dependencies: `consumer-destination-type.hpp`, `recording-channel-configuration.hpp`, URCU refs, `lttng_uri`, consumer protocol structs from included LTTng headers, and nonstd optional.
- Integration role: exposes the stable interface used by session/orchestrator code to create/copy outputs, emit commands, manage sockets, and query memory/runtime state.
- Risks: ownership is subtle because `consumer_socket::fd_ptr` and `lock` are borrowed, not owned; `consumer_output` mixes C-style unions/bitfields with C++ refcount semantics; `max_constexpr` exists only to satisfy a C++11-era constexpr limitation.
- Study notes: use this as the map for `consumer.cpp`; note which calls require lock/RCU discipline from comments rather than type-level enforcement.

## `sources/lttng-tools/src/bin/lttng-sessiond/context-configuration.cpp`
- Purpose: implements the typed configuration layer for channel contexts from public `lttng_event_context` input.
- Important symbols: `event_context_type_to_context_configuration_type()` is the full enum mapping; `make_context_configuration_from_event_context()` selects `simple_context_configuration`, `perf_counter_context_configuration`, or `app_context_configuration`.
- Dependencies: public `lttng/event.h` ABI, `common/make-unique.hpp`, and exception helpers.
- Integration role: converts client-facing context requests into durable config objects owned by session configuration instead of manipulating older ad hoc context lists.
- Risks: equality downcasts via `static_cast` and therefore assumes caller compared `context_type` first, which `context_configuration::operator==` does; new `lttng_event_context_type` values must be added in both mapping and factory or they throw.
- Study notes: this file is the concrete bridge from ctl ABI to the newer config object model introduced elsewhere in subset A.

## `sources/lttng-tools/src/bin/lttng-sessiond/consumer.hpp`
- Purpose: defines the context configuration class hierarchy and formatters used by the new config layer.
- Important symbols: `context_configuration::type` enumerates normalized context kinds; derived classes capture no-extra-data, perf-counter, and application-context cases; `make_context_configuration_from_event_context()` is the construction entry point; `fmt::formatter` specializations provide structured logging.
- Dependencies: `common/exception.hpp`, `common/format.hpp`, `lttng/event.h`, `std::unique_ptr`, and optional/string support.
- Integration role: gives channels a typed, comparable representation of attached contexts, suitable for config diffing and orchestrator synchronization.
- Risks: move/copy are disabled, so all ownership is heap-based via `uptr`; formatter output and enum list must track future type additions manually.
- Study notes: compare with old `context.hpp/context.cpp`, which are now effectively stubs, to see the architectural replacement.

## `sources/lttng-tools/src/bin/lttng-sessiond/context.cpp`
- Purpose: placeholder translation unit documenting removal of legacy `context_ust_add()`.
- Important symbols: none beyond the comment.
- Dependencies: none visible besides the source file itself.
- Integration role: preserves the file path/build target while signaling that context handling moved into the configuration layer.
- Risks: callers expecting old behavior must already have been migrated; this file provides no compatibility shim.
- Study notes: treat as a migration marker rather than executable logic.

## `sources/lttng-tools/src/bin/lttng-sessiond/context.hpp`
- Purpose: legacy header kept only as an include anchor after context management moved elsewhere.
- Important symbols: none; only include guard and comment remain.
- Dependencies: none beyond include consumers.
- Integration role: prevents build breakage for stale includes while pointing developers to the config layer.
- Risks: easy to misread as unfinished work; there is no API surface left here.
- Study notes: cross-reference `context-configuration.hpp` for the real replacement.

## `sources/lttng-tools/src/bin/lttng-sessiond/ctf2-trace-class-visitor.cpp`
- Purpose: serializes in-memory trace class/type metadata into CTF 2 JSON text fragments.
- Important symbols: `type_visitor` converts each `trace::type` subclass into the corresponding CTF 2 field-class object; `trace_class_visitor::_append_metadata_fragment()` prefixes fragments with ASCII record separator `\x1e`; `visit()` overloads emit `preamble`, `trace-class`, `clock-class`, `data-stream-class`, and `event-record-class` fragments.
- Dependencies: trace model types from `field.hpp`, `event-class.hpp`, `stream-class.hpp`, `trace-class.hpp`, UUID utilities, `nlohmann::json`, and exception/assert helpers.
- Integration role: this is the metadata backend for emitting sessiond’s trace model as CTF 2, likely for metadata streams or export paths.
- Risks: many `abort()` paths assume enum exhaustiveness; JSON schema correctness depends on exact string literals and ordering; `_append_metadata_fragment()` builds a temporary string from JSON dump and `c_str()`, safe only because it is immediately materialized into `std::string`.
- Study notes: the visitor shows the authoritative mapping from internal trace field model to CTF 2 schema vocabulary, including roles, field locations, variant choices, and log-level attribute encoding.

## `sources/lttng-tools/src/bin/lttng-sessiond/ctf2-trace-class-visitor.hpp`
- Purpose: declares the CTF 2 metadata visitor interface.
- Important symbols: `append_metadata_fragment_function` callback type and `ctf2::trace_class_visitor`, a concrete `trace_class_visitor` implementation over trace/clock/stream/event classes.
- Dependencies: trace model headers plus `nlohmann::json` and `std::function`.
- Integration role: decouples metadata generation from output transport by pushing string fragments through an injected callback.
- Risks: callback is the only output channel, so ordering/lifetime guarantees are external; no explicit error channel besides exceptions.
- Study notes: pair with the `.cpp` file to see exact fragment payloads and sequencing.

## `sources/lttng-tools/src/bin/lttng-sessiond/ctl-utils.hpp`
- Purpose: small RAII aliases for LTTng control-plane heap objects.
- Important symbols: `lttng::ctl::session_descriptor` and `lttng::ctl::trigger`, both `unique_ptr` aliases with correct destroy functions.
- Dependencies: `common/make-unique-wrapper.hpp` deleter utility and `lttng/lttng.h`.
- Integration role: removes manual destroy calls when sessiond code consumes ctl-layer descriptors/triggers.
- Risks: only two wrappers are defined here; code using raw ctl pointers elsewhere still needs careful cleanup.
- Study notes: useful when tracing ownership in configuration and trigger-related code.

## `sources/lttng-tools/src/bin/lttng-sessiond/dispatch.cpp`
- Purpose: implements the UST registration dispatch thread, which assembles app command/notify socket pairs, publishes apps, and synchronizes them with existing sessions.
- Important symbols: `update_ust_app()` snapshots sessions under the session-list lock then synchronizes per session without holding the list lock; `sanitize_wait_queue()` removes apps whose notify socket never arrived before disconnect; `thread_dispatch_ust_registration()` is the main futex-driven worker; `send_socket_to_thread()` forwards app sockets to other threads via pipes.
- Dependencies: session list locking/ref APIs, UST app management, URCU queues/lists, `lttng_thread`, fd-limit accounting, health/testpoint instrumentation, and the `ust_domain_orchestrator`.
- Integration role: central concurrency bridge between registration threads that accept raw sockets and the rest of sessiond that needs fully-published/synchronized UST apps.
- Risks: correctness depends on publication order comments being honored; mixed raw allocation/free plus app refs make teardown paths delicate; notify-vs-command socket pairing uses PID matching in a local wait queue, so unusual reuse/timing bugs would be hard to diagnose.
- Study notes: this file documents an important lock-ordering design change: snapshot sessions, then do blocking app synchronization outside the global session list lock.

## `sources/lttng-tools/src/bin/lttng-sessiond/dispatch.hpp`
- Purpose: declares thread launch entry point for the UST registration dispatcher.
- Important symbols: `launch_ust_dispatch_thread(...)`.
- Dependencies: `lttng-sessiond.hpp` for `ust_cmd_queue` and related types.
- Integration role: minimal public surface for thread creation from sessiond startup code.
- Risks: header parameter name `apps_cmd_notify_write_fd` differs slightly from `.cpp`’s `apps_cmd_notify_pipe_write_fd`, but type/position match.
- Study notes: behavior is entirely in `dispatch.cpp`.

## `sources/lttng-tools/src/bin/lttng-sessiond/domain-orchestrator.hpp`
- Purpose: defines the abstract runtime orchestration contract for a tracing domain inside a recording session.
- Important symbols: `domain_orchestrator` pure virtual methods cover channel/event/context lifecycle, process-attribute tracking, start/stop, rotate/clear/open_packets, snapshotting, metadata/statedump regeneration, memory reclamation/usage queries, and runtime stats; `recording_channel_runtime_stats` is the consumer-reported aggregate; exception subclasses encode operational failure categories.
- Dependencies: config-layer forward declarations, channel-memory result types, chrono/optional, `consumer_output`, and common exception/format support.
- Integration role: this is the key interface between persisted session configuration and live tracer/consumer resources; concrete kernel and UST orchestrators implement it.
- Risks: many lookups are specified to use configuration object pointer identity, so object stability is a hard invariant; errors are exception-based here while lower layers often use integer status codes.
- Study notes: this header is a good architectural overview for subset A: configuration objects are the authoritative keys, orchestrators realize them.

## `sources/lttng-tools/src/bin/lttng-sessiond/domain.cpp`
- Purpose: implements small `domain` helpers and exception constructors.
- Important symbols: `_make_default_metadata_channel_configuration()` bakes default metadata buffer/timer settings from global defaults; exception constructors format user-facing messages for missing channel/map-channel lookups.
- Dependencies: defaults helpers and config types from `domain.hpp`.
- Integration role: supplies default metadata channel config for every new domain and standardized lookup-failure exceptions.
- Risks: metadata defaults are fixed here, so behavior changes require editing this constructor path rather than only public defaults.
- Study notes: the file is small, but `_make_default_metadata_channel_configuration()` is the domain-level default policy source.

## `sources/lttng-tools/src/bin/lttng-sessiond/domain.hpp`
- Purpose: owns per-domain session configuration: recording channels, map channels, metadata channel defaults, and applicable process-attribute trackers.
- Important symbols: `domain::add_channel/get_channel/remove_channel`, analogous map-channel methods, tracker accessors, `has_non_default_channel()`, and `_validate_channel()` which enforces kernel-domain constraints (no blocking timeout, per-CPU buffers only).
- Dependencies: configuration types for channels/maps/trackers, `common/domain.hpp` domain class enum, defaults, unique/container helpers, and optional.
- Integration role: this is the persistent configuration container that orchestrators consume; it distinguishes kernel/user-space tracker availability at construction time.
- Risks: move constructor exists but move assignment is deleted, preserving object address stability; pointer-identity lookup assumptions in orchestrators mean channels must not be copied/moved after insertion; kernel-only tracker access is runtime-asserted, not type-restricted.
- Study notes: read this with `domain-orchestrator.hpp` to understand the config/runtime split.

## `sources/lttng-tools/src/bin/lttng-sessiond/event-class.cpp`
- Purpose: trivial implementation of the trace metadata `event_class` model object.
- Important symbols: constructor stores immutable event metadata; `accept()` dispatches to a `trace_class_visitor`.
- Dependencies: `event-class.hpp` and `trace-class.hpp`.
- Integration role: participates in the trace model later serialized by visitors such as the CTF 2 exporter.
- Risks: none visible here; logic is intentionally thin.
- Study notes: the interesting semantics are in the header and downstream visitors.

## `sources/lttng-tools/src/bin/lttng-sessiond/event-class.hpp`
- Purpose: declares immutable trace metadata event-class objects.
- Important symbols: `id`, `stream_class_id`, `log_level`, `name`, optional `model_emf_uri`, and optional payload type tree; `accept()` supports visitor-based serialization/export.
- Dependencies: `field.hpp`, UUID/optional/string support.
- Integration role: one node in the in-memory trace schema graph shared with stream/trace/field classes.
- Risks: copy/move disabled, so ownership is strictly heap/object graph based.
- Study notes: payload is owned as `type::cuptr`, matching the rest of the trace type system.

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-kernel.cpp`
- Purpose: kernel-domain backend for event-notifier error accounting using a single kernel map-group/counter and a tracer-token-to-index table.
- Important symbols: file-scope `index_table`, `default_kernel_config`, `kernel_map_group`; `init()` seeds a signed-int-max index map configuration; `register_kernel_event_notifier_group()` attaches the map group to a kernel notifier group fd; `register_event_notifier()` allocates/reuses indices; `get_event_notifier_error_count()` reads and validates aggregated values.
- Dependencies: shared accounting utilities, map-channel configuration, kernel `modules::map_group`, trigger internal API, and optional globals.
- Integration role: provides the kernel half of the domain-dispatched accounting API in `event-notifier-error-accounting.cpp`.
- Risks: uses global singleton state; initialization order and single-instance assumptions are implicit; negative aggregated map values are treated as corruption/errors.
- Study notes: compare with the UST backend to see the simpler kernel ownership model: one map group instead of UID-scoped groups.

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-kernel.hpp`
- Purpose: declares the kernel backend API for notifier error accounting.
- Important symbols: `init`, `fini`, `register_kernel_event_notifier_group`, `register_event_notifier`, `unregister_event_notifier`, `get_event_notifier_error_count`.
- Dependencies: shared `event-notifier-error-accounting.hpp` and trigger type declarations.
- Integration role: namespace-level backend surface mirrored by the UST backend and consumed by the common dispatcher.
- Risks: comments imply strict domain routing assumptions; header alone does not expose singleton/global nature.
- Study notes: useful for understanding backend symmetry only; implementation details live in the `.cpp`.

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-ust.cpp`
- Purpose: UST-domain backend for event-notifier error accounting, with per-UID counter groups shared across apps and aggregated across all registered UIDs.
- Important symbols: `uid_map_groups` plus `registered_event_notifier_count` under `accounting_lock`; `details::uid_entry_reference` is RAII for app attachment to a UID entry; `event_notifier_error_accounting_register_app()` duplicates counter handles into the app and transfers ownership; `register/unregister/get_event_notifier_error_count()` manage tracer-token indices and cross-UID aggregation.
- Dependencies: shared accounting utilities, UST app command socket protocol, UST `map_group`, scope-exit, trigger internals, and libust ABI object handles.
- Integration role: ties sessiond-side error counter state to live UST applications and implements the UST half of the common accounting API.
- Risks: complex lifetime management across heap objects, raw C ABI handles, and app-owned arrays; `registered_event_notifier_count` intentionally pins otherwise-unused UID entries, so leaks or missed unregistrations would retain state; aggregation semantics intentionally ignore trigger owner UID and sum all managed apps.
- Study notes: this file is the richest example of mixed C/C++ RAII modernization in the subset; follow the comments around rollback and ownership transfer carefully.

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-ust.hpp`
- Purpose: declares the UST backend API and conditional stubs for builds without liblttng-ust.
- Important symbols: real API under `HAVE_LIBLTTNG_UST_CTL`, no-op inline stubs otherwise; `details::uid_entry_reference` RAII contract is documented here.
- Dependencies: shared accounting header, trigger types, `uid_t`, and compile-time UST feature macro.
- Integration role: lets common sessiond code compile in both UST-enabled and UST-disabled configurations.
- Risks: stubbed success returns assume callers never reach UST paths at runtime without UST support; behavior mismatches would be silent.
- Study notes: the comments are valuable for the intended ownership/locking model even without reading the implementation.

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-utils.cpp`
- Purpose: implements reusable tracer-token index allocation and status-to-string conversion.
- Important symbols: `tracer_token_index_table::{lookup, allocate, release}` with internal mutex/high-water/free-list policy; destructor warns if indices are still leased; `error_accounting_status_str()` is the canonical stringifier.
- Dependencies: optional, mutex, containers, logging, and the public status enum.
- Integration role: shared by both kernel and UST accounting backends to keep token-index management consistent.
- Risks: `allocate()` does not check for duplicate token insertion before `emplace`, so callers are expected to `lookup()` first as all visible users do.
- Study notes: this is a compact standalone utility; understand it before reading the more stateful backend files.

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting-utils.hpp`
- Purpose: declares the shared token-index table and formatter support for accounting status codes.
- Important symbols: `tracer_token_index_table`, `error_accounting_status_str()`, and `fmt::formatter<event_notifier_error_accounting_status>`.
- Dependencies: shared accounting status enum, formatting helpers, optional, mutex, unordered_map/vector.
- Integration role: common utility surface used by both domain backends and logging sites.
- Risks: thread safety is internal to the table, but higher-level composition with backend global state still requires external locking.
- Study notes: the comments precisely describe the allocation policy and are worth trusting over inference.

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting.cpp`
- Purpose: domain-agnostic dispatcher for event-notifier error accounting lifecycle and queries.
- Important symbols: `event_notifier_error_accounting_init/fini`, kernel notifier-group registration, and switch-based dispatch on `lttng_trigger_get_underlying_domain_type_restriction()`.
- Dependencies: both backend headers plus trigger internals.
- Integration role: this is the only file most higher layers need; it hides kernel-vs-UST backend differences.
- Risks: unsupported domain types `abort()`, so callers must pre-validate trigger domains; init unwinds kernel backend if UST init fails.
- Study notes: simple but important for understanding where domain branching occurs.

## `sources/lttng-tools/src/bin/lttng-sessiond/event-notifier-error-accounting.hpp`
- Purpose: declares the public sessiond-facing error-accounting API and status enum.
- Important symbols: `event_notifier_error_accounting_status` values, init/register/unregister/get-count functions for apps, triggers, and kernel notifier groups.
- Dependencies: `lttng_trigger`, forward declaration of `ust::app`.
- Integration role: common surface consumed by sessiond subsystems that manage triggers and UST app lifecycle.
- Risks: API mixes kernel-only, UST-only, and common operations in one namespace-less C-style surface; misuse relies on caller discipline.
- Study notes: use together with the dispatcher `.cpp` to see which operations are common vs backend-specific.

## `sources/lttng-tools/src/bin/lttng-sessiond/event-rule-configuration.cpp`
- Purpose: tiny implementation of the event-rule configuration object.
- Important symbols: constructor stores enabled state and owning ctl event-rule pointer; `set_enabled()` mutates only the boolean.
- Dependencies: `event-rule-configuration.hpp`.
- Integration role: concrete config node owned by channel/map configurations and referenced by orchestrators/agent glue.
- Risks: enabled state is mutable while the underlying `event_rule` object is const-owned; code must treat the rule structure as immutable configuration.
- Study notes: semantics are mostly in the header and formatter.

## `sources/lttng-tools/src/bin/lttng-sessiond/event-rule-configuration.hpp`
- Purpose: declares immutable-owned event-rule config objects and rich formatting support for many event-rule flavors.
- Important symbols: `event_rule_configuration` with `is_enabled` plus `lttng::ctl::event_rule_uptr`; formatter helpers decode log-level rules, kernel/user-space probe locations, exclusions, and per-domain rule details.
- Dependencies: many public `lttng/event-rule/*` headers, ctl formatting/memory helpers, optional/string support.
- Integration role: this is the session configuration wrapper around ctl-layer event-rule objects, with logging tailored for diagnostics and debug output.
- Risks: formatter coverage is manual and partial; new event-rule types need explicit support to avoid low-information logs.
- Study notes: the formatter helper section is effectively a catalog of which rule attributes sessiond currently considers important for diagnostics.

## `sources/lttng-tools/src/bin/lttng-sessiond/event.cpp`
- Purpose: implements agent-domain event enable/disable flows for sessions and triggers, including filter-driven application-context activation and UST orchestrator synchronization.
- Important symbols: `event_agent_enable[_all]`, `trigger_agent_enable/disable`, `event_agent_disable[_all]`; `add_filter_app_ctx()` scans bytecode symbols for legacy app contexts and enables them; internal `agent_enable()` creates/finds `agent_event` objects and links them to an optional UST `event_rule_configuration`.
- Dependencies: agent/channel/session/UST orchestrator APIs, bytecode/filter/context utilities, URCU iteration, and public trigger/event-rule internals.
- Integration role: bridges agent logging domains (JUL/Log4j/Log4j2/Python) with UST channel/event-rule config and runtime enable/disable operations.
- Risks: several paths rely on raw ownership transfer of filter bytecode/expression pointers; disable logic mutates a const-stored config pointer via `const_cast`, reflecting a deliberate but brittle ownership split; filter application-context detection only supports legacy app-context symbols.
- Study notes: this file is a key adapter between older agent-event storage and newer orchestrator/config abstractions.

## `sources/lttng-tools/src/bin/lttng-sessiond/event.hpp`
- Purpose: declares agent-event control functions used by session and trigger code.
- Important symbols: enable/disable APIs for sessions and triggers plus `event_get_default_agent_ust_name()`.
- Dependencies: `event-rule-configuration.hpp`, `lttng_event`, forward-declared `agent` and UST `domain_orchestrator`.
- Integration role: thin public surface over `event.cpp`’s agent/orchestrator bridge.
- Risks: caller ownership expectations for `filter` and `filter_expression` are not encoded in types and must be learned from implementation.
- Study notes: read only as a function index; important semantics are in `event.cpp`.

## `sources/lttng-tools/src/bin/lttng-sessiond/fd-limit.cpp`
- Purpose: tracks sessiond file-descriptor consumption against a configurable percentage of `RLIMIT_NOFILE`.
- Important symbols: global `fd_count`, per-type `fd_threshold`, `max_nr_fd`; `lttng_fd_get()` atomically reserves descriptors and rejects beyond threshold; `lttng_fd_put()` releases; `lttng_fd_init()` snapshots current limit.
- Dependencies: `getrlimit`, URCU atomics, errno/error helpers.
- Integration role: lightweight admission control used by app registration/dispatch paths before taking more sockets.
- Risks: only one fd type is defined here, so thresholds are coarse; if `getrlimit()` fails, `max_nr_fd` remains whatever static initialization left it at.
- Study notes: subset A uses it in `dispatch.cpp` when closing/releasing failed app sockets.

## `sources/lttng-tools/src/bin/lttng-sessiond/fd-limit.hpp`
- Purpose: declares fd-throttling enum and API.
- Important symbols: `lttng_fd_type` currently only exposes `LTTNG_FD_APPS`; functions `lttng_fd_get`, `lttng_fd_put`, `lttng_fd_init`.
- Dependencies: none beyond standard C/C++ inclusion.
- Integration role: public handle for the simple quota mechanism in `fd-limit.cpp`.
- Risks: enum extensibility requires keeping `fd_threshold` table in sync manually.
- Study notes: tiny but relevant in resource-exhaustion paths.

## `sources/lttng-tools/src/bin/lttng-sessiond/field.cpp`
- Purpose: implements most of the in-memory trace field/type system used by trace metadata generation.
- Important symbols: `field_location`, base `type` equality/copy/visitor hooks, concrete types for integers/floats/enums/arrays/blobs/strings/structures, and helper `fields_are_equal()`; `field::get_type()` throws after ownership transfer via `move_type()`.
- Dependencies: `field.hpp`, exception/format helpers, `make_unique`, RTTI/`typeid`, and some GCC-specific template specialization placement rules.
- Integration role: foundational schema model consumed by trace/event/stream classes and serialized by the CTF 2 visitor.
- Risks: equality relies on dynamic type plus subclass `_is_equal()` implementations; many constructors enforce invariants only at runtime; some comparisons/downcasts assume matching dynamic types established earlier; moved-from `field` objects are detectable only by runtime exception.
- Study notes: this file defines the authoritative internal trace type algebra for the visible subset; pair it with `ctf2-trace-class-visitor.cpp` to see how each type maps to emitted metadata.
