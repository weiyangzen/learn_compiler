# Research: sources/systemtap/remote.cxx

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/remote.cxx`
Implements SystemTap remote execution backends: `direct`, `stapsh` variants (`direct_stapsh`, `unix_stapsh`, `libvirt_stapsh`, `ssh_remote`), and `ssh_legacy_remote`, with `uri_decoder` and the orchestration entrypoints `remote::create/run/run1/run2`. Key dependencies are `systemtap_session`, `make_run_command`, spawn/wait helpers, polling, and Unix socket/ssh/libvirt tooling; integration-wise this is the pass-5 execution bridge, including split unprivileged `prepare()` and privileged `start()` flows via temp arg files. Main risks are raw-pointer lifecycle/ownership, temp-file handoff races, shell/transport fragility in ssh fallback paths, static state in `stapsh::printout()` shared across instances, and many version-gated protocol assumptions (`stapsh` options, `-r` support, legacy single-remote tty behavior).
