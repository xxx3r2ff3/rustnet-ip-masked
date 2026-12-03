<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/rustnet-heading-dark.svg">
    <img src="./assets/rustnet-heading.svg" alt="RustNet" width="192" height="48">
  </picture>
</h1>

<p align="center">
  <a href="https://ratatui.rs/"><img src="https://ratatui.rs/built-with-ratatui/badge.svg" alt="Built with Ratatui"></a>
  <a href="https://github.com/domcyrus/rustnet/actions"><img src="https://github.com/domcyrus/rustnet/workflows/Rust/badge.svg" alt="Build status"></a>
  <a href="https://crates.io/crates/rustnet-monitor"><img src="https://img.shields.io/crates/v/rustnet-monitor.svg" alt="Crates.io version"></a>
  <a href="https://github.com/domcyrus/rustnet/releases"><img src="https://img.shields.io/github/v/release/domcyrus/rustnet.svg" alt="Latest release"></a>
  <a href="https://repology.org/project/rustnet/versions"><img src="https://repology.org/badge/tiny-repos/rustnet.svg" alt="Packaging status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue.svg" alt="Apache 2.0 license"></a>
</p>

<p align="center"><strong>English</strong> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.ja.md">日本語</a></p>

RustNet is a terminal network monitor that shows live TCP, UDP, and QUIC connections with process attribution when available. It runs on Linux, macOS, Windows, and FreeBSD.

---

## 本分支修改说明（`rustnet-ip-masked`）

基于上游 [domcyrus/rustnet](https://github.com/domcyrus/rustnet)（v1.8.0 基线）定制，默认对所有界面的**本机 IP 后半段打码**，方便随时截图分享而不泄露主机地址。

### 1. 本机 IP 打码规则与快捷键

- **默认行为**：启动即开启本机 IP 打码（配置项 `[view] mask_local_ip = true`）：
  - **IPv4**：保留前两段，后两段替换为 `*.*`，例如 `192.168.1.10:51234` → `192.168.*.*:51234`
  - **IPv6**：保留前两段，后半段替换为 `*:*`，例如 `[fe80:0:*:*]:5353`
  - **回环与未指定地址**：`127.0.0.1`、`0.0.0.0`、`::1`、`::` 保持原样不打码
  - **精准识别本机 IP**：仅对本机网卡实际拥有的 IP（通过 `collect_local_ips` 获取）进行打码；同机房邻居飘过来的非本机网段广播地址（如邻居子网 `.255` 广播）与远端地址（Remote）保持完整显示，方便排查同二层网络邻居流量。
- **实时切换快捷键**：在任意 Tab 下按 **`M`**（`Shift+M`，帮助菜单 `h` -> `Global` 中可见）即可随时切换「打码 / 显示完整 IP」（过滤输入模式下输入 `M` 仍正常作为筛选字符）。
- **配置文件开关**：可在 `~/.config/rustnet/config.toml` 中关闭默认打码：
  ```toml
  [view]
  mask_local_ip = false
  ```
- **覆盖界面与源码位置**：
  - `crates/rustnet-core/src/network/local_addresses.rs`、`src/network/mod.rs`：导出 `collect_local_ips` 获取本机网卡 IP 集合
  - `src/ui/format.rs`：`format_local_socket_addr` 统一精准打码逻辑（附带 `masks_only_configured_host_ips` 单测）
  - `src/config.rs`、`src/ui/state.rs`：`UserConfig` / `UiState` 默认开启、`host_ips` 缓存与 `r` 键重置视图状态
  - `src/tui.rs`、`src/ui/tabs/overview.rs`、`src/ui/tabs/help.rs`：全局 `M` 键切换（开启时同步刷新本机 IP）与帮助说明
  - `src/ui/connection_table.rs`：Overview 主连接表与 Details 顶部缩略条 `Local` 列
  - `src/ui/tabs/details.rs`：Details 详情页 `Local Address`
  - `src/ui/tabs/host.rs`：Health & Host -> Sockets 监听端点
  - `src/ui/tabs/health.rs`：Health & Host -> Findings 中 TCP 异常连接本机地址

### 2. 新机器一键安装 / 覆盖原版 `.deb`（Debian / Ubuntu amd64）

Release 已构建并实测验证标准 `Rustnet_LinuxDEB_amd64.deb`（满足 `GLIBC <= 2.35` 基线，兼容 Debian 12+ / Ubuntu 22.04+，已通过卸载重装及真实终端 TUI 验收）。

- **全新安装**：
  ```bash
  curl -fsSL -o /tmp/rustnet.deb "https://github.com/xxx3r2ff3/rustnet-ip-masked/releases/latest/download/Rustnet_LinuxDEB_amd64.deb" && apt-get update && apt-get install -y /tmp/rustnet.deb && rm -f /tmp/rustnet.deb
  ```

- **已装过原版 RustNet（先清干净旧版再安装）**：
  > 注意：不要把 `rustnet-monitor` 和不存在的 `rustnet` 写在同一条 `apt-get remove` 里（`apt-get` 遇到其中任一包找不到会直接中止而不卸载前者），请用 `dpkg -P` 清理后再删残留二进制与 bash 路径缓存：
  ```bash
  dpkg -P rustnet-monitor rustnet 2>/dev/null || true; rm -f /usr/bin/rustnet /usr/local/bin/rustnet ~/.cargo/bin/rustnet && curl -fsSL -o /tmp/rustnet.deb "https://github.com/xxx3r2ff3/rustnet-ip-masked/releases/latest/download/Rustnet_LinuxDEB_amd64.deb" && apt-get update && apt-get install -y /tmp/rustnet.deb && rm -f /tmp/rustnet.deb && hash -r
  ```

- 若退出 TUI 后终端残留鼠标追踪字符（如 `35;255;64M...`），执行 `reset` 即可恢复。

### 3. 本机源码编译与打包 `.deb`（Debian 12+）

1. **安装系统编译依赖与 Rust 工具链**（项目使用 Rust 2024 edition，需 `rustc >= 1.88.0`，请用 `rustup` 而非旧版 `apt` 源）：
   ```bash
   apt-get update && apt-get install -y build-essential pkg-config libpcap-dev libelf-dev zlib1g-dev clang llvm
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
   source "$HOME/.cargo/env"
   ```
2. **编译并本地打包 `.deb`**（比等待完整多平台 CI 更快）：
   ```bash
   cd /root/rustnet
   cargo build --release
   cargo install cargo-deb --locked
   python3 scripts/verify-linux-abi.py target/release/rustnet x86_64-unknown-linux-gnu
   cargo deb --no-build --output /root/Rustnet_LinuxDEB_amd64.deb
   ```
3. **测试提示**：
   ```bash
   cargo fmt --check
   cargo test --locked --workspace --all-features --no-fail-fast
   ```
   > 注：以 `root` 身份运行时，`rustnet-host` 中两条校验 `/proc/<pid>/fd` 权限隔离的测试会因 `root` 拥有特权而失败，在普通用户下可通过。
4. **物理机 `scp` 拉取本地打好的包**：
   ```bash
   scp -C <ssh主机别名>:/root/Rustnet_LinuxDEB_amd64.deb .
   ```

---

## Install

On macOS or Linux with Homebrew:

```bash
brew install rustnet
```

Packet capture needs platform-specific permissions. See the [installation guide](INSTALL.md) for Linux capabilities, macOS PKTAP and BPF access, other package managers, and troubleshooting.

> **Release status:** The highlights, GIF, and screenshots show v1.8.0. The recordings use generated traffic in an isolated Linux environment with eBPF fentry/fexit process attribution. The guides linked from `main` may also describe [unreleased changes](CHANGELOG.md#unreleased). For the installed release, use the [v1.8.0 documentation](https://github.com/domcyrus/rustnet/blob/v1.8.0/README.md) and check `rustnet --version` and `rustnet --help`.

## Demo

<p align="center">
  <img src="./assets/rustnet.gif" alt="RustNet demo" width="800">
</p>

## Highlights

- Shows connection state, traffic, application protocol, and available process information in a terminal UI that works over SSH.
- Identifies protocols such as HTTP, TLS/SNI, DNS, SSH, and QUIC through packet inspection.
- Filters connections by process, address, port, protocol, and more.
- Streams versioned JSON snapshots (including incremental deltas and passive findings) in headless mode for scripts and monitoring.
- Shows host sockets, passive DNS analytics, TCP handshake health, and diagnostic findings.
- Exports captures as PCAP or PCAPNG with best-effort annotations for analysis in Wireshark.
- Reduces privileges after startup and uses platform sandboxing where supported.

See the [usage guide](USAGE.md), [architecture guide](ARCHITECTURE.md), and [security guide](SECURITY.md) for feature details.

Since v1.7.0, RustNet requires trusted directories for Unix output files and creates diagnostic logs exclusively.

v1.7.0 fixes ARM DEB compatibility with older glibc and Debian 13's time64 libraries. See the [installation guide](INSTALL.md#debianubuntu-deb-packages) for supported distributions; v1.6.0 assets do not include these fixes.

## Screenshots

<table>
  <tr>
    <td colspan="2" align="center"><strong>Health &amp; Host</strong><br>An expanded finding shows which destination refused a TCP connection<br><img src="./assets/screenshots/health-host.png" width="800" alt="RustNet Health &amp; Host with TCP handshake evidence"></td>
  </tr>
  <tr>
    <td align="center"><strong>Overview</strong><br>Live connections and traffic<br><img src="./assets/screenshots/overview.png" width="400" alt="RustNet Overview"></td>
    <td align="center"><strong>Details</strong><br>Process, protocol, and peer information<br><img src="./assets/screenshots/details.png" width="400" alt="RustNet Details"></td>
  </tr>
  <tr>
    <td align="center"><strong>Graph</strong><br>Traffic and application charts<br><img src="./assets/screenshots/graph.png" width="400" alt="RustNet Graph"></td>
    <td align="center"><strong>Activity</strong><br>Traffic by process<br><img src="./assets/screenshots/activity.png" width="400" alt="RustNet Activity"></td>
  </tr>
  <tr>
    <td align="center"><strong>Host sockets</strong><br>Listening and bound endpoints<br><img src="./assets/screenshots/host.png" width="400" alt="RustNet Host sockets"></td>
    <td align="center"><strong>DNS</strong><br>Passive DNS queries and responses<br><img src="./assets/screenshots/dns.png" width="400" alt="RustNet DNS"></td>
  </tr>
</table>

## Other installation methods

| Platform | Command |
| --- | --- |
| Ubuntu 22.04+ / Linux Mint 21+ | `sudo add-apt-repository ppa:domcyrus/rustnet`<br>`sudo apt update && sudo apt install rustnet` |
| Fedora 43+ | `sudo dnf copr enable domcyrus/rustnet`<br>`sudo dnf install rustnet` |
| Arch Linux | `sudo pacman -S rustnet` |
| Alpine Linux (edge/community) | `apk add rustnet` |
| Windows (WinGet) | `winget install --id domcyrus.RustNet --exact --source winget` |
| Windows (Chocolatey / Scoop) | `choco install rustnet` or `scoop install rustnet` |
| Cargo | [Prebuilt binary or source install](INSTALL.md#install-via-cargo) |
| Nix / NixOS | `nix-shell -p rustnet` |

Windows also requires [Npcap](https://npcap.com). Default settings are supported since v1.7.0; v1.6.0 requires "WinPcap API compatible mode". For openSUSE, Pop!_OS, FreeBSD, Docker, and source builds, see the [installation guide](INSTALL.md).

## Run

On Linux, after configuring capabilities:

```bash
rustnet
```

On macOS, PKTAP requires `sudo`. With BPF access configured, RustNet can run without it but uses `lsof` for process detection.

Press `/` to filter connections, `Enter` to inspect one, and `q` to quit. See the [usage guide](USAGE.md) for interface selection, options, controls, filters, and exports.

## Documentation

- [QUIC inspection](QUIC.md): handshake storage and library compatibility (available since v1.7.0).
- [Installation](INSTALL.md): platforms, permissions, and troubleshooting
- [Usage](USAGE.md): controls, filtering, automation, and capture exports
- [Security](SECURITY.md): sandboxing and privilege management
- [Architecture](ARCHITECTURE.md): platform backends and performance
- [Kubernetes and containers](KUBERNETES.md): attribution and capture exports
- [Changelog](CHANGELOG.md): releases and upcoming changes
- [Contributing](CONTRIBUTING.md): how to contribute

The `rustnet` binary is the supported product. Workspace crate APIs are internal and may change without compatibility shims.

RustNet uses [ratatui](https://github.com/ratatui-org/ratatui) for its terminal UI and [libpcap](https://www.tcpdump.org/)/[Npcap](https://npcap.com/) for packet capture. See [CONTRIBUTORS.md](CONTRIBUTORS.md) for project contributors.

Licensed under [Apache License 2.0](LICENSE).
