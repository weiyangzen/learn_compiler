# Research: sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`
Chunk count: 9

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml/chunk-c2feebf5af9e-00001-of-00009_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml/chunk-c2feebf5af9e-00002-of-00009_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml/chunk-c2feebf5af9e-00003-of-00009_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml/chunk-c2feebf5af9e-00004-of-00009_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml/chunk-c2feebf5af9e-00005-of-00009_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml/chunk-c2feebf5af9e-00006-of-00009_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml/chunk-c2feebf5af9e-00007-of-00009_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml/chunk-c2feebf5af9e-00008-of-00009_research.md` |
| 9 | 2097152-2142570 | `Docs/researches/chunks/sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml/chunk-c2feebf5af9e-00009-of-00009_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c2feebf5af9e-00001-of-00009`

## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

This chunk is an ABI corpus XML for `liblttng-ctl.so.0.0.0`, generated for `elf-amd-x86_64` with SONAME `liblttng-ctl.so.0`. It records exported ELF symbols, unresolved dynamic dependencies, and ABI-visible type/function declarations from compiled translation units. The path under `abi_ref/0.0.0/x86_64-64bit-linux` indicates this is an ABI reference artifact, likely consumed by ABI comparison tooling rather than compiled directly.

Important configuration and dependencies visible here include direct ELF dependencies on `libxml2.so.16`, `libstdc++.so.6`, `libc.so.6`, `ld-linux-x86-64.so.2`, and `libgcc_s.so.1`. Undefined symbols show broad runtime reliance on C/C++ runtime support, POSIX/Linux APIs, pthreads, sockets, shared memory, epoll/timerfd/eventfd, process/user lookup APIs, and libxml2 schema/text writer APIs. The presence of `__isoc23_*` libc symbols is ABI-relevant for runtime compatibility.

The exported function surface is large and centered on the LTTng control API: actions, rate policies, sessions, channels, events, event rules, conditions/evaluations, notifications, triggers, process attribute tracking, rotation/snapshot/save/load, userspace/kernel probe locations, health checks, ELF symbol/probe helpers, and session daemon interaction. It also exposes generated lexer symbols such as `lttng_yy_*`, plus `spawn_viewer`.

The exported variable surface includes many global string/configuration constants such as `config_element_*`, `config_domain_type_*`, `config_event_type_*`, `config_loglevel_type_*`, XML constants, MI element names, log-level strings, default channel buffer sizes, endpoint globals, and mutable-looking options such as `lttng_opt_mi`, `lttng_opt_quiet`, and `lttng_opt_verbose`. These variables are part of the recorded ABI and therefore make renames, type changes, visibility changes, or size changes externally observable.

The chunk includes ABI instructions for source files including `actions/action.cpp`, `actions/list.cpp`, `actions/notify.cpp`, `actions/path.cpp`, `actions/rate-policy.cpp`, `actions/rotate-session.cpp`, `actions/snapshot-session.cpp`, `actions/start-session.cpp`, `actions/stop-session.cpp`, `buffer-view.cpp`, `bytecode/bytecode.cpp`, `channel.cpp`, `compat/directory-handle.cpp`, `compat/poll.cpp`, and several `conditions/*.cpp` files. Some entries, such as `bytecode/bytecode.cpp` and `channel.cpp`, are present but empty in this chunk.

Key ABI-visible types include `lttng_action_status`, `lttng_action_type`, `lttng_action`, callback typedefs for action validation/serialization/equality/destruction/rate-policy/error-query/MI serialization, `lttng_action_path`, `lttng_rate_policy_status`, `lttng_rate_policy_type`, `lttng_condition_status`, `lttng_evaluation_status`, `lttng_evaluation`, `lttng_event_expr_type`, `lttng_event_field_value_type`, `lttng_event_expr`, and `lttng_event_field_value`. The recorded struct layouts, member offsets, enum values, pointer types, and function signatures are the main ABI contract captured by this file.

Integration-wise, this file acts as a binary compatibility reference for `liblttng-ctl`. It ties public API declarations back to implementation files and headers, including line numbers and type hashes, so tooling can detect changes in exported symbols, function signatures, enum values, struct layouts, and global variables.

Risks and study notes: the corpus contains absolute build paths, compiler/libstdc++ implementation types, and many C++ runtime/template details, which can create noisy diffs when toolchains change. The exported lexer symbols and broad exported variable set increase ABI surface area beyond the clean `lttng_*` API. The chunk is partial and ends inside `conditions/session-rotation.cpp`, so no conclusions should be drawn about later ABI instructions or the full contents of the XML.

### Chunk 2: `chunk-c2feebf5af9e-00002-of-00009`

## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

This chunk is a partial ABI reference XML for `liblttng-ctl` on `x86_64-64bit-linux`. It records ABI-visible declarations by compilation unit using `<abi-instr>` entries, including exported C API symbols, public data symbols, enum values, struct layouts, typedefs, pointer/reference types, and C++ library implementation details.

Purpose: preserve a baseline ABI for compatibility checks. The visible entries cover parts of session rotation conditions, session configuration XML names, endpoints, error queries, event expressions, event field values, event rules, evaluation, dynamic arrays, and eventfd/file descriptor types.

Important visible ABI symbols include:

- Session rotation condition/evaluation APIs:
  - `lttng_condition_session_rotation_ongoing_create`
  - `lttng_condition_session_rotation_completed_create`
  - `lttng_condition_session_rotation_get_session_name`
  - `lttng_condition_session_rotation_set_session_name`
  - `lttng_evaluation_session_rotation_get_id`
  - `lttng_evaluation_session_rotation_completed_get_location`
- Session config constants from `config/session-config.cpp` and `config-session-abi.hpp`, such as `config_element_session`, `config_element_channels`, `config_event_type_syscall`, `config_event_context_cpu_id`, `config_xml_encoding`, `config_xml_true`, and many XML element/value name globals.
- Endpoint ABI:
  - `enum lttng_endpoint_type`
  - `struct lttng_endpoint { type }`
  - exported endpoint objects `lttng_session_daemon_notification_endpoint` and `lttng_session_daemon_command_endpoint`
- Error query APIs:
  - `lttng_error_query_trigger_create`
  - `lttng_error_query_condition_create`
  - `lttng_error_query_action_create`
  - `lttng_error_query_destroy`
  - result accessors for count, indexed result, type, name, description, and counter value
- Event expression APIs:
  - constructors for payload field, channel context field, app-specific context field, and array element expressions
  - getters for expression type, field names, provider/type names, array parent/index
  - `lttng_event_expr_is_equal`
  - `lttng_event_expr_destroy`
- Event field value APIs:
  - type getter
  - unsigned/signed integer, real, string, array length, and array element accessors
- Event rule APIs:
  - generic `lttng_event_rule_get_type` and `lttng_event_rule_destroy`
  - JUL, log4j, log4j2, Python logging rule constructors and setters/getters for name pattern, filter, and log-level rule
  - kernel kprobe/uprobe constructors and location/event-name accessors
  - kernel syscall constructor, name/filter accessors, and emission-site getter
  - kernel tracepoint constructor and name/filter accessors
  - user tracepoint constructor, name/filter/log-level accessors, and name-pattern exclusion APIs

Important ABI data and layouts visible:

- `enum lttng_error_query_result_status`, `lttng_error_query_result_type`, and `lttng_error_query_results_status` expose fixed integer status values.
- `enum lttng_event_expr_status`, `lttng_event_field_value_status`, and `lttng_event_rule_status` define public return/status contracts.
- `enum lttng_event_rule_kernel_syscall_emission_site` defines public syscall event-site values.
- `enum lttng_kernel_probe_location_type` and `struct lttng_kernel_probe_location` are ABI-relevant. The struct layout includes function-pointer callbacks `equal`, `serialize`, `hash`, and `mi_serialize`.
- `struct lttng_log_level_rule` is visible with fields `type` and `level`, total size 64 bits.
- `struct _xmlBuffer` from libxml2 appears because `config/session-config.cpp` uses libxml2 buffer ownership through `std::unique_ptr` and `lttng::memory::create_deleter_class`.

Dependencies visible in the ABI:

- System C++ ABI and standard library implementation details from GCC 15 headers, including `std::runtime_error`, `std::unique_ptr`, `std::tuple`, iterators, iostream types, and `__cxxabiv1` RTTI classes.
- libxml2 types and globals, including `_xmlBuffer`, `xmlBufferAllocationScheme`, `xmlChar`, `xmlFree`, and `xmlFreeFunc`.
- Vendored `fmt::v11` template types appear in config and kernel probe/uprobe formatting paths.
- Internal LTTng headers are ABI-relevant here: `mi-lttng.hpp`, `config-session-abi.hpp`, `endpoint-internal.hpp`, `kernel-probe-internal.hpp`, `log-level-rule-internal.hpp`, and `event-rule/*.h`.

Integration role: this file is not runtime code; it is a binary-interface contract used by ABI comparison tooling. Changes to exported function signatures, enum values, struct sizes/layouts, callback typedefs, or exported global variables in the implementation headers/source will surface as diffs against this XML.

Risks and review notes:

- This artifact embeds absolute build paths such as `/home/kstewart/src/efficios/...` and compiler/system header paths. That can make ABI baselines sensitive to build environment changes.
- C++ standard library and `fmt` template internals add noise; reviewers should distinguish public LTTng ABI changes from incidental compiler/library representation changes.
- Public global string symbols from `mi-lttng.hpp` and `config-session-abi.hpp` are ABI-visible. Renaming/removing them is not just an internal cleanup.
- Enum integer values are part of the ABI/API contract; adding values is usually less risky than renumbering existing ones.
- Struct layout entries such as `lttng_endpoint`, `lttng_kernel_probe_location`, and `lttng_log_level_rule` are ABI-sensitive to field order, size, and alignment.
- The chunk begins and ends mid-file, so notes are limited to the visible ABI declarations only.

### Chunk 3: `chunk-c2feebf5af9e-00003-of-00009`

## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

This chunk is part of an ABI reference XML for `liblttng-ctl` on `x86_64-64bit-linux`. It records ABI-relevant declarations, type layouts, ELF symbol names, source paths, compiler/runtime types, and exported globals/functions across multiple translation units under `src/common`.

Important visible ABI areas:

- `exception.cpp`: records declaration-only `lttng` exception classes (`out_of_range`, `posix_error`, `communication_error`, `protocol_error`) plus `std::runtime_error` constructor/destructor symbols.
- `filter/filter-lexer.cpp`: exposes generated lexer API symbols such as `lttng_yylex_init`, `lttng_yy_create_buffer`, `lttng_yy_scan_string`, `lttng_yy_scan_bytes`, buffer push/pop/switch/delete/flush helpers, allocator wrappers, and scanner accessors/setters. It also references `filter_parser_ctx`, `filter_parser_debug`, `stdin`, and `stdout`.
- `filter/filter-parser.cpp`: records exported parser debug variable `yydebug`.
- `fs-utils.cpp`: mostly captures ABI impact from C++ library templates: `std::unordered_map<std::string, bool>`, `std::mutex`, `std::lock_guard`, `nonstd::optional_lite::optional<bool>`, and vendored `fmt::v11` format-string types. No project function declarations are visible in this chunk for this unit.
- `ini-config/ini-config.cpp`: exposes config string globals (`config_str_yes`, `config_str_true`, `config_str_on`, `config_str_no`, `config_str_false`, `config_str_off`), callback typedefs (`config_entry_handler_cb`, `ini_entry_handler`), `config_entry`, and an internal declaration-only `handler_filter_args`.
- `kernel-probe.cpp`: records public C API for kernel probe locations, including `lttng_kernel_probe_location_get_type`, destroy/create functions, symbol/address getters, and status enum `lttng_kernel_probe_location_status`.
- `location.cpp`: records trace archive location getters for local/relay paths, host, control/data ports, protocol type, and status enum `lttng_trace_archive_location_status`.
- `log-level-rule.cpp`: records public C API for exact/at-least log-level rules, getters, destroy, and status enum `lttng_log_level_rule_status`.
- `lttng-elf.cpp`: records binary-tooling functions `lttng_elf_get_symbol_offset` and `lttng_elf_get_sdt_probe_offsets`, using file descriptors, symbol/provider/probe names, offsets, and probe counts.
- `mi-lttng.cpp`: begins a long list of exported machine-interface XML element/log-level string globals, e.g. command names, version fields, event field labels, snapshot labels, Java/log4j/Python log-level names, and rotation-related element names.

Dependencies visible here include glibc/POSIX headers, libstdc++ 15 ABI types, C++ RTTI (`__cxxabiv1`), vendored `fmt`, vendored `optional-lite`, generated flex/bison artifacts, and LTTng public headers under `include/lttng`.

Integration role: this file is not implementation logic itself; it is a baseline used to detect ABI drift. Changes to exported functions, globals, enum values, type layouts, parameter types, symbol visibility, or C++ template-instantiated layouts may cause ABI comparison failures.

Risks and study notes:

- Generated lexer symbols are globally visible; renaming or changing flex options can alter ABI.
- Public globals in `mi-lttng.cpp` are ABI surface, not just constants.
- C++ standard-library template layouts appear in the ABI dump, making the reference sensitive to compiler/libstdc++ version and build configuration.
- The chunk contains absolute build paths and GCC 15 headers, so reproducibility depends on a matching ABI-dump environment.
- Several `abi-instr` blocks are empty or only contain type declarations; absence of visible symbols in this chunk should not be read as absence in the full file.

### Chunk 4: `chunk-c2feebf5af9e-00004-of-00009`

## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

This chunk is an ABI snapshot, not hand-written logic. It records exported symbols, type layouts, mangled names, source locations, and compilation-unit boundaries for the `lttng-tools/src/common` area on `x86_64-64bit-linux`. The dominant role is regression detection: tooling can diff this XML to catch ABI changes in `lttng-ctl` and related common code.

Visible high-value exported surface:
- MI/XML string globals from `mi-lttng.hpp`, especially rotation, trigger, userspace probe, stream-info, UID/PID/CPU, and memory-usage element names (`mi_lttng_element_*`, `mi_lttng_rotation_*`).
- Notification API from `notification.cpp`: `lttng_notification_destroy`, `lttng_notification_get_condition`, `lttng_notification_get_evaluation`, `lttng_notification_get_trigger`.
- Session descriptor API from `session-descriptor.cpp`: create/destroy plus local/network/snapshot/live variants, `lttng_session_descriptor_get_session_name`, `lttng_session_descriptor_set_trace_format`.
- Stream info API from `stream-info.cpp`: getters for CPU ID, memory usage, max memory usage, set counts/indexing, UID, app bitness, PID, and destroy.
- Other exported entry points/vars: `spawn_viewer`, `lttcomm_inet_tcp_timeout`.

Important dependencies visible in the ABI:
- Strong C++ ABI exposure: `std::*`, `__gnu_cxx::*`, `__cxxabiv1::*`, `fmt::v11::*`, and project C++ types like `lttng::file_descriptor`, `lttng::timerfd`, `lttng::binary_view<>`, `mint::*`.
- The snapshot is compiler/stdlib-specific: it embeds `/usr/include/c++/15` types and layouts, plus vendor `fmt` template instantiations.
- Multiple `abi-instr` blocks map symbols back to compilation units such as `mint.cpp`, `poller.cpp`, `random.cpp`, `runas.cpp`, `sessiond-comm/*.cpp`, `stream-info.cpp`, `time.cpp`, and `timerfd.cpp`.

Integration role:
- Serves as a frozen ABI reference for this architecture/configuration.
- Connects public C APIs to underlying C++ implementation types and template instantiations.
- Captures which “common” utilities leak into the library ABI versus remaining internal.

Risks:
- Any signature, enum, struct layout, symbol visibility, or exported global-name change will alter this file and may indicate ABI breakage.
- C++ template and standard-library types in the snapshot make ABI sensitive to compiler/libstdc++ upgrades, not just project code changes.
- Absolute source paths and header versions are build-environment specific; useful for provenance, noisy for cross-environment diffs.
- `fmt::v11` and other C++ implementation details appearing here suggest some public/visible symbols are not purely C-stable.

Study notes:
- Treat this as generated evidence of ABI, not source-of-truth behavior.
- For review, focus on exported `function-decl`, `var-decl`, public enums, and project-owned classes; most `std`/`__gnu_cxx` material is dependency fallout.
- The chunk shows a mixed API style: C-facing exported functions layered over C++ internals, which is a common ABI-hardening pattern but still vulnerable if C++ types leak through visibility.

### Chunk 5: `chunk-c2feebf5af9e-00005-of-00009`

## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

**Purpose:** Generated ABI reference XML for `lib/lttng-ctl` on 64-bit Linux. This chunk records type layouts, enum values, exported function signatures, symbol names, source paths, and hashes for several `lttng-tools` translation units.

**Important symbols/configuration:** The visible ABI instructions are `address-size='64'` and `language='LANG_C_plus_plus_11'`. Covered units include `tracker.cpp`, `trigger.cpp`, `unix.cpp`, `uri.cpp`, `userspace-probe.cpp`, `utils.cpp`, and the start of `src/lib/lttng-ctl/channel.cpp`.

Visible exported LTTng C API includes:
- Trigger API: `lttng_trigger_create`, getters for condition/action/name/owner UID, `lttng_trigger_destroy`, `lttng_triggers_get_at_index`, `lttng_triggers_get_count`, `lttng_triggers_destroy`.
- Userspace probe API: lookup method create/destroy/type functions, location create/destroy/getters, binary FD accessors, instrumentation type get/set.
- Notification channel API: `lttng_notification_channel_create`, `get_next_notification`, `has_pending_notification`, `subscribe`, `unsubscribe`, `destroy`.

Visible ABI enums include:
- `lttng_trigger_status`
- `lttng_userspace_probe_location_status`
- `lttng_userspace_probe_location_function_instrumentation_type`
- `lttng_notification_channel_status`
- large `lttng_error_code`
- `lttng_condition_type`

**Dependencies:** The ABI captures dependencies on GCC/libstdc++ 15 (`std::vector`, `std::array`, `std::unique_ptr`, `std::chrono`, `std::runtime_error`), glibc/POSIX structs (`FILE`, `pthread_mutex_t`, `addrinfo`, `sockaddr`, `__dirstream`), C++ ABI RTTI classes under `__cxxabiv1`, Userspace RCU (`urcu_ref`, `cds_list_head`), vendored `fmt::v11`, and LTTng internal headers such as condition, trigger, notification, payload, credentials, and meta-helper headers.

**Integration role:** This file likely serves as the canonical ABI snapshot used by ABI comparison tooling. It binds public symbol names and internal/public struct layout details to a specific platform/compiler environment, allowing later builds to detect ABI drift in `liblttng-ctl`.

**Risks:** The XML includes many absolute build paths and system-header-derived layouts, so ABI diffs may be noisy across build hosts, compiler versions, glibc versions, or include path changes. Publicly exported C functions are especially sensitive: parameter type changes, enum value changes, return type changes, or symbol removals would be ABI breaks. Internal struct layouts visible here, such as `lttng_notification_channel`, `lttng_trigger`, and callback tables in `lttng_condition`, may also create compatibility pressure if consumers depend on them indirectly.

**Study notes:** Treat type IDs as local XML references, not stable semantic names. Focus ABI review on exported `function-decl` entries with `elf-symbol-id`, enum numeric values, struct sizes/layout offsets, and typedef chains that cross public headers. Large STL and system-library sections are mostly dependency surface, but they can still affect ABI noise and reproducibility.

### Chunk 6: `chunk-c2feebf5af9e-00006-of-00009`

## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

This chunk is part of a generated ABI reference XML for `liblttng-ctl` on `x86_64-64bit-linux`. It records exported ELF symbols, C/C++ type layouts, enum values, pointer/reference types, and selected template instantiations as seen by ABI tooling. The visible sections are mostly `<abi-instr>` units for `clear.cpp`, `deprecated-symbols.cpp`, `destruction-handle.cpp`, and the beginning of `event-rule-convert.cpp`.

Important exported API symbols visible:

- `lttng_clear_handle_destroy`
- `lttng_clear_handle_wait_for_completion`
- `lttng_clear_handle_get_result`
- `lttng_clear_session`
- `lttng_destruction_handle_destroy`
- `lttng_destruction_handle_wait_for_completion`
- `lttng_destruction_handle_get_rotation_state`
- `lttng_destruction_handle_get_archive_location`
- `lttng_destruction_handle_get_result`
- `lttng_destroy_session_ext`

Important exported/deprecated data symbols visible:

- `default_channel_subbuf_size`
- `default_kernel_channel_subbuf_size`
- `default_metadata_subbuf_size`
- `default_ust_pid_channel_subbuf_size`
- `default_ust_uid_channel_subbuf_size`
- `error_log_time`
- Multiple config/MI string symbols such as `config_element_perf`, `config_element_pid_tracker`, and `mi_lttng_element_command_calibrate`

Key ABI types/configuration visible:

- `lttng_clear_handle_status` is a 32-bit enum with `OK`, `COMPLETED`, `TIMEOUT`, `INVALID`, and `ERROR`.
- `lttng_destruction_handle_status` mirrors the clear-handle status pattern.
- `lttng_rotation_state` is a 32-bit enum with `NO_ROTATION`, `ONGOING`, `COMPLETED`, `EXPIRED`, and `ERROR`.
- `lttng_trace_archive_location` has a visible 320-bit layout containing a refcount, a location type enum, and a union for local vs relay location data.
- `lttng_trace_archive_location_type` distinguishes `UNKNOWN`, `LOCAL`, and `RELAY`.
- `lttng_trace_archive_location_relay_protocol_type` currently exposes `TCP`.
- `lttng_domain_type`, `lttng_event_rule_type`, `lttng_log_level_rule_type`, and `lttng_event_rule_generate_exclusions_status` appear in the `event-rule-convert.cpp` ABI unit.
- `lttng_event_rule` is visible as an 832-bit struct containing a refcount, event rule type, and many callback function pointers: `validate`, `serialize`, `equal`, `destroy`, filter bytecode accessors/generators, exclusions generation, hashing, LTTng event generation, and MI serialization.

Dependencies and implementation surface visible:

- The ABI captures both public headers under `include/lttng/...` and internal headers such as `location-internal.hpp`, `event-rule-internal.hpp`, `exception.hpp`, `meta-helpers.hpp`, `string-utils/c-string-view.hpp`, and `sessiond-comm.hpp`.
- C++ standard library ABI details are heavily present: `std::basic_string`, `std::vector`, `std::unique_ptr`, `std::tuple`, allocators, iterators, and type traits.
- Vendored dependencies appear in ABI type references, notably `fmt::v11` and `nonstd::optional_lite`.
- The event-rule conversion unit depends on LTTng exception classes, RAII deleter helpers, `lttng::c_string_view`, optional values, bytecode/exclusion structures, and formatter specializations.

Integration role:

This file acts as a baseline for ABI comparison. It ties source-level declarations to exported ELF symbols and concrete binary layouts, allowing tooling to detect incompatible changes in public symbols, enum values, struct sizes/layouts, function signatures, and data symbols. The visible handle APIs are part of asynchronous session clear/destruction workflows; callers receive opaque handle pointers, wait for completion, then retrieve results or archive/rotation state.

Risks and maintenance notes:

- Because this is generated ABI data, changes in compiler version, libstdc++ version, include paths, or template instantiation visibility can create noisy diffs unrelated to intentional library ABI changes.
- Public enum numeric values are ABI-relevant. Reordering or renumbering status, rotation, domain, or event-rule enums would affect consumers.
- `lttng_trace_archive_location` and `lttng_event_rule` expose concrete internal layout in this ABI dump. Any field addition, removal, offset change, or callback signature change may be reported as ABI impact.
- Deprecated exported variables still matter for binary compatibility. Removing or changing their type would break existing consumers even if source code no longer uses them.
- Opaque handle structs are declaration-only here, which is good for ABI encapsulation; the stable contract is mostly the pointer-based function signatures and status enums.
- The chunk ends mid-`event-rule-convert.cpp`, so function exports from that unit are not fully visible and should not be assumed from this excerpt alone.

Study notes:

- Treat `elf-symbol-id` as the practical exported symbol name for ABI compatibility.
- For C APIs implemented in C++, unmangled exported names like `lttng_clear_session` indicate C-compatible ABI entry points.
- The large amount of `std::` and `fmt::` metadata is support noise unless those types appear in exported signatures or public layouts.
- The most important human-reviewed parts in this chunk are exported functions/data symbols, enum values, and explicit struct layouts under LTTng headers.

### Chunk 7: `chunk-c2feebf5af9e-00007-of-00009`

## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

This chunk is a partial ABI reference for `liblttng-ctl` on `x86_64-64bit-linux`. It records exported symbols, C struct/union layouts, enum values, pointer types, and some libstdc++ template instantiations for translation units including `event.cpp`, `load.cpp`, `lttng-ctl-health.cpp`, and part of `lttng-ctl.cpp`.

Important visible ABI surfaces:

- `event.cpp` exports event object helpers:
  - `lttng_event_create`, `lttng_event_destroy`
  - filter/exclusion accessors: `lttng_event_get_filter_expression`, `lttng_event_get_exclusion_name_count`, `lttng_event_get_exclusion_name`
  - userspace probe accessors: `lttng_event_get_userspace_probe_location`, `lttng_event_set_userspace_probe_location`
- Event ABI includes `lttng_event`, `lttng_event_attr_u`, `lttng_event_probe_attr`, `lttng_event_function_attr`, and userspace probe location structs/callback typedefs.
- `load.cpp` exports load-session attribute lifecycle, getters/setters, and `lttng_load_session`.
  - `lttng_load_session_attr` is ABI-visible with fixed-size `session_name`, `input_url`, `overwrite`, raw override URL pointers, and an opaque `config_load_session_override_attr *`.
- `lttng-ctl-health.cpp` exposes opaque health handles:
  - `lttng_health_create_sessiond`, `lttng_health_create_consumerd`, `lttng_health_create_relayd`
  - query/accessor functions for health state, thread count, thread state, and thread name.
- `lttng-ctl.cpp` exposes the main control API surface:
  - handle/session/channel/event lifecycle and control functions
  - listing APIs for sessions, domains, channels, events, tracepoints, fields, syscalls, triggers
  - session creation/destruction/start/stop/data-pending/metadata regeneration
  - channel policy/timer/blocking-timeout accessors
  - trigger registration/unregistration and error query execution
  - data stream info set lookup.

Key ABI-relevant types include `lttng_channel`, `lttng_channel_attr`, `lttng_domain`, `lttng_event_context`, `lttng_event_field`, `lttng_handle`, and `lttng_session`. The XML captures exact sizes and member offsets, so changes to padding, enum values, array lengths, pointer members, or public function signatures would affect ABI compatibility.

Dependencies visible in the chunk include public LTTng headers under `include/lttng/*`, internal headers such as `userspace-probe-internal.hpp`, `load-internal.hpp`, `trigger-internal.hpp`, `stream-info.hpp`, and C++ runtime/vendor types from libstdc++ 15, `fmt`, and `optional_lite`. Many C++ template declarations appear because the ABI dump includes implementation details from C++ translation units, but the exported API symbols shown are mostly C-style `lttng_*` functions.

Risks/study notes:

- This file is reference data, not executable logic; its value is in detecting ABI drift.
- Fixed-size public structs such as `lttng_event`, `lttng_channel`, `lttng_session`, and `lttng_load_session_attr` are high-risk ABI areas.
- Several APIs expose opaque pointers, reducing layout exposure, but the dump still records internal dependencies for compiled objects.
- Enum numeric values are part of the ABI contract; adding values is less risky than changing existing values.
- The chunk is partial, so symbol coverage is incomplete and should not be treated as the full ABI surface of `abi.xml`.

### Chunk 8: `chunk-c2feebf5af9e-00008-of-00009`

## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

**Purpose:** ABI reference XML for `liblttng-ctl` on `x86_64-64bit-linux`. This chunk records exported C ABI symbols, C++ implementation types, struct layouts, enum values, and source/line metadata for several compilation units: `reclaim.cpp`, `rotate.cpp`, `save.cpp`, `snapshot.cpp`, `tracker.cpp`, and the start of vendored `fmt/format.cc`.

**Important symbols/configuration:**
- Reclaim API: `lttng_reclaim_channel_memory`, handle destroy/wait APIs, and reclaimed/pending subbuffer count getters. Public statuses include `OK`, `ERROR`, `INVALID_PARAMETER`, `RECLAMATION_IN_PROGRESS`, `NOT_SUPPORTED`, `SESSION_NOT_FOUND`, and `CHANNEL_NOT_FOUND`.
- Rotation API: `lttng_rotate_session`, rotation handle state/archive getters, schedule create/get/set/destroy/list/add/remove APIs. `lttng_rotation_schedule_type` exposes `UNKNOWN`, `SIZE_THRESHOLD`, and `PERIODIC`.
- Save API: `lttng_save_session_attr_*` create/destroy/get/set methods and `lttng_save_session`. `lttng_save_session_attr` layout includes fixed buffers for `session_name` and `configuration_url`, plus `overwrite`, `omit_name`, and `omit_output`.
- Snapshot API: output create/destroy/get/set methods, add/delete/list/record APIs. `lttng_snapshot_output` layout includes `id`, `max_size`, `name`, `ctrl_url`, and `data_url`.
- Tracker API: process attribute tracking by PID/VPID/UID/VUID/GID/VGID, tracking policy get/set, inclusion set access, typed value accessors, legacy `lttng_track_pid`, `lttng_untrack_pid`, and `lttng_list_tracker_pids`.
- ABI-relevant struct sizes visible here include `lttng_rotation_handle` at 2176 bits, `lttng_save_session_attr` at 34832 bits, and `lttng_snapshot_output` at 67672 bits.

**Dependencies:**
- Public LTTng headers: `reclaim.h`, `rotation.h`, `rotate-internal.hpp`, `save-internal.hpp`, `snapshot-internal.hpp`, `tracker.h`, and `tracker.hpp`.
- C/C++ runtime and platform ABI: glibc `epoll_event`, `uid_t`, `gid_t`, `intmax_t`, C++ ABI RTTI classes, and libstdc++ containers/function machinery.
- Internal/common C++ helpers: `lttng::poller`, `file_descriptor`, stream descriptor classes.
- Vendored dependencies visible in ABI: `fmt::v11` and `nonstd::optional_lite::optional`.

**Integration role:** This file acts as a binary/API contract snapshot. It ties exported `lttng_*` symbols to exact parameter and return types, enum integer values, handle opacity, and internal struct layouts. ABI comparison tooling can use it to detect incompatible changes in public functions, enum values, struct size/layout, and exported C++ symbols pulled into the library.

**Risks:**
- Public ABI is sensitive to enum value changes, especially negative status codes. One visible oddity is `LTTNG_ROTATION_STATUS_SCHEDULE_ALREADY_SET` and `LTTNG_ROTATION_STATUS_SCHEDULE_NOT_SET` both using `-3`; that may be intentional but is ABI-significant.
- Several APIs expose pointer ownership patterns through create/destroy pairs and out-parameters. Changing pointer constness, handle opacity, or output parameter types would be ABI-breaking.
- Large fixed-size structs such as save/snapshot attributes embed buffer sizing into ABI; changing internal buffer constants would alter layout.
- The ABI XML includes many libstdc++ implementation details from C++ templates. Compiler/libstdc++ upgrades can create noisy ABI diffs even when exported C APIs are unchanged.
- This is a partial chunk: it starts mid-declaration and ends mid-`fmt` declaration, so conclusions are limited to visible declarations.

**Study notes:**
- Treat `function-decl` entries with `elf-symbol-id` as the main exported ABI surface.
- For compatibility review, prioritize public `lttng_*` functions, public enums, and structs under `include/lttng/*`; most `std::*`, `__gnu_cxx::*`, and `fmt::*` entries are implementation spillover.
- Opaque handle types such as `lttng_reclaim_handle`, `lttng_rotation_immediate_descriptor`, and tracker/value handles are represented mostly as declarations plus pointers, which is preferable for ABI stability.
- The XML preserves exact field offsets and sizes; this is useful for detecting silent ABI drift in internal-but-exported structs.

### Chunk 9: `chunk-c2feebf5af9e-00009-of-00009`

## `sources/lttng-tools/src/lib/lttng-ctl/abi_ref/0.0.0/x86_64-64bit-linux/abi.xml`

This chunk is the tail of an ABI XML corpus for a 64-bit Linux build. It records type and symbol metadata emitted from compiled translation units, not executable logic itself. The visible section closes out C++ ABI data for vendored `fmt` files and C ABI data for vendored `msgpack`.

Important visible symbols and structures include `fmt::v11` formatting internals such as `format_facet<std::locale>`, `basic_format_string`, `basic_memory_buffer`, `file`, `buffered_file`, `pipe`, `ostream`, and `detail::file_buffer`. It also captures standard-library ABI details for `std::runtime_error`, `std::system_error`, `std::error_code`, `std::error_condition`, allocators, locale facets, and iterator declarations. The C portion records declaration-only ABI entries for `msgpack_object`, `msgpack_unpacker`, and `msgpack_zone`.

Dependencies are embedded directly in the ABI metadata through source paths: vendored `fmt` headers and sources under `src/vendor/fmt`, vendored `msgpack` headers and C files under `src/vendor/msgpack`, and system C++ headers from `/usr/include/c++/15`. The compiler/build environment matters here because libstdc++ 15 types and mangled names are part of the recorded ABI surface.

Its integration role is ABI reference data for `lib/lttng-ctl`, likely used by ABI comparison tooling to detect incompatible binary-interface changes for the `x86_64-64bit-linux` target. The `abi-instr` entries preserve per-translation-unit metadata for `format.cc`, `os.cc`, `unpack.c`, and `zone.c`.

Risks: this file is highly environment-sensitive. Compiler version, libstdc++ version, vendored dependency revisions, visibility settings, and target architecture can all alter type IDs, hashes, mangled names, paths, and layout metadata. Manual edits would be risky unless generated by the same ABI tooling pipeline.

Study notes: treat `type-id-*` values as internal cross-references within this XML, not stable semantic names. Declaration-only entries still matter because they document ABI-relevant dependencies. The final `</abi-corpus>` confirms this chunk is the end of the ABI reference file.
