# Research: sources/sysprof/src/sysprofd/org.gnome.sysprof3.policy.in

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/org.gnome.sysprof3.policy.in`
- Purpose: Polkit policy template for privileged profiling operations.
- Important symbols/configuration: action `org.gnome.sysprof3.profile`, generic description/message, and default `auth_admin_keep` for all contexts.
- Dependencies/integration: referenced by all D-Bus `g_authorize_method` checks in the daemon.
- Risks/study notes: broad `auth_admin_keep` defaults mean authorization can be cached, reducing repeated prompts for subsequent profiling actions.
