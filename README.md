# PathProbe Pro: network path testing with a local MCP server (docs and config examples)

> Command-line network test tool for Windows, Linux and Raspberry Pi, with a built-in local stdio MCP server (`pathprobe mcp`) for AI agents. Free tier that never expires, a 72-hour free Pro trial on computers with no license (no email, no card), then PathProbe Pro at $9.99 USD one-time (1 license = 1 computer, non-transferable).

**This repository has documentation and config examples only. PathProbe is commercial, closed-source software; no source code is published here.** Download PathProbe from https://getpathprobe.com/#download or the direct links below.

<p align="center"><img src="assets/pathprobe-logo-400.png" alt="PathProbe logo" width="160"></p>

- Product page, pricing and downloads: https://getpathprobe.com/
- llms.txt: https://getpathprobe.com/llms.txt
- Well-known MCP manifest: https://getpathprobe.com/.well-known/mcp.json
- Install notes for agents: [llms-install.md](llms-install.md)
- Client config examples: [examples/](examples/)
- Support: service@getpathprobe.com

## What it does

PathProbe tests what a network actually hands a device: interfaces and link state, LAN neighbors, internet reachability, the route to a target, and DHCP behavior with simulated clients. Every MCP tool returns the same `pathprobe.v1` JSON (or JSON summary) as the matching command-line command.

PathProbe is command-line only (no GUI). The MCP server is local stdio only: no hosted endpoint, no cloud relay.

### Where it fits: detect, diagnose, fix

- **Detect: PathProbe** (this repository). Test the live network path: interfaces, link, LAN scan, internet check, traceroute, and DHCP runs.
- **Diagnose: [Lossight](https://github.com/pathprobe-dev/lossight-mcp).** Explain a `.pcap` / `.pcapng` capture in plain language, with the evidence behind each finding.
- **Fix: [JackedIN](https://github.com/pathprobe-dev/jackedin-mcp).** Work on the devices themselves over SSH, Telnet and serial consoles, with human approval before config changes in MCP sessions.

## Downloads

| Platform | File |
|---|---|
| Windows 10/11 x64 (portable zip) | `PathProbe-<version>-windows-amd64.zip` |
| Linux x86_64 (portable `.tar.gz`) | `pathprobe-<version>-linux-amd64.tar.gz` |
| Linux arm64 / Raspberry Pi (portable `.tar.gz`) | `pathprobe-<version>-linux-arm64.tar.gz` |
| Ubuntu / Debian x86_64 (`.deb`) | `pathprobe_<version>_amd64.deb` |
| Linux arm64 / Raspberry Pi (`.deb`) | `pathprobe_<version>_arm64.deb` |
| Checksums | `SHA256SUMS` |

<!-- DOWNLOAD LINKS PENDING: direct release URLs are offline as of Dec 20, 2026; add verified HTTP 200 links before publishing -->

Direct download links are listed on https://getpathprobe.com/#download. Verify every download against `SHA256SUMS`.

## Quickstart

1. Install PathProbe (see [llms-install.md](llms-install.md)).
2. Make sure Pro is available: a computer with no license gets a 72-hour free Pro trial automatically. `pathprobe mcp` is a Pro feature; without Pro it exits with `pathprobe mcp is a Pro feature.`
3. Add the MCP server to your client with the **full absolute path** to the binary (ready-to-use files are in [examples/](examples/)).
4. Restart the client and call `interfaces` with `{}` to verify.

### Binary, PATH, and headless Linux

- **Full path in client configs:** MCP clients often do not inherit your shell `PATH`. In every client config (Claude Desktop, Cursor, VS Code, Cline), either put the **full absolute path** to `pathprobe` in `"command"`, or make sure the binary's directory is on the `PATH` the client sees. A bare `"command": "pathprobe"` fails when the binary is not on that `PATH`, which is normal after unpacking a portable archive. The `.deb` packages install `pathprobe` system-wide.
- **Headless Linux:** the Linux `pathprobe` binary is statically linked and needs no WebKit/GTK desktop libraries, so it runs on headless servers as-is. There is no separate CLI binary; the command is `pathprobe mcp`.
- **EULA:** PathProbe has no EULA-accept step or `eula` command, so nothing needs to be accepted before the first MCP call.
- **Permissions:** `scan`, `internet`, `traceroute` and `dhcp_run` need raw sockets. Run as root/Administrator, or install the `.deb`, which sets `cap_net_raw` and `cap_net_admin`.
- **Windows:** point `"command"` at the full path of `pathprobe.exe`.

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

## MCP tools

`pathprobe mcp` (PathProbe 1.2.4) exposes 6 tools. Each result is an MCP text content item holding JSON. If the interface is omitted and more than one non-loopback interface exists, the tool returns an error such as `multiple interfaces detected (...); choose one`, so pass `iface` on multi-NIC machines. Examples use the documentation interface name `lab0`.

### 1. `interfaces`
- **What it does:** Lists network interfaces (`pathprobe interfaces --json`).
- **When to use:** First call, to learn interface names, addresses, link state and MTU before any other tool.
- **When NOT to use:** To test connectivity; use `link`, `internet` or `traceroute`.
- **Parameters:** none.
- **Return fields:** `schema` (`pathprobe.v1`), `environment` (`virtual`, `virtualization`, `network_manager`, `netplan`, `supported`), `interfaces[]` (`name`, `index`, `mac`, `addrs[]`, `up`, `carrier`, `oper_state`, `duplex`, `speed_mbps`, `mtu`, `loopback`).
- **Example:** `{}`

### 2. `link`
- **What it does:** Reports link state for one interface (`pathprobe link --json`).
- **When to use:** Checking whether a cable/link is up, and its speed, duplex and MTU.
- **When NOT to use:** Checking internet reachability; use `internet`.
- **Parameters:** `iface` (optional).
- **Return fields:** `schema`, `name`, `carrier`, `oper_state`, `duplex`, `speed_mbps`, `mtu`.
- **Example:** `{"iface": "lab0"}`

### 3. `scan` (requires `authorized: true`)
- **What it does:** Discovers hosts on the local LAN (`pathprobe scan --json`). **Only scan networks you own or are authorized to test.**
- **When to use:** Finding which devices are present on an authorized LAN segment.
- **When NOT to use:** Never on third-party or unauthorized networks; not for checking a single known host's reachability.
- **Parameters:** `authorized` (required, boolean; must be `true`), `iface` (optional), `cidr` (optional IPv4 prefix, for example `192.0.2.0/28`; limits the scan to that IPv4 range and skips IPv6 discovery).
- **Return fields:** `hosts[]`, `notes[]`. Needs raw-socket permission.
- **Example:** `{"iface": "lab0", "cidr": "192.0.2.0/28", "authorized": true}`

### 4. `internet`
- **What it does:** Checks internet reachability from one interface (`pathprobe internet --json`).
- **When to use:** A quick up/down answer for "does this machine reach the internet?".
- **When NOT to use:** Finding where along the path traffic fails; use `traceroute`.
- **Parameters:** `iface` (optional).
- **Return fields:** `ok`, `status`, `target`, `detail`.
- **Example:** `{"iface": "lab0"}`

### 5. `traceroute`
- **What it does:** Traces the route to a target (`pathprobe traceroute --json --target HOST`).
- **When to use:** Locating the hop where latency or loss starts toward a target.
- **When NOT to use:** Simple up/down checks; use `internet`.
- **Parameters:** `target` (required), `iface` (optional).
- **Return fields:** `schema`, `target`, `hops[]` (`TTL`, `Probes[]` with `IP`, `Hostname`, `RTT`, `Timeout`, `Done`).
- **Example:** `{"target": "192.0.2.1", "iface": "lab0"}`

### 6. `dhcp_run` (requires `authorized: true` and `count`)
- **What it does:** Runs simulated DHCP clients on an interface and returns the final JSON summary (`pathprobe dhcp run --json`). It sends DHCP traffic, so **only run it on networks you own or are authorized to test.**
- **When to use:** Checking whether a DHCP server answers, hands out leases, and how many clients bind.
- **When NOT to use:** Passive observation of existing traffic, or on networks you are not authorized to test.
- **Parameters:** `authorized` (required, boolean; must be `true`), `count` (required, integer, at least 1; Free tier allows up to 5 clients, Pro up to 1000), `iface` (optional), `family` (optional: `v4`, `v6` or `both`; default `v4`), `duration` (optional, for example `5s`; default `5s`).
- **Return fields:** `schema`, `event` (`summary`), `op`, `ok`, `reason`, `bound_v4`, `bound_v6`, `elapsed_ms`, `clients[]` (`id`, `hostname`, `mac`, `v4_state`, `v6_state`, `vlan_mode`), `shortfall[]`, `stats` (`tx`, `rx`, `dhcp_packets`, `dropped`, ...). Live per-client JSON events are Pro only; the final summary is always included.
- **Example:** `{"iface": "lab0", "count": 2, "family": "v4", "duration": "20s", "authorized": true}`

If `scan` or `dhcp_run` is called without `authorized: true`, the tool returns an error: `This tool needs authorized=true, the same confirmation as --i-am-authorized.`

## Safety

- Local stdio only. PathProbe's MCP server opens no network listener.
- Only test, scan or run DHCP clients on networks you own or are authorized to test.
- Tool output can contain real interface names, MAC addresses and IP addresses. Redact them before sharing results.

## Commercial disclosure and licensing

PathProbe is **commercial, closed-source software** made by PathProbe.

- **Free tier:** $0, never expires. Core commands with a 5-client DHCP limit and a single VLAN.
- **Free Pro trial:** a computer with no license gets a 72-hour free Pro trial, no email and no card. After 72 hours the Free tier remains available.
- **PathProbe Pro:** **$9.99 USD one-time**, no subscription. 1 license = 1 computer, non-transferable. Includes the MCP server, the inline tap (Linux and Raspberry Pi), up to 1000 DHCP clients, QinQ, saved profiles and scheduled runs with alerts.
- **Lab Bundle (PathProbe Pro + JackedIN):** $24.99 one-time, two keys, one computer each.
- **Buy:** https://getpathprobe.com/#pricing (a person completes payment on Paddle; agents cannot purchase autonomously). Students, classes and CTF teams: 40% off by emailing support.
- **Activate:** `pathprobe license activate --key PP1...`
- **Refund policy:** all sales are final, no refunds except where required by law. See https://getpathprobe.com/refund.html.
- **Support:** service@getpathprobe.com
