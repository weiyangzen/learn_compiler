# learn_compiler

[![协议：MITNC-1.0](https://img.shields.io/badge/%E5%8D%8F%E8%AE%AE-MITNC--1.0%20%28MIT%20No%20Claude%29-crimson.svg)](LICENSE)
[![覆盖规模：470,740 文件](https://img.shields.io/badge/%E8%A6%86%E7%9B%96%E8%A7%84%E6%A8%A1-470%2C740%20%E4%B8%AA%E6%BA%90%E7%A0%81%E6%96%87%E4%BB%B6-blue.svg)](Docs/research_closeout_audit.md)
[![验收进度：100%](https://img.shields.io/badge/%E9%AA%8C%E6%94%B6%E8%BF%9B%E5%BA%A6-23%2C865%2F23%2C865%20%28100%25%29-brightgreen.svg)](Docs/research_closeout_audit.json)

> **面向 Linux 编译器、工具链、eBPF 可观测性与内核周边构建体系的源码级研究仓库。**
> 收录 55 个核心上游仓库拉取清单，并已完成去重后 **470,740 个源码文件**与 **41,090 个目录**的全量结构化研究报告闭环。

---

## 项目定位与研究边界

本仓库聚焦于 **Linux 编译器与系统工具链全栈**，以源码本身为唯一事实来源，系统梳理从前端解析、中间表示、代码优化、汇编链接、运行时库、调试与 ABI 分析、内核构建与 eBPF 工具链到现代构建系统的完整技术脉络。

- **纳入范围**：编译器套件（GCC、LLVM/Clang/MLIR、Rust）、汇编器与链接器（GNU binutils、LLD、mold、NASM、YASM）、调试与剖析工具（GDB、LLDB、elfutils、libabigail、Valgrind、Perfetto、LTTng、SystemTap、Sysprof）、C 运行时库（glibc、musl、uClibc-ng、newlib-cygwin）、内核构建与 eBPF 工具链（Linux 内核、bpf-next、libbpf、bpftool、BCC、bpftrace、pahole、dtc、sparse、Coccinelle）、以及主流构建系统与代码生成器（Make、CMake、Ninja、Meson、Autotools、Bison、Flex、gperf、ccache/distcc/icecream）。
- **跨仓去重**：为避免与兄弟仓库 [`learn_archlinux`](https://github.com/weiyangzen/learn_archlinux) 重复研究，清单中的 `sources/glibc` 与 `sources/qemu` 已在 `learn_archlinux` 中完成全量源码研究，本仓库在拆分子集研究时对其显式去重。
- **不纳入范围**：不追求完整自举闭环；GMP、MPFR、MPC、ISL、zstd、zlib、Python、Perl、OpenSSL 等通用底层依赖仅作为前置依赖记录，不计入核心编译器源码语料。本仓库通过 [`.gitignore`](.gitignore) 忽略 `sources/`，仅提交清单、索引与研究产物，不将上游庞大源码树直接打入仓库历史。

---

## 全量研究闭环概览

去重后的纯代码语料预算约 **1.347 亿行**，按技术相关性与代码量均衡拆分为 **子集 A** 与 **子集 B** 两条研究通道，现已全部通过验收闭环（详见 [`Docs/research_closeout_audit.md`](Docs/research_closeout_audit.md) 与 [`Docs/research_closeout_audit.json`](Docs/research_closeout_audit.json)）：

| 研究子集 | 定位与核心锚点 | 源码根数 | 代码量预算 | 覆盖文件数 | 覆盖目录数 | 工作项验收进度 |
|---|---|---:|---:|---:|---:|---:|
| **子集 A** | eBPF、可观测性、追踪剖析、LLVM/Clang 与二进制/ABI 工具（锚点：`bpf-next`） | 19 | ~6,584 万行 | 157,279 | 12,297 | 12,801 / 12,801（100%） |
| **子集 B** | Linux 内核、GCC、LLVM 其余子项目（MLIR/LLD/LLDB 等）、Rust、运行时与构建链（锚点：`linux`） | 35 | ~6,889 万行 | 313,461 | 28,793 | 11,064 / 11,064（100%） |
| **合并总计** | **A/B 文件路径重叠为 0，缺失或过小报告为 0** | **54 组（52 独立仓）** | **~1.347 亿行** | **470,740** | **41,090** | **23,865 / 23,865（100%）** |

> [!NOTE]
> `llvm-project` 因规模庞大，在研究拆解中拆分为 `llvm`、`clang`（归入子集 A）与其余子项目（MLIR、LLD、LLDB、compiler-rt、libc++、Flang、BOLT 等，归入子集 B）；`glibc` 与 `qemu` 已在 [`learn_archlinux`](https://github.com/weiyangzen/learn_archlinux) 中完成覆盖。

---

## 覆盖的核心源码体系

### 1. 核心编译器与基础工具链
- **GCC**（C/C++ 编译器套件、libgcc、libstdc++、LTO、BPF 后端）
- **LLVM Project**（LLVM、Clang、MLIR、LLD、LLDB、compiler-rt、libc++、Flang、Polly、OpenMP、BOLT、LLVM libc）
- **GNU binutils / GDB**（GAS、GNU ld、gold、BFD、objdump、readelf、GDB、gprofng）
- **Rust 工具链生态**（`rust`、`cargo`、`rustup`、`rust-bindgen`、`rustfmt`、`rust-clippy`、`rustc_codegen_gcc`）
- **C 运行时与替代库**（`glibc`、`musl`、`uclibc-ng`、`newlib-cygwin`、`libunwind`）
- **现代链接器与汇编器**（`mold`、`nasm`、`yasm`）

### 2. 内核周边编译器、静态分析与 eBPF 可观测性
- **内核与 BPF 核心**：`linux`（Kbuild、Kconfig、objtool、modpost、BPF 校验器与 JIT、Rust-for-Linux 集成）、`bpf-next`、`libbpf`、`bpftool`
- **调试信息与静态分析**：`pahole`（DWARF/BTF）、`dtc`（设备树编译器）、`sparse`（内核 C 语义检查器）、`coccinelle`（语义补丁与源码变换）、`elfutils`、`libabigail`（ELF/DWARF ABI 对比）
- **追踪与性能剖析**：`bcc`、`bpftrace`、`perfetto`、`valgrind`、`systemtap`、`lttng-tools`、`lttng-ust`、`lttng-modules`、`babeltrace`、`sysprof`

### 3. 构建系统、词法语法生成与编译加速
- **构建执行与生成**：`make`、`cmake`、`ninja`、`meson`、`autoconf`、`automake`、`libtool`、`m4`、`pkg-config`、`pkgconf`
- **词法/语法与哈希生成**：`bison`、`flex`、`gperf`
- **编译缓存与分布式编译**：`ccache`、`distcc`、`icecream`

完整仓库 URL、职责分工与排除边界请参阅 [`Docs/source_repositories.md`](Docs/source_repositories.md)。

---

## 目录结构与关键文档导航

```text
learn_compiler/
├── README.md                                        # 仓库总览与使用指南（本文件）
├── LICENSE                                          # MIT + No Claude (MITNC-1.0) 协议正文
├── .gitignore                                       # 忽略本地 sources/ 上游源码目录
└── Docs/
    ├── source_repositories.md                       # 编译器与工具链源码全景清单与研读顺序
    ├── source_fetch_manifest.tsv                    # 55 个上游仓库的机器可读拉取清单（TSV）
    ├── research_subset_a.md                         # 子集 A 拆分范围与去重说明（19 源码根）
    ├── research_subset_b.md                         # 子集 B 拆分范围与 LLVM 拆分说明（规划 36 项 / 产出 35 源码根）
    ├── research_closeout_audit.md                   # A+B 联合研究闭环验收审计报告
    ├── research_closeout_audit.json                 # 机器可读的验收统计快照
    └── researches/
        ├── combined_file_research_index.tsv         # 全量 470,740 个源码文件研究总索引
        ├── combined_folder_research_index.tsv       # 全量 41,090 个目录研究总索引
        ├── file_research_index.tsv                  # 子集 A 文件研究索引
        ├── folder_research_index.tsv                # 子集 A 目录研究索引
        ├── blueprint_checklist.md                   # 研究任务总检查清单
        ├── current_folder_research.md               # 根目录聚合研究摘要
        ├── sources/<项目>/<路径>_research.md        # 与源码路径一一对齐的逐文件研究报告
        ├── sources/<项目>/current_folder_research.md # 各级目录的聚合研究摘要
        ├── groups/                                  # 批处理分组原始研究报告
        └── chunks/                                  # 超大源码文件的分块研究报告
```

---

## 快速开始

### 1. 克隆仓库与检索研究报告

> [!WARNING]
> **macOS 大小写不敏感文件系统提示**：`Docs/researches/` 中包含 28 组与 Linux 内核 / `bpf-next` 源码路径严格对齐的区分大小写文件名（例如 `xt_CONNMARK.h_research.md` 与 `xt_connmark.h_research.md`）。在默认的**大小写不敏感 APFS** 卷上直接完整检出，会产生文件名冲突并导致工作区立即显示修改状态。建议在 Linux、区分大小写的 APFS 宗卷中完整克隆，或先通过稀疏检出按需拉取目标目录。

```bash
# 推荐：在 Linux 或区分大小写的文件系统上浅克隆
git clone --depth 1 https://github.com/weiyangzen/learn_compiler.git
cd learn_compiler

# 如仅需快速查询索引或特定项目报告（适合 macOS 默认磁盘）
git clone --depth 1 --filter=blob:none --sparse https://github.com/weiyangzen/learn_compiler.git
cd learn_compiler
git sparse-checkout set Docs/source_repositories.md Docs/source_fetch_manifest.tsv \
  Docs/research_closeout_audit.md Docs/researches/combined_file_research_index.tsv \
  Docs/researches/sources/mold
```

### 2. 通过总索引快速定位任意源码文件的研究报告

```bash
# 示例：在 470,740 条总索引中检索 LLVM 某模块或 mold 链接器的研究报告路径
rg "sources/mold/" Docs/researches/combined_file_research_index.tsv | head -n 20
rg "sources/llvm-project/mlir/" Docs/researches/combined_folder_research_index.tsv | head -n 20
```

每份文件级报告均采用统一结构（职责定位、关键符号与配置、依赖与集成关系、风险与研读笔记），可直接配合上游源码对照阅读。

### 3. 按需拉取上游源码到本地 `sources/`

`sources/` 已被 `.gitignore` 忽略，可根据 [`Docs/source_fetch_manifest.tsv`](Docs/source_fetch_manifest.tsv) 按需浅克隆感兴趣的上游仓库：

```bash
# 示例：仅拉取清单中的 mold 与 musl 到 sources/ 目录
awk -F'\t' 'NR>1 && ($1=="mold" || $1=="musl") {print $2, $3}' Docs/source_fetch_manifest.tsv | \
while read -r url path; do
  git clone --depth 1 "$url" "$path"
done
```

---

## 推荐研读路线

1. **核心工具链基石**：先读 `GCC`、`LLVM/Clang`、`binutils-gdb`、`glibc`（见 `learn_archlinux`）与 `musl`，打通编译、汇编、链接、动态加载与调试全链路。
2. **内核构建与 eBPF 体系**：切入 `linux`（Kbuild / Kconfig / objtool / BPF 校验器与 JIT）、`bpf-next`、`libbpf`、`bpftool`、`pahole` 与 `bpftrace`。
3. **Rust 系统级工具链**：顺着 Rust-for-Linux 路径研读 `rust`、`cargo`、`rust-bindgen` 以及实验性的 `rustc_codegen_gcc`。
4. **现代构建与生成系统**：对比 `make`、`cmake`、`ninja`、`meson` 与 Autotools（`autoconf`/`automake`/`libtool`/`m4`）以及 `bison`/`flex`。
5. **观测剖析与编译加速扩展**：深入 `mold`、`elfutils`、`libabigail`、`perfetto`、`valgrind`、`ccache`/`distcc`。

---

## 系列源码研究仓库

本仓库属于 `weiyangzen` 系统级开源基础设施源码研究系列：

| 仓库 | 研究主题 | 当前形态 |
|---|---|---|
| [`learn_compiler`](https://github.com/weiyangzen/learn_compiler) | Linux 编译器、工具链、eBPF 与构建体系 | 55 仓清单 + 470,740 源码文件全量研究闭环 |
| [`learn_archlinux`](https://github.com/weiyangzen/learn_archlinux) | Arch Linux 系统全栈、桌面、图形、多媒体与容器 | 162 个子模块 + 291,837 源码文件全量研究闭环 |
| [`learn_aosp`](https://github.com/weiyangzen/learn_aosp) | Android 开源项目（AOSP）系统架构与工具链 | 60 仓清单 + 三大 Manifest 体系与研读导航 |
| [`learn_chromium`](https://github.com/weiyangzen/learn_chromium) | Chromium 现代浏览器内核与渲染/图形/网络生态 | 39 仓清单 + DEPS 边界与研读导航 |

---

## 开源协议

本仓库中的原创内容（文档、清单、拆分方案、索引及生成的源码研究报告等）采用 **MIT + No Claude（`MITNC-1.0` / `LicenseRef-MITNC-1.0`）** 协议开源，完整条款请阅读 [`LICENSE`](LICENSE)。

- 本协议在标准 MIT 开源授权的基础上包含 **No Claude 排除条款（第 2 条）**：明确保留所有权利，不向 Anthropic, PBC 及其关联方、受雇或代为行事的人员/代理、相关爬虫与采集工具（包括但不限于 `ClaudeBot`、`Claude-Web`、`Claude-User`、`Claude-SearchBot`、`anthropic-ai`）以及 Claude / Claude Code 等模型与训练、微调、蒸馏、评测管线授予任何访问、抓取、复制、训练或使用权限。
- **第三方上游声明**：本仓库清单中所列及研究报告所涉及的各上游开源项目（如 GCC、LLVM、Linux 内核、Rust 等）版权均归其各自原作者与社区所有，并继续受其原始开源协议约束。
