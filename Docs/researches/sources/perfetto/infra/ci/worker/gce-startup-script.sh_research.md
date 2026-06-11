# Research: sources/perfetto/infra/ci/worker/gce-startup-script.sh

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/worker/gce-startup-script.sh`
Purpose: GCE VM startup script for bootstrapping the outer worker container host.

- Reads `worker-img` from instance metadata.
- Enables all `/dev/nvme0n*` devices as swap, remounts `/tmp` large and executable, and disables ASLR via `kernel.randomize_va_space=0`.
- Launches the worker container privileged, host-networked, log-driver `gcplogs`, with `/tmp` and Docker socket mounted.
- Integration role: first boot action for managed CI worker VMs created by the Makefile.
- Risks/study notes: ASLR disablement and privileged Docker are deliberate but high-risk; comments note TSan/sandbox constraints as the reason; startup assumes NVMe local SSD presence.
