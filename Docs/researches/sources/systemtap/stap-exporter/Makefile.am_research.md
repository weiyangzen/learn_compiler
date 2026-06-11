# Research: sources/systemtap/stap-exporter/Makefile.am

Source group: `group-007661-99c1a5e87bd4`
Grouped report: `Docs/researches/groups/group-007661-99c1a5e87bd4_research.md`

## `sources/systemtap/stap-exporter/Makefile.am`
- Purpose: Automake source for packaging the `stap-exporter` Python service, its man page, default config tree, systemd unit, and sysconfig file.
- Important symbols/config: gated entirely by `HAVE_PYTHON3_PROBES`; `sbin_SCRIPTS = stap-exporter`; target `stap-exporter` is generated from `stap-exporter.in` by substituting `%sysconfdir%`; `install-data-local` copies default assets into `/etc/stap-exporter` and installs service/options files.
- Dependencies: automake install variables, `cpio`, `sed`, systemd-style target paths, Python 3 probe feature configure result.
- Integration role: build/install definition for the Prometheus exporter add-on.
- Risks/study notes: install paths are hardcoded to `$(prefix)/lib/systemd/system` and `$(sysconfdir)/sysconfig`; use of `cpio` means packaging depends on that tool at install time.
