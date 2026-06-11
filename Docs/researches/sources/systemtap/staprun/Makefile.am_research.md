# Research: sources/systemtap/staprun/Makefile.am

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/staprun/Makefile.am`
- Automake source for SystemTap runtime tools, distinct from the Dyninst-specific `stapdyn` build.
- Builds installed binaries `staprun`, `stap-merge`, `stapsh`, and pkglibexec helper `stapio`; also creates `libstrfloctime.a` with a per-object warning suppression.
- Common flags embed installation paths and include generated/kernel-facing headers; PIE flags are added globally, with optional `-Werror`.
- `staprun` links mixed C/C++ sources plus `../privilege.cxx` and `../staputil.cxx`, optionally adding NSS-based module verification support.
- `stapio` can optionally link monitor UI dependencies (`jsonc`, `panel`, `ncurses`).
- Integration role: this is the hand-maintained build source for runtime launcher/IO tools and the place where install-time privilege bits are set on `staprun`.
- Risks/study notes: `install-exec-hook` mutates ownership and mode to setgid/setuid-style semantics (`04110`) only when run as root and `stapusr` exists or can be created; that behavior is security-sensitive and build/install-environment dependent.
