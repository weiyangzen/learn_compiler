# Research: sources/llvm-project/llvm/utils/TableGen/jupyter/tablegen_kernel/install.py

Source group: `group-007285-6bc757bb6d76`
Grouped report: `Docs/researches/groups/group-007285-6bc757bb6d76_research.md`

## `sources/llvm-project/llvm/utils/TableGen/jupyter/tablegen_kernel/install.py`
Installs a Jupyter kernelspec named `tablegen` by writing a temporary `kernel.json` and passing it to `KernelSpecManager.install_kernel_spec()`. The spec runs `sys.executable -m tablegen_kernel -f {connection_file}` and advertises TableGen-specific language metadata.

`main()` exposes `--user` and `--prefix`, defaulting to user install unless `_is_root()` succeeds. Risks are mostly operational: no recovery around file/install failures, Unix-centric root detection, and the JSON schema being hardcoded here rather than shared.
