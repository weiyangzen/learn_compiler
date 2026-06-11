# Research: sources/perfetto/.github/workflows/ccache_env.sh

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/ccache_env.sh`
- Purpose: emits ccache environment configuration derived from the repo and dependency installer state.
- Key symbols/deps: requires `PERFETTO_CACHE_DIR`; computes `DEPS_SHA` from `tools/install-build-deps`; sets `CCACHE_BASEDIR`, `CCACHE_DIR`, `CCACHE_MAXSIZE`, sloppiness, compression, compiler check, umask, and dependency mode.
- Integration/risk/study: ties cache invalidation to installer-script content rather than compiler binary mtimes, which is a deliberate reproducibility/perf tradeoff.
