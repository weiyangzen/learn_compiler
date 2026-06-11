# Research: sources/perfetto/infra/ci/frontend/static/index.html

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/frontend/static/index.html`
Purpose: single-page shell for the CI dashboard.

- Loads Google Material Icons, Source Sans Pro, `xterm` CSS, local stylesheet, Mithril, generated `config.js`, and `script.js`.
- Body is empty; rendering is entirely client-side.
- Integration role: static entrypoint for the Mithril app.
- Risk/study note: `xterm` CSS is referenced but no terminal-related JS is visible in the provided subset.
