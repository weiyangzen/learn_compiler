# Research: sources/perfetto/infra/git_mirror_bot/startup-script.sh

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/git_mirror_bot/startup-script.sh`
Purpose: VM bootstrap script for the git mirror bot.

- Creates tmpfs-backed `/home/gitbot`, installs `git`, `python`, `curl`, `sudo`, `supervisor`, and sets up a `gitbot` user.
- Writes a supervisord config that runs `python mirror_aosp_to_ghub_repo.py --push` as `gitbot`.
- Pulls SSH deploy key and Python script from GCE metadata, fixes ownership/permissions, seeds `github.com` host keys, and starts supervisord.
- Integration role: turns a generic VM into a self-contained mirror bot host.
- Risks/study notes: code and deploy key are injected from metadata at boot; the home directory is tmpfs-backed, so all local state is ephemeral across reboot.
