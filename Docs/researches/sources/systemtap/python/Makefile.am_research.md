# Research: sources/systemtap/python/Makefile.am

Source group: `group-007654-c3f243f87417`
Grouped report: `Docs/researches/groups/group-007654-c3f243f87417_research.md`

## `sources/systemtap/python/Makefile.am`
- Purpose: Automake source for building/installing Python probe support.
- Important configuration: `AUTOMAKE_OPTIONS = subdir-objects`, absolute `AM_CPPFLAGS` into `../includes` and generated syscall headers, conditional blocks on `HAVE_PYTHON_PROBES`, `HAVE_PYTHON2_PROBES`, `HAVE_PYTHON3_PROBES`.
- Dependencies: invokes `setup.py build/install` from `$(srcdir)` and uses separate `py2build`/`py3build` directories via `readlink -f $(builddir)`.
- Integration role: plugs Python helper packaging into the autotools build, while also installing `stap-resolve-module-function.py` as data under `$(pkglibexecdir)/python`.
- Risks: rebuilds during install rather than reusing prior artifacts; depends on `readlink -f`, setuptools command-line behavior, and mixed Python 2/3 environments.
- Study notes: comments explain why the resolver script is installed as data rather than byte-compiled Python module.
