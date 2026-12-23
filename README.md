# PathProbe Pro: network path testing with a local MCP server (docs and config examples)

> Command-line network test tool for Windows, Linux and Raspberry Pi, with a built-in local stdio MCP server (`pathprobe mcp`, 30 tools + `--read-only` mode) for AI agents. Free tier that never expires, a 72-hour free Pro trial on computers with no license (no email, no card), then standalone PathProbe Pro at $9.99 USD one-time (1 license = 1 computer, non-transferable).

**This repository has documentation and config examples only. PathProbe is commercial, closed-source software; no source code is published here.** Download PathProbe 1.5.0 from https://getpathprobe.com/#download or the direct links below.

<p align="center"><img src="assets/pathprobe-logo-400.png" alt="PathProbe logo" width="160"></p>

- Product page, pricing and downloads: https://getpathprobe.com/
- llms.txt: https://getpathprobe.com/llms.txt
- Well-known MCP manifest: https://getpathprobe.com/.well-known/mcp.json
- Install notes for agents: [llms-install.md](llms-install.md)
- Client config examples: [examples/](examples/)
- Support: service@getpathprobe.com

## What it does

PathProbe tests what a network actually hands a device: interfaces and link state, LAN neighbors, internet reachability, the route to a target, repeated per-hop latency/loss timelines, opt-in outside-in probes from public Globalping vantage points, and DHCP behavior with simulated clients. Every MCP tool returns structured `pathprobe.v1` JSON (or JSON summary) matching the command-line tool.

PathProbe is command-line only (no GUI). The MCP server is local stdio only: no hosted endpoint, no cloud relay.

### Where it fits: detect, diagnose, fix

- **Detect: PathProbe** (this repository). Test the live network path: interfaces, link, LAN scan, internet check, traceroute, hop timeline, outside-in probes, and DHCP runs.
- **Diagnose: [Lossight](https://github.com/pathprobe-dev/lossight-mcp).** Explain a `.pcap` / `.pcapng` capture in plain language, with frame-level evidence behind each finding.
- **Fix: [JackedIN](https://github.com/pathprobe-dev/jackedin-mcp).** Work on the devices themselves over SSH, Telnet and serial consoles, with human approval before config changes in MCP sessions.

## Downloads (v1.5.0)

| Platform | Direct download | SHA-256 |
|---|---|---|
| Windows 10/11 x64 (signed binary) | https://downloads.getpathprobe.com/pathprobe/v1.5.0/pathprobe-windows-amd64.exe | `e46685f91206cda1315e5e5c69d35e160ec005c4d13b4d88c09123681c8e1243` |
| Linux x86_64 · Ubuntu / Debian | https://downloads.getpathprobe.com/pathprobe/v1.5.0/pathprobe-linux-amd64 | `964b18d6cbdd7da0daf8b2b7187c3b25ffa363fd72394b6d2cd23cf0f8873933` |
| Linux arm64 · Raspberry Pi | https://downloads.getpathprobe.com/pathprobe/v1.5.0/pathprobe-linux-arm64 | `200e364bb14417a9373598be93eea2e20eee24e65b70954a945c9a169f1bb8e1` |
| Checksums (`SHA256SUMS`) | https://downloads.getpathprobe.com/pathprobe/v1.5.0/SHA256SUMS | — |
| Ed25519 Signature (`SHA256SUMS.sig`) | https://downloads.getpathprobe.com/pathprobe/v1.5.0/SHA256SUMS.sig | — |
| Verification guide (`VERIFY.md`) | https://downloads.getpathprobe.com/pathprobe/v1.5.0/VERIFY.md | — |
| Release notes (`RELEASE_NOTES.md`) | https://downloads.getpathprobe.com/pathprobe/v1.5.0/RELEASE_NOTES.md | — |

Verify every download against `SHA256SUMS`. No macOS build.

## Quickstart

1. Install PathProbe 1.5.0 (see [llms-install.md](llms-install.md)). For portable Linux archives, keep `pathprobe.integrity` in the same directory as `pathprobe`.
2. Make sure standalone **PathProbe Pro** (or the automatic 72-hour free Pro trial on a computer with no license) is active. **Free** and **Lab Bundle ($24.99)** do **not** include MCP; without Pro, `pathprobe mcp` prints `pathprobe mcp is a Pro feature` and exits.
3. Add the MCP server to your client with the **full absolute path** to the binary (ready-to-use files are in [examples/](examples/)). Optionally pass `--read-only` (or `PATHPROBE_MCP_READ_ONLY=1`) to hide active tools.
4. Restart the client and call `interfaces` with `{}` to verify.

### Binary, PATH, and headless Linux

- **Full path in client configs:** MCP clients often do not inherit your shell `PATH`. In every client config (Claude Desktop, Cursor, VS Code, Cline), either put the **full absolute path** to `pathprobe` in `"command"`, or make sure the binary's directory is on the `PATH` the client sees. A bare `"command": "pathprobe"` fails when the binary is not on that `PATH`, which is normal after unpacking a portable archive. The `.deb` packages install `pathprobe` system-wide.
- **Keep `pathprobe.integrity` beside the binary:** Release builds verify `pathprobe.integrity` in the same directory as `pathprobe`. Do not move `pathprobe` without `pathprobe.integrity`.
- **Headless Linux:** the Linux `pathprobe` binary is statically linked and needs no WebKit/GTK desktop libraries, so it runs on headless servers and Raspberry Pi as-is. There is no separate CLI binary; the command is `pathprobe mcp`.
- **EULA:** PathProbe has no EULA-accept step or `eula` command, so nothing needs to be accepted before the first MCP call.
- **Permissions:** `scan`, `internet`, `traceroute`, `hop_timeline`, and `dhcp_run` need raw sockets. Run as root/Administrator, set `cap_net_raw,cap_net_admin+ep`, or install the `.deb`, which sets those capabilities automatically.
- **Windows:** point `"command"` at the full path of `pathprobe.exe`. PowerShell pipes and leading UTF-8 BOMs are handled cleanly in 1.4.0.

### Claude Desktop (`claude_desktop_config.json`) and Cursor (`.cursor/mcp.json` / `~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "pathprobe": {
      "command": "/full/absolute/path/to/pathprobe",
      "args": ["mcp"]
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "pathprobe": {
      "type": "stdio",
      "command": "/full/absolute/path/to/pathprobe",
      "args": ["mcp"]
    }
  }
}
```

### Cline (`cline_mcp_settings.json`)

```json
{
  "mcpServers": {
    "pathprobe": {
      "command": "/full/absolute/path/to/pathprobe",
      "args": ["mcp"],
      "disabled": false
    }
  }
}
```

### Read-only mode (`--read-only`)

Every tool in PathProbe 1.5.0 is annotated as `read-only` or `active` in `tools/list`. To restrict an agent to non-active diagnostics only (hiding `scan` and `dhcp_run`), start the server with `"args": ["mcp", "--read-only"]` or set `"env": { "PATHPROBE_MCP_READ_ONLY": "1" }`.

### MCP bundles (.mcpb)

For MCP clients and registries that install MCP Bundle (`.mcpb`) packages, PathProbe 1.5.0 is also published as one bundle per platform on the [v1.5.0 release](https://github.com/pathprobe-dev/pathprobe-mcp/releases/tag/v1.5.0). Each bundle holds a `manifest.json` and the unmodified PathProbe 1.5.0 binary for that platform (same SHA-256 as the direct downloads above). No source code is included. `pathprobe mcp` still needs standalone PathProbe Pro (or the 72-hour Pro trial).

- Windows 10/11 x64: https://github.com/pathprobe-dev/pathprobe-mcp/releases/download/v1.5.0/pathprobe-mcp-1.5.0-windows-amd64.mcpb (SHA-256 `0a2fc37d0645992cfa7b584f2960f00a8b3611607044a85acbb4de145ae4ffc1`)
- Linux x86_64: https://github.com/pathprobe-dev/pathprobe-mcp/releases/download/v1.5.0/pathprobe-mcp-1.5.0-linux-amd64.mcpb (SHA-256 `da1200946aaa474d555e7117cdc912e2e81ac9c90a5b2b1115dbf1d97e2845c4`)
- Linux arm64 / Raspberry Pi OS 64-bit: https://github.com/pathprobe-dev/pathprobe-mcp/releases/download/v1.5.0/pathprobe-mcp-1.5.0-linux-arm64.mcpb (SHA-256 `bb007554c32f538a078664be3ada81d20dfa43fec9fa126cd6c74cb99c2d7d75`)

## MCP tools (PathProbe 1.5.0)

`pathprobe mcp` in PathProbe 1.5.0 exposes **30 tools**. Each result is an MCP text content item holding JSON (`pathprobe.v1`). If `iface` is omitted and more than one non-loopback interface exists, the tool returns an error such as `multiple interfaces detected (...); choose one`, so pass `iface` on multi-NIC machines. Examples use the documentation interface name `lab0` and RFC 5737 documentation IPs.

### 1. `interfaces` (read-only)
- **What it does:** Lists network interfaces (`pathprobe interfaces --json`).
- **When to use:** First call, to learn interface names, addresses, link state and MTU before any other tool.
- **When NOT to use:** To test connectivity; use `link`, `internet` or `traceroute`.
- **Parameters:** none.
- **Return fields:** `schema` (`pathprobe.v1`), `environment` (`virtual`, `virtualization`, `network_manager`, `netplan`, `supported`), `interfaces[]` (`name`, `index`, `mac`, `addrs[]`, `up`, `carrier`, `oper_state`, `duplex`, `speed_mbps`, `mtu`, `loopback`).
- **Example:** `{}`

### 2. `link` (read-only)
- **What it does:** Reports link state for one interface (`pathprobe link --json`).
- **When to use:** Checking whether a cable/link is up, and its speed, duplex and MTU.
- **When NOT to use:** Checking internet reachability; use `internet`.
- **Parameters:** `iface` (optional).
- **Return fields:** `schema`, `name`, `carrier`, `oper_state`, `duplex`, `speed_mbps`, `mtu`.
- **Example:** `{"iface": "lab0"}`

### 3. `scan` (active; requires `authorized: true`; hidden by `--read-only`)
- **What it does:** Discovers hosts on the local LAN (`pathprobe scan --json`). **Only scan networks you own or are authorized to test.**
- **When to use:** Finding which devices are present on an authorized LAN segment.
- **When NOT to use:** Never on third-party or unauthorized networks; not for checking a single known host's reachability.
- **Parameters:** `authorized` (required, boolean; must be `true`), `iface` (optional), `cidr` (optional IPv4 prefix, for example `192.0.2.0/28`; limits the scan to that IPv4 range and skips IPv6 discovery).
- **Return fields:** `hosts[]`, `notes[]`. Needs raw-socket permission.
- **Example:** `{"iface": "lab0", "cidr": "192.0.2.0/28", "authorized": true}`

### 4. `internet` (read-only)
- **What it does:** Checks internet reachability from one interface (`pathprobe internet --json`).
- **When to use:** A quick up/down answer for "does this machine reach the internet?".
- **When NOT to use:** Finding where along the path traffic fails; use `traceroute` or `hop_timeline`.
- **Parameters:** `iface` (optional).
- **Return fields:** `ok`, `status`, `target`, `detail`.
- **Example:** `{"iface": "lab0"}`

### 5. `traceroute` (read-only)
- **What it does:** Traces the route to a target (`pathprobe traceroute --json --target HOST`).
- **When to use:** Locating the hop where latency or loss starts toward a target in a single pass.
- **When NOT to use:** Simple up/down checks (use `internet`), or measuring hop loss/jitter over time (use `hop_timeline`).
- **Parameters:** `target` (required), `iface` (optional).
- **Return fields:** `schema`, `target`, `hops[]` (`TTL`, `Probes[]` with `IP`, `Hostname`, `RTT`, `Timeout`, `Done`).
- **Example:** `{"target": "192.0.2.1", "iface": "lab0"}`

### 6. `dhcp_run` (active; requires `authorized: true` and `count`; hidden by `--read-only`)
- **What it does:** Runs simulated DHCP clients on an interface and returns the final JSON summary (`pathprobe dhcp run --json`). It sends DHCP traffic, so **only run it on networks you own or are authorized to test.**
- **When to use:** Checking whether a DHCP server answers, hands out leases, and how many clients bind.
- **When NOT to use:** Passive observation of existing traffic, or on networks you are not authorized to test.
- **Parameters:** `authorized` (required, boolean; must be `true`), `count` (required, integer, at least 1; Free tier allows up to 5 clients, Pro up to 1000), `iface` (optional), `family` (optional: `v4`, `v6` or `both`; default `v4`), `duration` (optional, for example `5s`; default `5s`).
- **Return fields:** `schema`, `event` (`summary`), `op`, `ok`, `reason`, `bound_v4`, `bound_v6`, `elapsed_ms`, `clients[]` (`id`, `hostname`, `mac`, `v4_state`, `v6_state`, `vlan_mode`), `shortfall[]`, `stats` (`tx`, `rx`, `dhcp_packets`, `dropped`, ...). Live per-client JSON events are Pro only; the final summary is always included.
- **Example:** `{"iface": "lab0", "count": 2, "family": "v4", "duration": "20s", "authorized": true}`

### 7. `outside_in` (read-only; opt-in external Globalping vantage point)
- **What it does:** Asks Globalping's public network (`https://globalping.io`) to ping or traceroute a target from a public vantage point (`pathprobe outside-in --json`). PathProbe does not send those probes itself; probes run on Globalping volunteer servers.
- **When to use:** Verifying external reachability or routing toward a public target from outside your own network.
- **When NOT to use:** Testing private/RFC 1918 targets or any hostname/IP you must not send to a third-party service (Globalping receives the target).
- **Parameters:** `target` (required), plus optional vantage/measurement parameters such as location (`from`, e.g. `country:US` or `berlin`) and probe type (`ping` or `traceroute`). No API token is required; set `PATHPROBE_GLOBALPING_TOKEN` only if you have one.
- **Return fields:** Structured `pathprobe.v1` JSON with the Globalping measurement results and vantage details.
- **Example:** `{"target": "203.0.113.9", "from": "country:US", "type": "traceroute"}`

### 8. `hop_timeline` (read-only)
- **What it does:** Repeats traceroute over a duration or count and returns per-hop loss, min/avg/max latency, jitter, and the worst hop (`pathprobe timeline --json`). On the CLI, `pathprobe timeline` also writes a self-contained HTML report with IPs and hostnames masked by default.
- **When to use:** Pinpointing intermittent packet loss or jitter to a specific hop over time instead of relying on a single traceroute snapshot.
- **When NOT to use:** Quick reachability checks (use `internet`) or one-shot path lookups (use `traceroute`).
- **Parameters:** `target` (required), plus optional interface (`iface`) and sampling controls (`duration`, `interval`, `count`).
- **Return fields:** Structured `pathprobe.v1` JSON with per-hop loss, latency min/avg/max, jitter, and worst-hop summary.
- **Example:** `{"target": "203.0.113.9", "iface": "lab0", "duration": "30s", "interval": "2s"}`

If `scan` or `dhcp_run` is called without `authorized: true`, the tool returns an error: `This tool needs authorized=true, the same confirmation as --i-am-authorized.`


### 9. `throughput` (active; built-in TCP/UDP iperf client)

Runs a TCP or UDP throughput test against a PathProbe throughput server with no external `iperf3` binary. Supports `host`, `port` (default `9876`), `duration`, `parallel` (`-P`), `reverse` (`-R`), `udp` (`-u` with jitter and packet loss), `bitrate` (`-b`), and `verbose`. Returns `pathprobe.v1` JSON.

### 10. `throughput_server` (active; built-in TCP/UDP iperf server)

Starts a bounded built-in PathProbe TCP/UDP throughput server (`bind`, `port`, `timeout`, `verbose`) for cross-host testing without installing `iperf3`.

### 11. `tap_status` (read-only; Ubuntu dual-NIC & Raspberry Pi inline tap)

Returns read-only `pathprobe.v1` JSON for the Linux inline pass-through tap bridge (`br-tap`): bridge existence/up state, member wired NICs (auto-detected on Ubuntu dual-NIC hosts or Raspberry Pi `eth1`/`eth2`, skipping Wi-Fi and management/default-route interfaces), and active netem impairment. On Windows, cleanly reports that inline tap is Linux-only.

### 12–30. Capture analysis, rules, profiles & policy tools

PathProbe Pro 1.5.0 also exposes 19 additional built-in tools over `pathprobe mcp`: `capture_summary`, `capture_findings`, `capture_vantage`, `capture_udp_gaps`, `capture_jitter`, `capture_dhcp`, `capture_binding_segments`, `capture_crypto`, `capture_scans`, `capture_throughput`, `capture_compare`, `find_packets`, `capture_ntp`, `capture_interop`, `mac_vendor_lookup`, `rules_status`, `list_modules`, `run_profile`, and `check_policy`.

## Safety

- Local stdio only. PathProbe's MCP server opens no network listener.
- Use `--read-only` (or `PATHPROBE_MCP_READ_ONLY=1`) to disable active tools (`scan`, `dhcp_run`) completely.
- Only test, scan or run DHCP clients on networks you own or are authorized to test.
- `outside_in` sends the target to Globalping's public network (`https://globalping.io`); only pass public targets you are permitted to probe externally.
- Tool output can contain real interface names, MAC addresses and IP addresses. Redact them before sharing results.

## Commercial disclosure and licensing

PathProbe is **commercial, closed-source software** made by PathProbe.

- **Free tier:** $0, never expires. Core CLI commands with a 5-client DHCP limit and a single VLAN. **Does not include `pathprobe mcp`.**
- **Free Pro trial:** a computer with no license gets a 72-hour free Pro trial, no email and no card. After 72 hours the Free tier remains available.
- **Standalone PathProbe Pro:** **$9.99 USD one-time**, no subscription. 1 license = 1 computer, non-transferable. **Unlocks `pathprobe mcp`**, the inline tap (Linux and Raspberry Pi), up to 1000 DHCP clients, QinQ, saved profiles, and scheduled runs with alerts.
- **Lab Bundle ($24.99):** includes PathProbe + JackedIN for lab CLI/terminal use, but **does not include PathProbe MCP** — standalone PathProbe Pro ($9.99) is required to unlock `pathprobe mcp`.
- **Buy:** https://getpathprobe.com/#pricing (a person completes payment on Paddle; agents cannot purchase autonomously). Students, classes and CTF teams: 40% off by emailing support.
- **Activate:** `pathprobe license activate --key PP1...`
- **Refund policy:** all sales are final, no refunds except where required by law. See https://getpathprobe.com/refund.html.
- **Support:** service@getpathprobe.com
