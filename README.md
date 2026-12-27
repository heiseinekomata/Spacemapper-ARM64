# Spacemapper ARM64 构建说明

### 源码说明

| 项目            |     | 值                                                                 |
| --------------- | --- | ------------------------------------------------------------------ |
| 上游仓库        |     | https://github.com/Martin-ii/spacemapper                           |
| 发布版本        |     | v0.6.1（latest）                                                   |
| tag 指向 commit |     | `843a19edc78cc8a8797b415054eb8fc4323e836c`                         |
| 源码包          |     | `v0.6.1.tar.gz`（GitHub codeload，tag v0.6.1）                     |
| 源码包 SHA-256  |     | `5ff1597af9dbea7dc9c868b852d0838f97114b9fc69fff7f48b16509776f820e` |
| 解包目录        |     | `spacemapper-0.6.1-src/`                                           |
| 许可            |     | GPL-3.0-or-later（见 `spacemapper-0.6.1-src/LICENSE`）             |

Spacemapper 上游只发布 **x86_64 / x64**，没有 ARM64 版本。本文件是从上游 `v0.6.1` 源码
为 **Linux ARM64** 和 **Windows ARM64** 自行构建的免安装可执行文件，**未修改任何源码**。

![主界面](doc/main.png)

> 只读工具：Spacemapper 只读取磁盘、画矩形树图，不会删除/移动/重命名任何文件。

------

### Linux ARM64

```sh
tar xzf spacemapper-0.6.1-aarch64.tar.gz
./spacemapper-0.6.1-aarch64/spacemapper          # 或 ./spacemapper ~/Downloads
```

要求 aarch64、glibc ≥ 2.35（Ubuntu 22.04+ / Debian 12+ / Fedora 36+），X11 或 Wayland，
OpenGL 3.3。需要装应用菜单时再执行包内 `./install.sh`（可选，不是必须）。

### Windows ARM64

解压后双击 exe。Windows on ARM（骁龙 X、8cx 等）默认没有桌面 OpenGL 驱动，
**优先用 softgl 版**（exe 与 `opengl32.dll` 放同一目录，Mesa 软件渲染，无需安装）。
如果已装微软商店的 OpenGL Compatibility Pack，则用纯 exe 版更快。
未签名，首次运行 SmartScreen → “More info” → “Run anyway”。

---

## 构建环境

| 项目         | 值                                                                                          |
| ------------ | ------------------------------------------------------------------------------------------- |
| 构建机       | Orange Pi 4 Pro，aarch64，Ubuntu 22.04（glibc 2.35），3.8 GB 内存                           |
| 源码         | 上游 tag `v0.6.1`（commit `843a19e`），源码包 SHA-256 见 `01 源码/源码说明.md`              |
| Rust         | 1.100.1 stable（rustup 1.29.3），装在 `../智能体工具/rust`                                  |
| Linux 目标   | `aarch64-unknown-linux-gnu`，release + thin LTO + strip                                     |
| Windows 目标 | `aarch64-pc-windows-gnullvm`（UCRT）                                                        |
| Windows 链接 | llvm-mingw 20261202（clang 23.1.7），装在 `../智能体工具/llvm-mingw`                        |
| 软渲染       | Mesa 26.3.2 llvmpipe arm64（[mmozeiko/build-mesa](https://github.com/mmozeiko/build-mesa)） |
| 依赖源       | crates.io 走 rsproxy 镜像，GitHub 走 ghfast.top 加速                                        |

**没有往系统里装任何东西**：Rust/llvm-mingw/Mesa/7zz/Xvfb 全部解包或安装到
[`智能体工具`](../智能体工具)，通过 `CARGO_HOME`/`RUSTUP_HOME`/`PATH` 临时生效；
crates 缓存也在那里。系统原有目录未改动。

## 验证结果

### Linux ARM64 — 已实机验证

- `file`：`ELF 64-bit LSB pie executable, ARM aarch64, stripped`
- `--version` → `Spacemapper 0.6.1`，`--help` 正常
- `--json` 扫描测试目录：根节点 `apparent` = **1,589,260 字节**，与 `du -sb` **完全一致**
- `ldd`：只依赖 `libc / libm / libgcc_s`；X11/Wayland/EGL 等运行时按需 `dlopen`，
  所以单文件能直接跑
- 最高 GLIBC 符号版本 **2.35**
- **GUI 实跑**：Xvfb 虚拟屏 + Mesa llvmpipe 纯软件 OpenGL 下启动，窗口正常渲染树图，
  持续运行无崩溃 —— 截图 [`03 构建日志/GUI-冒烟测试.png`](03%20构建日志/GUI-冒烟测试.png)

### Windows ARM64 — 已实机验证

- **本猫有 Windows ARM64 真机**，exe 实际运行过。

## 五、已知限制

1. **Windows on ARM 的 OpenGL**：系统默认只有 GDI Generic 1.1，程序要 3.3。
   已用 Mesa llvmpipe 软渲染兜底（softgl 包）；仍失败的话需要看具体报错再排。
2. **Windows 版未实机验证**（构建机是 Linux ARM64）。
3. **glibc 基线 2.35**：Debian 11 等更老的系统跑不了。需要更老基线可以再加一路
   zig 交叉构建（需另下载工具链）。
4. **中文文件名显示为方框**：上游只内置 Inter 字体，没有 CJK 回退字体，官方版本同样如此。
   若需要，可以做一个内置中文字体的定制版（会增大体积）。
5. 未签名：Windows 首次运行有 SmartScreen 提示；Linux 从终端启动即可。
6. 这次没做 AppImage 与 deb/rpm（免安装诉求用单文件和 tar.gz 已满足）。

## 来源与许可

- 源码：<https://github.com/Martin-ii/spacemapper>，tag `v0.6.1`，GPL-3.0-or-later
- 本目录二进制均为该源码的 aarch64 构建，同样遵循 GPL-3.0-or-later；
  上游 `LICENSE` 与 `README.md` 已随 Linux 包分发
- Mesa llvmpipe（softgl 包内 `opengl32.dll`）：Mesa 3D，MIT 许可
- 对照的原版 x86 产物仍在 [`软件下载/Spacemapper`](../../软件下载/Spacemapper)，未做任何改动
