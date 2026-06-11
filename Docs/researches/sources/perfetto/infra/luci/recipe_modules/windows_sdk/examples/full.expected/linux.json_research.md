# Research: sources/perfetto/infra/luci/recipe_modules/windows_sdk/examples/full.expected/linux.json

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/perfetto/include/perfetto/tracing/tracing_policy.h`
Purpose: public extension point for policy checks around tracing consumer session creation.

- `TracingPolicy` is an exported abstract interface; all callbacks run on an internal Perfetto thread.
- `ShouldAllowConsumerSessionArgs` carries `BackendType` plus an async-capable `result_callback(bool)`.
- Integration role: lets embedders gate new consumer connections before a tracing session is created; comments cite Chrome enterprise policy as a use case.
- Dependencies are minimal: `std::function`, export macros, and `backend_type.h`.
- Risk/study note: callers must always invoke `result_callback`, potentially from another thread; the API intentionally allows async decisions, so missed callbacks would stall/abort session setup logic.

## `sources/perfetto/include/perfetto/tracing/track.h`
Purpose: core public model for trace tracks, track descriptors, and track metadata registration.

- `Track` is the base value type with `uuid` and `parent_uuid`; default parent is the current process track, and UUIDs are mixed with process identity to reduce collisions.
- Important constructors/helpers: `Track::Global`, `Track::FromPointer`, `Track::ThreadScoped`, `CompileTimeHash`, `MakeProcessTrack`, `MakeThreadTrack`.
- Concrete track types: `ProcessTrack`, `ThreadTrack`, `NamedTrack`, `CounterTrack`; each adds serialization and metadata shaping for different trace concepts.
- `NamedTrack` supports sibling merge behavior via descriptor enums and optional string/integer merge keys.
- `CounterTrack` is a fluent immutable builder for counter metadata: unit, type, category, multiplier, incremental flag.
- Internal integration point: `internal::TrackRegistry` stores serialized descriptors keyed by UUID, exposes `InitializeInstance`, `UpdateTrack`, `EraseTrack`, and `SerializeTrack`.
- Dependencies span process/thread utilities, platform IDs, protozero/protobuf-generated descriptor types, FNV-1a hashing, and tracing internals.
- Risks/study notes: several APIs require stable/static lifetimes for names or unit strings; pointer-derived IDs are only safe with non-global parents or explicit termination discipline; `TrackRegistry` uses a global singleton and coarse mutex around a `std::map`, so correctness depends on initialization order and consistent UUID generation.

## `sources/perfetto/include/perfetto/tracing/track_event.h`
Purpose: primary public macro layer for instrumenting Perfetto track events.

- Defines category namespace mechanics: `PERFETTO_DEFINE_CATEGORIES`, namespaced variants, `PERFETTO_TRACK_EVENT_STATIC_STORAGE`, and selection macros for multi-namespace programs.
- `PERFETTO_DEFINE_TEST_CATEGORY_PREFIXES` marks selected prefixes as dynamic/test-only categories.
- Main event macros: `TRACE_EVENT_BEGIN`, `TRACE_EVENT_END`, scoped `TRACE_EVENT`, `TRACE_EVENT_INSTANT`, `TRACE_COUNTER`, and `TRACE_EVENT_CATEGORY_ENABLED`.
- The large header comment documents supported argument patterns: optional track override, timestamp override, debug annotations, and typed lambda writers.
- Integration role: thin public façade over internal components from `track_event_data_source.h`, `track_event_internal.h`, and `track_event_macros.h`.
- Dependencies include `track.h`, category registry, string helpers, and generated `track_event.pbzero.h`.
- Risks/study notes: category definitions and static storage must be set up correctly per namespace or tracepoints will miscompile/misbehave; comments explicitly require static-lifetime event names unless written dynamically through `EventContext`.

## `sources/perfetto/include/perfetto/tracing/track_event_args.h`
Purpose: helper arguments for inline flow annotations on track events.

- `internal::FlowImpl<Traits>` wraps a `flow_id_` and acts as a callable writing flow IDs into `EventContext`.
- Supported constructors: `ProcessScoped`, `FromPointer`, and `Global`, each with optional `named_scope` hashing via `Fnv1a`.
- `DefaultFlowTraits` emits `add_flow_ids`; `TerminatingFlowTraits` emits `add_terminating_flow_ids`.
- Public aliases: `perfetto::Flow` and `perfetto::TerminatingFlow`.
- Integration role: lets `TRACE_EVENT(..., perfetto::Flow::ProcessScoped(...))` add flow linkage without custom lambdas.
- Risk/study note: pointer-based flows can collide after object reuse; the comment explicitly recommends emitting a terminating flow from destructors.

## `sources/perfetto/include/perfetto/tracing/track_event_category_registry.h`
Purpose: compile-time and runtime registry for trace event categories.

- `Category` stores name, optional description, up to four tags, and compile-time parsed group-member lengths.
- Important APIs: `SetDescription`, `SetTags`, `Group`, `FromDynamicCategory`, `IsGroup`, `ForEachGroupMember`.
- `DynamicCategory` is the explicit wrapper for runtime category names, forcing users to opt into more expensive dynamic behavior.
- Internal helpers implement prefix matching for test categories and constexpr string/group validation.
- `internal::TrackEventCategoryRegistry` stores category array plus per-category `std::atomic<uint8_t>` enable state, and exposes category lookup, validation, and per-instance enable/disable hooks.
- Integration role: macro expansion in `track_event.h` depends on constexpr `Find()` to turn category literals into registry indices at compile time.
- Risks/study notes: invalid category names intentionally collapse to `nullptr` until later static-check failure; category groups are capped at four entries; state storage assumes enough bits for `kMaxDataSourceInstances`.

## `sources/perfetto/include/perfetto/tracing/track_event_interned_data_index.h`
Purpose: templated infrastructure for custom interned-data dictionaries used by track events.

- Trait families:
  - `BigInternedDataTraits`: `unordered_map` keyed by full value.
  - `SmallInternedDataTraits`: `map` keyed by full value.
  - `HashedInternedDataTraits`: stores only hash keys, trading memory for collision risk.
- `TrackEventInternedDataIndex<InternedDataType, FieldNumber, ValueType, Traits>` derives from `BaseTrackEventInternedDataIndex`.
- Main API is `Get(...)`, which looks up or inserts an IID and serializes new interned data through `InternedDataType::Add(...)`.
- `GetOrCreateIndexForField` binds a field number to one index inside `TrackEventIncrementalState`, with DCHECK-only type/function-pointer consistency checks.
- Integration role: bridge between event-writing code and `interned_data.proto` fields.
- Risks/study notes: hashed traits explicitly assume no collisions; anonymous-namespace or duplicated index definitions can trip the corruption guard; there is a fixed-size interned-data index table and exhaustion ends in `PERFETTO_CHECK(false)`.

## `sources/perfetto/include/perfetto/tracing/track_event_legacy.h`
Purpose: compatibility shim mapping legacy Chrome/V8 trace-event macros onto Perfetto track events.

- Disabled by default unless `PERFETTO_ENABLE_LEGACY_TRACE_EVENTS` is set to `1`.
- Declares `legacy::ConvertThreadId<T>` customization point plus specialization for `PerfettoLegacyCurrentThreadId`.
- Internal macros route phases, flags, thread IDs, IDs, timestamps, and scopes onto Perfetto tracks using `PERFETTO_INTERNAL_TRACK_EVENT_WITH_METHOD`.
- Exposes a large subset of legacy macros: scoped events, instant events, counters, async/nestable async events, metadata, clock sync, object lifecycle, and category-enabled helpers.
- Integration role: preserves old instrumentation call sites while emitting modern Perfetto track events.
- Dependencies are `track_event.h` plus many internal legacy helpers defined elsewhere.
- Risks/study notes: this file is macro-heavy and sensitive to flag semantics; several behaviors are emulated by choosing tracks rather than reproducing legacy fields exactly; dynamic-string “COPY” forms allocate/copy and are costlier than static-name paths.

## `sources/perfetto/include/perfetto/tracing/track_event_state_tracker.h`
Purpose: stateful decoder helper for reconstructing track-event context while intercepting trace packets.

- `TrackEventStateTracker` models three layers of state:
  - `SessionState`: shared non-thread-bound tracks by UUID.
  - `SequenceState`: per-writer defaults, interned names/categories, timestamp state, clock state.
  - `Track`: per-track metadata plus stack of open slices.
- `StackFrame` captures begin-slice state, including either direct or interned name/category references.
- `ParsedTrackEvent` wraps a decoded `TrackEvent` and normalized metadata like absolute timestamp, duration, stack depth, category/name, and name hash.
- `Delegate` is the integration surface: `GetSessionState`, `OnTrackUpdated`, `OnTrackEvent`.
- Main entrypoint is `ProcessTracePacket(...)`; incremental-state refresh is factored into `UpdateIncrementalState(...)`.
- Dependencies are protobuf decoder types, protozero chars, and STL containers.
- Risks/study notes: correctness depends on callers passing the right `SequenceState` for each packet sequence; name/category storage can come from interned tables or inline fields, so consumers must respect the callback lifetime note.

## `sources/perfetto/infra/bigtrace/clickhouse/clickhouse-config.yaml`
Purpose: Kubernetes `ConfigMap` injecting ClickHouse server configuration.

- Provides `config.xml` with `listen_host=0.0.0.0`, data path `/data/clickhouse`, local user directory under `/data/`, and `user_scripts_path=/var/lib/perfetto-clickhouse`.
- Integration role: mounted by the ClickHouse deployment as a config fragment.
- Risk/study note: the config is minimal and assumes writable mounts at `/data` and `/var/lib/perfetto-clickhouse`; no auth, storage policy, or replication settings are visible here.

## `sources/perfetto/infra/bigtrace/clickhouse/clickhouse-deployment.yaml`
Purpose: single-replica Kubernetes deployment for ClickHouse in Bigtrace infra.

- Mounts the config `ConfigMap` and a PVC named `clickhouse`.
- Exposes ports `8123` and `9000`.
- Sets `BIGTRACE_ORCHESTRATOR_ADDRESS` env var, but the value is left as a placeholder comment.
- Requests/limits are `300m/600m` CPU and `2Gi/4Gi` memory.
- Integration role: runtime for ClickHouse storage/query service, backed by the YAML config above.
- Risks/study notes: image and orchestrator address are intentionally unset placeholders; deployment is not runnable until templated; only one replica implies no HA.

## `sources/perfetto/infra/bigtrace/clickhouse/clickhouse-ilb.yaml`
Purpose: internal load balancer service for ClickHouse.

- GKE annotation `networking.gke.io/load-balancer-type: "Internal"` requests an internal LB.
- Exposes service port `80` to target container port `9000`.
- Selects pods labeled `app: clickhouse`.
- Integration role: provides cluster-internal TCP access to ClickHouse’s native port.
- Risk/study note: external port `80` masking backend `9000` is convenient but non-obvious for operators and clients.

## `sources/perfetto/infra/bigtrace/clickhouse/clickhouse-pv.yaml`
Purpose: static `PersistentVolume` definition for ClickHouse data.

- Declares `6Gi` capacity, `ReadWriteOnce`, storage class `standard-rwo`, `hostPath: /mnt/clickhouse`, reclaim policy `Retain`.
- Integration role: backing volume for the ClickHouse PVC/Deployment.
- Risk/study note: `hostPath` ties storage to a specific node and is not portable/managed like cloud disks; capacity here conflicts with the PVC request below.

## `sources/perfetto/infra/bigtrace/clickhouse/clickhouse-pvc.yaml`
Purpose: `PersistentVolumeClaim` for ClickHouse storage.

- Requests `ReadWriteOnce` and `64Gi` of storage.
- Integration role: claim consumed by the ClickHouse deployment.
- Risk/study note: this does not specify a storage class and requests `64Gi`, which does not match the provided `6Gi` PV; with only the shown manifests, binding would fail unless another suitable PV/storage class exists.

## `sources/perfetto/infra/bigtrace/docker/compose.yaml`
Purpose: local container-compose topology for Bigtrace.

- Defines `worker` with replicated deployment count `3`, built from `./worker/Dockerfile`.
- Defines `orchestrator` built from `./orchestrator/Dockerfile`, published on `5051`, depending on `worker`.
- Integration role: local/dev orchestration parallel to the Kubernetes manifests.
- Risk/study note: only build and port wiring are shown; worker service exposure and network details are implicit defaults.

## `sources/perfetto/infra/bigtrace/gke/orchestrator-deployment.yaml`
Purpose: GKE deployment for the Bigtrace orchestrator.

- Runs `/perfetto/out/dist/orchestrator_main` with args `-l worker:5052 -r dns:/// -s 0.0.0.0:5051 -t 100`.
- Image field is a placeholder for Artifact Registry.
- Requests and limits both pin CPU to `7`.
- Integration role: central coordinator targeting the headless `worker` service via DNS.
- Risk/study note: image must be templated before use; high fixed CPU reservation may constrain scheduling.

## `sources/perfetto/infra/bigtrace/gke/orchestrator-ilb.yaml`
Purpose: internal load balancer service for the orchestrator.

- Internal GKE load balancer, service port `80` to target `5051`.
- Selects `app: orchestrator`.
- Integration role: entrypoint to the orchestrator from inside the VPC.
- Risk/study note: same port-remapping caveat as the ClickHouse ILB.

## `sources/perfetto/infra/bigtrace/gke/worker-deployment.yaml`
Purpose: GKE deployment for Bigtrace workers.

- Replica count is `5`.
- Exposes container port `5052`.
- Uses placeholder image and requests CPU `7`.
- Integration role: worker pool discovered by the orchestrator through the service below.
- Risk/study note: no limits, no readiness/liveness probes, and no image value are present in the shown manifest.

## `sources/perfetto/infra/bigtrace/gke/worker-service.yaml`
Purpose: headless Kubernetes service for worker peer discovery.

- `clusterIP: None` creates DNS entries for individual worker pods.
- Exposes port `5052` and selects `app: worker`.
- Integration role: matches the orchestrator’s `worker:5052` target and `dns:///` resolver usage.
- Study note: this is infrastructure for service discovery rather than load balancing.

## `sources/perfetto/infra/bigtrace/minikube/orchestrator-deployment.yaml`
Purpose: Minikube deployment for the orchestrator.

- Uses local image `docker.io/library/orchestrator_image:latest` with `imagePullPolicy: Never`.
- Single replica, label `app: orchestrator-deployment`, container port `5051`.
- Integration role: local-cluster equivalent of the GKE orchestrator.
- Risk/study note: unlike the GKE manifest, no explicit command/args are shown, so runtime behavior must come from the image entrypoint.

## `sources/perfetto/infra/bigtrace/minikube/orchestrator-service.yaml`
Purpose: Minikube `NodePort` service for orchestrator access.

- Exposes `5051` internally and `30051` as the node port.
- Selects `app: orchestrator-deployment`.
- Integration role: simple external access path in Minikube.
- Study note: label key differs from GKE (`orchestrator-deployment` vs `orchestrator`), so manifests are environment-specific rather than shared.

## `sources/perfetto/infra/bigtrace/minikube/worker-deployment.yaml`
Purpose: Minikube deployment for workers.

- Three replicas, local image `docker.io/library/worker_image:latest`, `imagePullPolicy: Never`, container port `5052`.
- Integration role: local worker pool corresponding to the headless service below.
- Risk/study note: no resource settings or probes are declared.

## `sources/perfetto/infra/bigtrace/minikube/worker-service.yaml`
Purpose: headless service for worker discovery in Minikube.

- `clusterIP: None`, TCP port `5052`, selector `app: worker`.
- Integration role: enables direct pod discovery for orchestrator-to-worker communication.
- Study note: this mirrors the GKE headless-service pattern.

## `sources/perfetto/infra/ci/Makefile`
Purpose: top-level build/deploy/ops driver for Perfetto CI worker infrastructure.

- Imports generated config via `python3 config.py makefile`.
- Build targets produce worker and sandbox container images; `.deps/*` stamp files cache build completion.
- `push` publishes `${WORKER_IMG}` and `${SANDBOX_IMG}`.
- GCE flow:
  - uploads `worker/gce-startup-script.sh` to GCS using a content hash in the path;
  - recreates a GCE instance template with nested virtualization, COS image, SSDs, metadata-driven startup config;
  - creates/deletes regional managed instance groups and autoscaling policy.
- Includes frontend deployment and ad hoc single-worker test VM targets.
- Integration role: operational glue between Docker images, GCS, GCE instance templates, and managed instance groups.
- Risks/study notes: autoscaler debug recipe appears line-broken in a fragile way; most ops are destructive/recreate-based; instance-template metadata is the main config channel into workers.

## `sources/perfetto/infra/ci/common_utils.py`
Purpose: shared CI helper library for auth, secrets, GitHub tokens, HTTP requests, timestamps, and logging.

- Caches Google OAuth2 creds in `cached_oauth2_creds`; `SCOPES` is a mutable global callers are expected to populate.
- Secret/GitHub helpers:
  - `get_secret`
  - `get_github_installation_token`
  - `get_github_registration_token`
- HTTP helpers:
  - `req_async` runs `req` in a thread pool.
  - `req` builds authenticated JSON requests, optionally returning Firebase ETags and raising `ConcurrentModificationError` on HTTP 412.
- Utility helpers: `parse_iso_time`, `utc_now_iso`, `defer`, `init_logging`.
- Dependencies include `google.auth`, `requests`, `jwt`, asyncio, and config constants.
- Risks/study notes: `req` assumes `SCOPES` is populated before use and unconditionally writes `Authorization`; `headers={}`-style mutable defaults are avoided here except elsewhere; error handling outside status 200/412 is generic.

## `sources/perfetto/infra/ci/config.py`
Purpose: single-source configuration module for CI infra, reusable from Python and Makefiles.

- Defines GitHub app IDs, project/resource names, image names, timeout values, trust regex, GCE autoscaling/template parameters, OAuth scopes, and sandbox service account.
- CLI modes:
  - `makefile`: writes `.deps/config.mk` containing `override KEY=value` lines for uppercase config entries.
  - `js`: emits JS source embedding the config as JSON.
- Integration role: shared config input for Makefiles, backend/frontend Python, and generated browser config.
- Risks/study notes: `makefile` generation carries Python 2 compatibility shims (`long`, `basestring`); config includes production identifiers directly, so consumers are tightly coupled to this file’s naming.

## `sources/perfetto/infra/ci/frontend/Makefile`
Purpose: build/test/deploy driver for the App Engine frontend.

- Imports shared config from `../config.py`.
- `test` launches the local dev App Engine server after `gcloud auth application-default login --impersonate-service-account ...`.
- `deploy` runs `gcloud app deploy` for `app.yaml` and `cron.yaml`.
- Generates local copies of `config.py`, `common_utils.py`, and browser `static/config.js`.
- Downloads pinned Mithril `1.1.6` with a SHA1 check.
- Integration role: prepares the frontend package and manages deployment to App Engine.
- Risk/study note: vendored third-party asset pinning is manual; local copied config/modules can drift if targets are bypassed.

## `sources/perfetto/infra/ci/frontend/app.yaml`
Purpose: App Engine service definition for the CI frontend.

- Python 3.12 runtime, service `default`.
- Serves `/` as static `index.html`, `/static/` as static directory, and routes `/gh/.*` to the Python app.
- `secure: always` and 301 redirect for root HTTP.
- Integration role: splits static UI delivery from backend GitHub/metrics API handlers.
- Study note: only `/gh/*` hits application code.

## `sources/perfetto/infra/ci/frontend/cron.yaml`
Purpose: App Engine cron configuration.

- Single job calls `/gh/update_metrics` every 2 minutes.
- Integration role: periodic metrics computation/Stackdriver publishing loop for CI queue and runtime metrics.
- Risk/study note: queue length autoscaling depends on this endpoint staying healthy.

## `sources/perfetto/infra/ci/frontend/index.yaml`
Purpose: App Engine Datastore index config.

- Contains only `indexes:` and `# AUTOGENERATED`.
- Integration role: placeholder for generated datastore indexes; none are currently defined in the provided file.
- Study note: current `MetricFlag` usage in `main.py` likely does not require composite indexes.

## `sources/perfetto/infra/ci/frontend/main.py`
Purpose: Flask App Engine backend serving CI/GitHub data and exporting Stackdriver metrics.

- Sets required OAuth scopes at import time and initializes global `ndb.Client`.
- GitHub endpoints:
  - `/gh/pulls`, `/gh/checks/<sha>`, `/gh/patchsets/<pr>`, `/gh/commits/main`, `/gh/runners`, `/gh/workflows`
  - all proxy or aggregate GitHub REST data using an installation token cached for 1 hour.
- Metrics endpoints/logic:
  - `/_ah/start` calls `create_stackdriver_metric_definitions`.
  - `/gh/update_metrics` computes queue length and successful-workflow timing metrics, writes them via `write_metrics`, and deduplicates with Datastore `MetricFlag`.
- Job-name normalization uses `JOB_TYPE_RE`; SHA validation uses `HEX_RE`.
- Integration role: operational API behind the CI dashboard and autoscaler signal generation.
- Risks/study notes: `gh_req(headers={}, params={})` uses mutable default dicts; many GitHub calls lack explicit error handling/rate-limit logic; `datetime.fromisoformat` is used on GitHub timestamps and assumes acceptable formatting; duplicate metric suppression is per-workflow ID only.

## `sources/perfetto/infra/ci/frontend/stackdriver_metrics.py`
Purpose: metric descriptor catalog for custom Stackdriver metrics.

- Defines four metrics: `ci_job_queue_len`, `ci_job_queue_time`, `ci_job_run_time`, `ci_cl_completion_time`.
- All metric types are namespaced under `custom.googleapis.com/<PROJECT>/...`.
- Queue/run/completion timings are `INT64` seconds; queue length is an `INT64` gauge.
- Integration role: consumed by `main.py` both for descriptor creation and for type lookup during time-series writes.
- Study note: only `job_type` is modeled as a label, and only on job timing metrics.

## `sources/perfetto/infra/ci/frontend/static/index.html`
Purpose: single-page shell for the CI dashboard.

- Loads Google Material Icons, Source Sans Pro, `xterm` CSS, local stylesheet, Mithril, generated `config.js`, and `script.js`.
- Body is empty; rendering is entirely client-side.
- Integration role: static entrypoint for the Mithril app.
- Risk/study note: `xterm` CSS is referenced but no terminal-related JS is visible in the provided subset.

## `sources/perfetto/infra/ci/frontend/static/script.js`
Purpose: client-side Mithril app for CI status, runners, workflows, and patchset/job views.

- Global state tracks PRs, checks, patchsets, main-branch commits, runners, workflow runs, row expansion state, and redraw throttling.
- Routes:
  - `/cls` and `/cls/:cl` render CL/pre-submit + post-submit tables.
  - `/jobs` and `/jobs/:jobId` render runner/workflow tables.
- `JOB_TYPES` encodes expected job columns and drives table structure.
- Fetch layer hits backend endpoints `/gh/*`, normalizes GitHub check names with regex, and maps statuses to Material icons.
- `scheduleRedraw` batches view updates via `requestAnimationFrame`.
- Integration role: browser UI over the Flask API defined in `main.py`.
- Risks/study notes: comments still mention Gerrit in places although the implementation is GitHub-based; many fetches lack robust error handling; `term`, `fitAddon`, and `searchAddon` are declared but unused in the visible code.

## `sources/perfetto/infra/ci/frontend/static/style.css`
Purpose: styling for the CI dashboard.

- Establishes a fixed-height header/nav layout and scrollable main content.
- Styles the CL/job tables, status colors, expandable rows, nested patchset rows, and log dropdown.
- Uses the Source Sans Pro font and a green/red/gray status palette.
- Integration role: presentation layer matched to the DOM structure in `script.js`.
- Study note: selectors assume specific generated classes like `.workflow.in_progress`, `.closed`, `.offline`, and `.expand.expanded`.

## `sources/perfetto/infra/ci/sandbox/sandbox_entrypoint.sh`
Purpose: container entrypoint for one ephemeral GitHub Actions runner sandbox.

- Copies `github-action-runner` into `/tmp`, configures it with `./config.sh --unattended --ephemeral --replace`, and reads the registration token from `GITHUB_TOKEN_PATH`.
- Points gcloud at a delegated token file via `auth/access_token_file` and enables parallel composite uploads.
- Installs a `SIGTERM` trap that stops the running job process and deregisters the runner with `./config.sh remove`.
- Runs the GitHub runner with `GITHUB_TOKEN="" ./run.sh`.
- Integration role: innermost sandbox job executor launched by `sandbox_runner.py`.
- Risks/study notes: cleanup depends on receiving `SIGTERM`; the script assumes bundled runner files and gcloud are already in the image.

## `sources/perfetto/infra/ci/worker/gce-startup-script.sh`
Purpose: GCE VM startup script for bootstrapping the outer worker container host.

- Reads `worker-img` from instance metadata.
- Enables all `/dev/nvme0n*` devices as swap, remounts `/tmp` large and executable, and disables ASLR via `kernel.randomize_va_space=0`.
- Launches the worker container privileged, host-networked, log-driver `gcplogs`, with `/tmp` and Docker socket mounted.
- Integration role: first boot action for managed CI worker VMs created by the Makefile.
- Risks/study notes: ASLR disablement and privileged Docker are deliberate but high-risk; comments note TSan/sandbox constraints as the reason; startup assumes NVMe local SSD presence.

## `sources/perfetto/infra/ci/worker/sandbox_runner.py`
Purpose: supervisor-managed process that launches one sandbox container hosting one ephemeral GitHub Actions runner.

- Builds a unique container name from host name plus `SANDBOX_ID`.
- On signals, stops the sandbox container and exits.
- `create_sandbox_token` impersonates `SANDBOX_SVC_ACCOUNT` to mint a short-lived access token written atomically to disk.
- `main()`:
  - refreshes `/tmp/perfetto_ci_lastrun`,
  - removes stale containers,
  - constructs `docker run` with isolated `sandbox` network, `SYS_PTRACE`, DNS override, gcplogs, and a per-run `/tmp` bind mount,
  - writes GitHub registration token and delegated service token into that mount,
  - refreshes the delegated token every 50 minutes while the container is alive.
- Integration role: middle layer between the privileged worker container and the inner sandbox runner container.
- Risks/study notes: container isolation still shares the host Docker daemon indirectly through the outer worker; token refresh is file-based and assumes the sandbox rereads/accesses the token file as needed.

## `sources/perfetto/infra/ci/worker/worker_entrypoint.sh`
Purpose: entrypoint for the privileged outer worker container running on each CI VM.

- Reads `num-workers` and `sandbox-img` from instance metadata.
- Pulls the latest sandbox image.
- Recreates a dedicated Docker bridge network `sandbox` and inserts an iptables `DOCKER-USER` reject rule blocking metadata-server access to `169.254.0.0/16`.
- Generates a `supervisord.conf` that starts `NUM_WORKERS` copies of `sandbox_runner.py`, each with a distinct `SANDBOX_ID`, and autorestarts them.
- Integration role: process supervisor and network-policy setup for parallel sandbox runners on a single VM.
- Risks/study notes: metadata blocking is network-based and specific to the `sandbox` bridge; failure to maintain that network/iptables state would weaken service-account isolation.

## `sources/perfetto/infra/config/recipes.cfg`
Purpose: LUCI recipes package manifest.

- Declares `api_version: 2`, project/repo identifiers, and recipe roots.
- Pins external dependencies `depot_tools` and `recipe_engine` to exact revisions on `refs/heads/main`.
- Integration role: input for `recipes.py --package ...` and LUCI recipe generation/testing.
- Study note: dependency versions are explicitly pinned here rather than floating.

## `sources/perfetto/infra/gae-internal/app.yaml`
Purpose: App Engine config for an internal Flask service.

- Python 3.12 runtime, Gunicorn entrypoint `main:app`.
- `instance_class: F1`, automatic scaling capped at `2` instances.
- Integration role: deployment wrapper for the internal extension-serving app.
- Study note: very small instance class suggests lightweight request handling.

## `sources/perfetto/infra/gae-internal/main.py`
Purpose: minimal Flask proxy serving files from a GCS bucket with CORS restrictions.

- Enables CORS for `https://ui.perfetto.dev` and `http://localhost:10000`.
- Hardcodes `BUCKET_NAME = "perfetto-ui-internal"` and `BASE_PREFIX = "extension-server-v1"`.
- `serve(path)` normalizes paths with `posixpath.normpath`, rejects traversal/absolute-path attempts, checks blob existence, downloads bytes, and returns the blob’s content type.
- Integration role: controlled HTTP frontend over GCS-stored extension assets.
- Risks/study notes: every request performs existence check plus full download; no caching headers or streaming behavior are visible; path traversal handling is explicit and is the main security-sensitive logic.

## `sources/perfetto/infra/git_mirror_bot/Makefile`
Purpose: operational shortcuts for the Git mirror bot VM.

- Defines project, VM name, and zone.
- Targets:
  - `ssh` into the VM as `gitbot`,
  - `stop` to delete the instance,
  - `start` to create the instance with metadata-provided startup script and main Python program.
- Integration role: manual lifecycle control for the dedicated mirror bot machine.
- Study note: startup injects both `startup-script.sh` and `mirror_aosp_to_ghub_repo.py` via instance metadata.

## `sources/perfetto/infra/git_mirror_bot/mirror_aosp_to_ghub_repo.py`
Purpose: long-running bot syncing selected upstream AOSP Perfetto refs into GitHub.

- Uses a bare repo in `WORKDIR`, with remotes:
  - `upstream`: AOSP Gitiles
  - `mirror`: GitHub SSH remote
- `Setup()` initializes the bare repo, configures upstream fetch rules for heads and tags, and adds mirror remote.
- `Sync()` fetches all remotes, filters allowed refs with `FILT_REGEX` (`main`, `master`, `releases/*`, version tags), computes deleted and updated refs, applies them via `git update-ref --stdin`, and optionally force-pushes `--all --prune --follow-tags`.
- `Main()` loops forever with a 60-second polling period.
- Integration role: one-way mirror preserving branch/tag deletions and updates from upstream into GitHub.
- Risks/study notes: script is Python 2 oriented (`#!/usr/bin/env python`, `future_heads.iteritems()`); force-push is intentional; filtering means only a subset of refs is mirrored, and old CL-ref mirroring was explicitly removed.

## `sources/perfetto/infra/git_mirror_bot/startup-script.sh`
Purpose: VM bootstrap script for the git mirror bot.

- Creates tmpfs-backed `/home/gitbot`, installs `git`, `python`, `curl`, `sudo`, `supervisor`, and sets up a `gitbot` user.
- Writes a supervisord config that runs `python mirror_aosp_to_ghub_repo.py --push` as `gitbot`.
- Pulls SSH deploy key and Python script from GCE metadata, fixes ownership/permissions, seeds `github.com` host keys, and starts supervisord.
- Integration role: turns a generic VM into a self-contained mirror bot host.
- Risks/study notes: code and deploy key are injected from metadata at boot; the home directory is tmpfs-backed, so all local state is ephemeral across reboot.
