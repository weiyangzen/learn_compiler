# Research: sources/systemtap/rpm_finder.cxx

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/rpm_finder.cxx`
Provides RPM database lookup for missing `-debuginfo` and `-devel` packages when `HAVE_LIBRPM` is enabled, centered on `missing_rpm_enlist`, `find_debug_rpms`, `find_devel_rpms`, and `missing_rpm_list_print`. It integrates with `systemtap_session` sets like `rpms_checked` and `rpms_to_install`, depends on librpm/NSS and executable discovery, and is used for user guidance rather than build/runtime execution. Risks are brittle RPM name rewriting based on `sourcerpm` string layout, non-thread-safe static init flags, and distro/package-manager assumptions (`dnf`/`yum`, debuginfo naming).
