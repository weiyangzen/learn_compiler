# Research: sources/sysprof/src/sysprofd/sysprofd.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/sysprof/src/sysprof/sysprof-tree-expander.c`
- Purpose: custom `GtkWidget` implementing a tree row expander for Sysprof list/column views, with indentation, row icon switching, suffix/child slots, and optional context-menu popovers.
- Important symbols/configuration: `SysprofTreeExpander` stores `GtkTreeListRow`, `GMenuModel`, `icon`/`expanded_icon`, and internal widgets `expander`, `image`, `child`, `suffix`; installs properties like `list-row`, `expanded`, `icon`, `menu-model`; actions `listitem.toggle-expand`, `listitem.expand`, `listitem.collapse`.
- Dependencies/integration: tightly coupled to GTK4 internals via runtime `g_type_from_name("GtkBuiltinIcon")`, `"GtkColumnViewRowWidget"`, `"GtkListItemWidget"`; integrates with `GtkTreeListRow`, `GtkPopoverMenu`, `GtkGestureClick`, and row actions from surrounding list widgets.
- Risks/study notes: relies on private/internal GTK type names that can break across GTK versions; `PROP_EXPANDED` getter dereferences `self->list_row` without a null guard; `expander_contains_point()` mixes transformed `point.x/point.y` with original `x/y` for bounds checks; `set_child()` manually refs the child but later only unparents it, suggesting ownership/leak fragility.

## `sources/sysprof/src/sysprof/sysprof-tree-expander.h`
- Purpose: public API for the tree-expander widget.
- Important symbols/configuration: `G_DECLARE_FINAL_TYPE`, constructor `sysprof_tree_expander_new()`, accessors for menu model, icons, child/suffix widgets, list row, item extraction, and popover display.
- Dependencies/integration: exposes only GTK/GIO-facing types (`GtkWidget`, `GtkTreeListRow`, `GtkPopover`, `GMenuModel`, `GIcon`), making this widget reusable from UI templates or list factories.
- Risks/study notes: header matches most implementation surface cleanly; ownership semantics for child/suffix/list row are implicit and need checking at call sites.

## `sources/sysprof/src/sysprof/sysprof-util.c`
- Purpose: small UI/application utility helpers.
- Important symbols/configuration: `_gtk_widget_hide_with_fade()` animates opacity to zero over ~1 second using a tick callback; `_get_default_state_file()` builds `$XDG_DATA_HOME/<APP_ID_S>/recording-template.json`.
- Dependencies/integration: depends on GTK frame clocks/tick callbacks and GLib path helpers; likely used during document loading and recording-template persistence.
- Risks/study notes: repeated fade calls can stack multiple tick callbacks on the same widget; default-state path depends on `APP_ID_S` from build config.

## `sources/sysprof/src/sysprof/sysprof-util.h`
- Purpose: internal utility declarations shared across Sysprof UI code.
- Important symbols/configuration: `_gtk_widget_hide_with_fade()` and `_get_default_state_file()`.
- Dependencies/integration: GTK-based internal header, not a stable external API.
- Risks/study notes: underscore-prefixed names signal private/internal usage rather than ABI-stable API.

## `sources/sysprof/src/sysprof/sysprof-value-axis.c`
- Purpose: numeric `SysprofAxis` implementation for chart/value normalization.
- Important symbols/configuration: `SysprofValueAxis` stores `min_value`, `max_value`, cached `distance`; overrides `SysprofAxisClass` hooks `get_min_value`, `normalize`, and `is_pathological`; properties `min-value` and `max-value`.
- Dependencies/integration: depends on `sysprof-axis-private.h` for virtual hooks and `_sysprof_axis_emit_range_changed()`; intended for chart layers needing numeric normalization.
- Risks/study notes: `get_as_double()` unsets the temporary `GValue` before reading it in the transformable-path branch, which is a logic bug; normalization divides by `distance`, so correctness relies on pathological axes being filtered elsewhere.

## `sources/sysprof/src/sysprof/sysprof-value-axis.h`
- Purpose: public type/API for numeric axes.
- Important symbols/configuration: manual type macros, constructor `sysprof_value_axis_new()`, min/max getters and setters, autoptr cleanup.
- Dependencies/integration: sits on top of `sysprof-axis.h`; likely used by chart layers and normalized-series code.
- Risks/study notes: public API is small and direct; no explicit constructor defaults beyond caller-supplied min/max.

## `sources/sysprof/src/sysprof/sysprof-weighted-callgraph-view.c`
- Purpose: weighted callgraph UI variant that computes hit/self totals and wires them into sortable column views.
- Important symbols/configuration: private `AugmentWeight { size, total }`; `augment_weight()` updates per-frame and per-symbol summary weights; template callbacks compute fractions/hits for callers, descendants, and functions tabs; custom sorters compare normalized self/total weight.
- Dependencies/integration: extends `SysprofCallgraphView`; depends on private callgraph/frame/symbol augment APIs and UI template `/org/gnome/sysprof/sysprof-weighted-callgraph-view.ui`; uses `SysprofProgressCell` rendering.
- Risks/study notes: fractions divide by `root->total` with no visible zero guard; summary accounting avoids recursive double counting via `seen_symbol()`; sorting functions return ascending order and the loader forces descending sort on load.

## `sources/sysprof/src/sysprof/sysprof-weighted-callgraph-view.h`
- Purpose: public declaration for the weighted callgraph view widget.
- Important symbols/configuration: type macros and constructor declaration.
- Dependencies/integration: extends `SysprofCallgraphView`.
- Risks/study notes: header declares `sysprof_weighted_weighted_callgraph_view_new()` while implementation exports `sysprof_weighted_callgraph_view_new()`, a notable API mismatch that would break callers or linking.

## `sources/sysprof/src/sysprof/sysprof-window.c`
- Purpose: main Sysprof application window, handling document/session lifecycle, async capture loading, zoom/seek/save actions, and template-based UI composition.
- Important symbols/configuration: `SysprofWindow` holds `document`, `loader`, `session`, split-view/sidebar widgets, progress bar, and title; installs properties `document`, `loader`, `is-loaded`, `session`; actions include `win.open-capture`, `win.save-capture`, `session.zoom-*`, `session.seek-*`.
- Dependencies/integration: integrates with `SysprofDocument`, `SysprofDocumentLoader`, `SysprofSession`, recording templates, many section widgets, GTK `GtkFileDialog`, Adwaita split views, and resource template `/org/gnome/sysprof/sysprof-window.ui`.
- Risks/study notes: `sysprof_window_set_document()` asserts one-shot document/session initialization, so document replacement is unsupported; loading path binds loader fraction/message into UI then clears loader on completion; callgraph session options are surfaced as `GPropertyAction`s; error dialogs use deprecated `AdwMessageDialog` APIs behind ignore pragmas.

## `sources/sysprof/src/sysprof/sysprof-window.h`
- Purpose: public window API for creating/opening Sysprof capture windows.
- Important symbols/configuration: constructor `sysprof_window_new()`, open helpers for file and fd paths, getters for `SysprofDocument` and `SysprofSession`.
- Dependencies/integration: depends on Adwaita, libsysprof types, application/session/template types.
- Risks/study notes: API makes window creation available both from an already-loaded document and from lazy async open paths.

## `sources/sysprof/src/sysprof/sysprof-xy-layer-private.h`
- Purpose: private layout/state definition for XY chart layers.
- Important symbols/configuration: `SysprofXYLayer` stores `series_bindings`, `SysprofXYSeries`, `x_axis`, `y_axis`, normalized X/Y series, and `flip_y`; private helper `_sysprof_xy_layer_get_xy()`.
- Dependencies/integration: bridges `SysprofChartLayer`, `SysprofAxis`, `SysprofXYSeries`, and `SysprofNormalizedSeries`.
- Risks/study notes: this is internal structure ABI; consumers must not depend on layout outside the module.

## `sources/sysprof/src/sysprof/sysprof-xy-layer.c`
- Purpose: chart layer that projects an `SysprofXYSeries` through X/Y axes into normalized numeric arrays for drawing.
- Important symbols/configuration: properties `series`, `x-axis`, `y-axis`, `normalized-x`, `normalized-y`, `flip-y`; binding group mirrors series expressions into `normal_x`/`normal_y`; `_sysprof_xy_layer_get_xy()` returns normalized arrays only when both axes are non-pathological.
- Dependencies/integration: depends on `SysprofNormalizedSeries` update notifications to queue redraws; relies on axis private helper `_sysprof_axis_is_pathological()`.
- Risks/study notes: header declares `sysprof_xy_layer_new()` but this file does not implement it; axis/series changes are reflected through binding and normalized-series objects rather than bespoke recomputation code.

## `sources/sysprof/src/sysprof/sysprof-xy-layer.h`
- Purpose: public API for XY chart layers.
- Important symbols/configuration: constructor declaration, flip-Y getter/setter, series getter/setter, X/Y axis getter/setter.
- Dependencies/integration: extends `SysprofChartLayer` and uses `SysprofXYSeries` plus generic `SysprofAxis`.
- Risks/study notes: public surface is simple, but constructor presence should be verified against implementation because it is not visible in the source chunk.

## `sources/sysprof/src/sysprof/sysprof-xy-series-item-private.h`
- Purpose: private constructor declaration for per-item XY wrappers.
- Important symbols/configuration: `_sysprof_xy_series_item_new(item, x_expression, y_expression)`.
- Dependencies/integration: couples model items to GTK expressions for later numeric extraction.
- Risks/study notes: constructor is internal because ownership semantics are non-obvious and not suitable for public callers.

## `sources/sysprof/src/sysprof/sysprof-xy-series-item.c`
- Purpose: per-model-item wrapper object that evaluates X and Y `GtkExpression`s against an underlying item.
- Important symbols/configuration: `SysprofXYSeriesItem` stores `item`, `x_expression`, `y_expression`; readable `item` property; `sysprof_xy_series_item_get_x_value()` / `_get_y_value()` call `gtk_expression_evaluate()`.
- Dependencies/integration: used by `SysprofXYSeries` as its `series_item_type`, likely feeding normalized-series/chart code.
- Risks/study notes: `_sysprof_xy_series_item_new()` stores `item` without a visible `g_object_ref()`, but `finalize()` unrefs it, so correctness depends on callers transferring ownership; that is a significant ownership hazard if the base series code passes only a borrowed model item.

## `sources/sysprof/src/sysprof/sysprof-xy-series-item.h`
- Purpose: public accessors for XY series items.
- Important symbols/configuration: final GObject type, getters for item/X/Y values.
- Dependencies/integration: uses generic `GValue` output, allowing axis code to accept multiple numeric source types.
- Risks/study notes: header exposes evaluation helpers but not the constructor, reinforcing that items are created by the series framework.

## `sources/sysprof/src/sysprof/sysprof-xy-series.c`
- Purpose: `SysprofSeries` subclass that converts a `GListModel` into XY-valued series items using two GTK expressions.
- Important symbols/configuration: stores `x_expression` and `y_expression`; overrides `SysprofSeriesClass.get_series_item`; properties `x-expression` and `y-expression`; constructor `sysprof_xy_series_new(title, model, x_expression, y_expression)`.
- Dependencies/integration: relies on `sysprof-series-private.h` and private XY-series-item construction; expressions are GTK property/value expressions over list-model items.
- Risks/study notes: `sysprof_xy_series_set_y_expression()` notifies `PROP_X_EXPRESSION` instead of `PROP_Y_EXPRESSION`, so observers of Y-expression changes will miss updates; constructor consumes/ref-balances incoming model and expression objects after `g_object_new()`.

## `sources/sysprof/src/sysprof/sysprof-xy-series.h`
- Purpose: public API for XY data series.
- Important symbols/configuration: constructor taking model plus X/Y expressions, expression getters/setters, manual type macros, autoptr cleanup.
- Dependencies/integration: builds on `SysprofSeries`; designed for chart consumers that want declarative extraction from model items.
- Risks/study notes: expression ownership is important for callers because constructor signature marks them transfer-full in the implementation docs.

## `sources/sysprof/src/sysprof/sysprof.gresource.xml`
- Purpose: GTK resource manifest for the Sysprof UI and bundled assets.
- Important symbols/configuration: exports UI templates, menus, CSS, and symbolic SVG icons under `/org/gnome/sysprof`; `xml-stripblanks` preprocessing is enabled for most UI/XML assets.
- Dependencies/integration: resource paths match `gtk_widget_class_set_template_from_resource()` calls in widgets like `sysprof-window` and `sysprof-weighted-callgraph-view`.
- Risks/study notes: missing or renamed files here become runtime template/resource failures; it is also the canonical inventory of UI resources compiled into the frontend binary.

## `sources/sysprof/src/sysprofd/helpers.c`
- Purpose: privileged daemon helper routines for Linux process enumeration, proc/sys file access, perf-event opening, and process-info marshalling.
- Important symbols/configuration: `helpers_list_processes()`, `helpers_perf_event_open()`, `helpers_get_proc_file()/fd()`, `helpers_can_see_pids()`, async process listing, and `helpers_get_process_info(attributes)` producing `aa{sv}`.
- Dependencies/integration: Linux-specific code uses `/proc`, `/sys`, `perf_event_open`, GLib `GTask`, and D-Bus-facing `GVariant` dicts; consumed by `ipc-service-impl.c`.
- Risks/study notes: `helpers_perf_event_open()` whitelists specific vardict keys and rejects type mismatches with `EINVAL`; proc/sys path checks are prefix-based and intentionally restrictive; `helpers_get_process_info()` selectively loads expensive fields like `maps`/`mountinfo`, which can be large.

## `sources/sysprof/src/sysprofd/helpers.h`
- Purpose: exported helper API for the daemon-side IPC implementations.
- Important symbols/configuration: declarations for process listing, perf-event open, proc/sys access, and process-info retrieval; Linux headers are conditionally included for perf definitions.
- Dependencies/integration: central utility header shared across `ipc-service-impl.c` and possibly other privileged components.
- Risks/study notes: API is Linux-biased even though some functions degrade to `FALSE` on non-Linux builds.

## `sources/sysprof/src/sysprofd/ipc-rapl-profiler.c`
- Purpose: D-Bus profiler implementation that samples Intel/CPU power data via `turbostat` and writes it into a Sysprof capture stream.
- Important symbols/configuration: `IpcRaplProfiler` tracks `SysprofTurbostat`, capture writer, dynamically assigned counter IDs, mutex, and polling source; `CounterId` maps `(core,cpu)` to a base counter ID; `ipc_rapl_profiler_handle_start/stop()` implement the profiler interface.
- Dependencies/integration: generated `IpcProfilerSkeleton`, Polkit auth on `org.gnome.sysprof3.profile`, `SysprofCaptureWriter`, periodic polling with `g_timeout_add_seconds`, and `sysprof_turbostat_*()` for sample acquisition.
- Risks/study notes: `on_sample_cb()` mutates writer/counter state without taking `self->mutex`, while start/stop paths do lock, so concurrent callback vs stop is a thread-safety concern; `g_find_program_in_path("turbostat")` is only used as an availability check; counters are created lazily per `(core,cpu)` tuple and flushed after each batch.

## `sources/sysprof/src/sysprofd/ipc-rapl-profiler.h`
- Purpose: type declaration for the RAPL profiler D-Bus skeleton implementation.
- Important symbols/configuration: `IPC_TYPE_RAPL_PROFILER`, final type declaration, `ipc_rapl_profiler_new()`.
- Dependencies/integration: derives from generated `IpcProfilerSkeleton`.
- Risks/study notes: header is thin; all behavior lives in the `.c` file and generated D-Bus code.

## `sources/sysprof/src/sysprofd/ipc-service-impl.c`
- Purpose: main privileged D-Bus service implementation for perf-event access, `/proc`/`/sys` reads, process listing/info, CPU governor control, and `perf_event_paranoid` control.
- Important symbols/configuration: handlers `handle_list_processes`, `handle_get_proc_file/fd`, `handle_perf_event_open`, `handle_get_process_info`, `handle_set_governor`, `handle_set_paranoid`; Polkit authorization is enforced in `g_authorize_method`.
- Dependencies/integration: wraps helper functions from `helpers.c`, generated `IpcServiceSkeleton`, Unix FD passing, `/sys/devices/system/cpu/*/cpufreq`, and `/proc/sys/kernel/perf_event_paranoid`.
- Risks/study notes: governor availability is checked with `strstr()`, so partial-name matches are possible; proc-file IPC methods expose only `/proc` and `/sys`; file writes truncate and rewrite in a single shot, appropriate for sysfs knobs but without fsync/retry logic.

## `sources/sysprof/src/sysprofd/ipc-service-impl.h`
- Purpose: type declaration for the privileged service skeleton implementation.
- Important symbols/configuration: final `IpcServiceImpl` type and constructor `ipc_service_impl_new()`.
- Dependencies/integration: derives from generated `IpcServiceSkeleton`.
- Risks/study notes: header is purely declarative.

## `sources/sysprof/src/sysprofd/ipc-unwinder-impl.c`
- Purpose: D-Bus service that spawns `sysprof-live-unwinder`, wiring caller-supplied perf/event/capture FDs into the subprocess.
- Important symbols/configuration: `ipc_unwinder_impl_handle_unwind()` validates `stack_size`, consumes FD handles from `GUnixFDList`, assigns child FDs starting at 3, and spawns `PACKAGE_LIBEXECDIR "/sysprof-live-unwinder"` with `--stack-size`, `--event-fd`, `--perf-fd`, and `--capture-fd` arguments.
- Dependencies/integration: generated `IpcUnwinderSkeleton`, Polkit auth on the same `org.gnome.sysprof3.profile` action, GLib subprocess APIs, Unix FD passing.
- Risks/study notes: implementation is fire-and-forget after spawn, only logging on subprocess exit; unlike the other services it emits no visible activity signal, so daemon lifetime management depends on outer code; `stack_size` must be a multiple of page size, reflecting low-level unwinder buffer assumptions.

## `sources/sysprof/src/sysprofd/ipc-unwinder-impl.h`
- Purpose: type declaration for the unwinder D-Bus service implementation.
- Important symbols/configuration: final type and `ipc_unwinder_impl_new()`.
- Dependencies/integration: derives from generated `IpcUnwinderSkeleton`.
- Risks/study notes: no additional API beyond constructor.

## `sources/sysprof/src/sysprofd/meson.build`
- Purpose: build/install recipe for the privileged `sysprofd` daemon and its generated D-Bus interfaces.
- Important symbols/configuration: runs `gnome.gdbus_codegen()` for profiler/service/unwinder XML, builds `sysprofd` from daemon sources plus generated code, links GLib/GIO/GIO Unix/Polkit/libsysprof-capture, installs as PIE into `pkglibexecdir`.
- Dependencies/integration: also configures D-Bus service file, D-Bus bus policy, systemd unit, Polkit policy, and installs selected interface XML into `dbus-1/interfaces`.
- Risks/study notes: `install_data()` includes `Profiler.xml` and `Service.xml` but not `Unwinder.xml`, which is a packaging/API visibility gap if clients expect the unwinder introspection file to be installed.

## `sources/sysprof/src/sysprofd/org.gnome.Sysprof3.Profiler.xml`
- Purpose: D-Bus ABI definition for pluggable profiler endpoints.
- Important symbols/configuration: read-only `Capabilities` property (`a{sv}`), `Start(options, fd)` with Unix FD passing, and `Stop()`.
- Dependencies/integration: code-generated into `IpcProfiler*` types and implemented here by the RAPL profiler.
- Risks/study notes: `Capabilities` is documented as implementation-specific; no concrete capability schema is defined in the XML itself.

## `sources/sysprof/src/sysprofd/org.gnome.Sysprof3.Service.xml`
- Purpose: D-Bus ABI for the main privileged Sysprof service.
- Important symbols/configuration: methods for `PerfEventOpen`, `GetProcFile`, `GetProcFd`, `ListProcesses`, `GetProcessInfo`, `SetGovernor`, and `SetParanoid`; several methods use Unix FD passing.
- Dependencies/integration: directly drives the generated `IpcService` skeleton/proxy code used by `ipc-service-impl.c`.
- Risks/study notes: `GetProcFile`/`GetProcFd` paths are typed as `ay` even though the implementation treats them like C strings, so callers must respect NUL-terminated string expectations despite the byte-array ABI.

## `sources/sysprof/src/sysprofd/org.gnome.Sysprof3.Unwinder.xml`
- Purpose: D-Bus ABI for starting live stack unwinding from perf streams.
- Important symbols/configuration: `Unwind(stack_size, perf_fds, event_fd, capture_fd)` with Unix FD passing; `perf_fds` is `a(hi)` mapping fd handles to CPU numbers.
- Dependencies/integration: code-generated into `IpcUnwinder*` types and implemented by `ipc-unwinder-impl.c`.
- Risks/study notes: the comment labels `capture_fd` as “(out)” but the actual argument direction is `in`; the method contract is therefore clearer in the signature than in the prose.

## `sources/sysprof/src/sysprofd/org.gnome.Sysprof3.conf.in`
- Purpose: D-Bus bus policy template for the system service.
- Important symbols/configuration: only `root` may own `org.gnome.Sysprof3`; default policy allows any peer to send to and receive from the service owner.
- Dependencies/integration: configured and installed by Meson into `dbus-1/system.d`.
- Risks/study notes: authorization for dangerous operations is intentionally deferred to Polkit/method handlers rather than bus-level sender restrictions.

## `sources/sysprof/src/sysprofd/org.gnome.Sysprof3.service.in`
- Purpose: system D-Bus activation file for `org.gnome.Sysprof3`.
- Important symbols/configuration: launches `@sysprofdprivdir@/sysprofd` as `User=root` and binds activation to `sysprof3.service`.
- Dependencies/integration: template is configured by Meson and cooperates with the systemd unit.
- Risks/study notes: root execution is explicit here; service hardening is not visible in this template.

## `sources/sysprof/src/sysprofd/org.gnome.sysprof3.policy.in`
- Purpose: Polkit policy template for privileged profiling operations.
- Important symbols/configuration: action `org.gnome.sysprof3.profile`, generic description/message, and default `auth_admin_keep` for all contexts.
- Dependencies/integration: referenced by all D-Bus `g_authorize_method` checks in the daemon.
- Risks/study notes: broad `auth_admin_keep` defaults mean authorization can be cached, reducing repeated prompts for subsequent profiling actions.

## `sources/sysprof/src/sysprofd/sysprof-turbostat.c`
- Purpose: thin wrapper around the external `turbostat` tool, parsing tab-separated power samples and surfacing them to callbacks.
- Important symbols/configuration: manual refcounted `SysprofTurbostat`; `sysprof_turbostat_start()` spawns `turbostat -T Celcius -i 100000`, captures stdout via `GIOChannel`, `sysprof_turbostat_sample()` sends `SIGUSR1`, and `sysprof_turbostat_watch_cb()` parses columns into `SysprofTurbostatSample`.
- Dependencies/integration: used by `ipc-rapl-profiler.c`; depends on GLib spawn, Unix signals, nonblocking IO, and stable `turbostat` column names like `PkgWatt`, `CorWatt`, `GFXWatt`, `RAMWatt`, `Core`, `CPU`.
- Risks/study notes: parsing checks `errno == ERANGE` without visibly resetting `errno` before each conversion; child shutdown sends `SIGTERM` but there is no visible `waitpid()`/`g_spawn_close_pid()`, so child reaping deserves scrutiny; only `G_IO_IN` is watched, so EOF/error handling is minimal.

## `sources/sysprof/src/sysprofd/sysprof-turbostat.h`
- Purpose: public daemon-internal API for turbostat sampling.
- Important symbols/configuration: opaque `SysprofTurbostat`, sample struct with core/cpu and four watt fields, lifecycle/sample functions, autoptr cleanup.
- Dependencies/integration: callback-based API lets the RAPL profiler receive batches of parsed samples.
- Risks/study notes: callback type is generic `GFunc`, so callers need to know the actual payload contract (`GArray*` of `SysprofTurbostatSample`).

## `sources/sysprof/src/sysprofd/sysprof3.service.in`
- Purpose: systemd unit template for the Sysprof daemon.
- Important symbols/configuration: `Type=dbus`, `BusName=org.gnome.Sysprof3`, `ExecStart=@sysprofdprivdir@/sysprofd`.
- Dependencies/integration: complements the D-Bus activation file and is installed by Meson into the system unit directory.
- Risks/study notes: no visible sandboxing, restart policy, or hardening options are configured here.

## `sources/systemtap/AUTHORS.sh`
- Purpose: maintenance script to regenerate an `AUTHORS` file from Git history.
- Important symbols/configuration: `git shortlog -s ${1-}` followed by `cut -b8-` to strip commit counts; comments describe optional commit-range usage.
- Dependencies/integration: relies on `.mailmap` canonicalization in Git.
- Risks/study notes: output formatting depends on `git shortlog` spacing staying compatible with `cut -b8-`, which is brittle.

## `sources/systemtap/Makefile.am`
- Purpose: top-level Automake build script for the SystemTap subtree, defining binaries, scripts, feature gates, install rules, tests, packaging, and helper targets.
- Important symbols/configuration: feature-heavy conditionals such as `BUILD_TRANSLATOR`, `HAVE_NSS`, `BUILD_SERVER`, `HAVE_DYNINST`, `BUILD_CRASHMOD`; large `stap_SOURCES`; generated `git_version.h`; install hooks that rewrite scripts; test targets (`check-local`, `installcheck*`, `runcheck`); RPM/gcov/uprobes helpers.
- Dependencies/integration: builds many binaries (`stap`, `stapvirt`, signing/server tools), installs runtime/tapset assets, and coordinates subdirs `java`, `python`, `staprun`, `stapbpf`, etc.
- Risks/study notes: this file is effectively the SystemTap build graph; complexity is high and many behaviors are shell-scripted at install time (`sed -i` rewriting, recursive `find`/`install` loops), which is powerful but portability- and maintenance-sensitive.
