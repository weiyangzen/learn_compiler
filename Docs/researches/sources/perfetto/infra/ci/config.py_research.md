# Research: sources/perfetto/infra/ci/config.py

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/config.py`
Purpose: single-source configuration module for CI infra, reusable from Python and Makefiles.

- Defines GitHub app IDs, project/resource names, image names, timeout values, trust regex, GCE autoscaling/template parameters, OAuth scopes, and sandbox service account.
- CLI modes:
  - `makefile`: writes `.deps/config.mk` containing `override KEY=value` lines for uppercase config entries.
  - `js`: emits JS source embedding the config as JSON.
- Integration role: shared config input for Makefiles, backend/frontend Python, and generated browser config.
- Risks/study notes: `makefile` generation carries Python 2 compatibility shims (`long`, `basestring`); config includes production identifiers directly, so consumers are tightly coupled to this file’s naming.
