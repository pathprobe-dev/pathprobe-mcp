# PathProbe 1.5.0: install notes for agents (llms-install.md)

PathProbe is a closed-source, command-line network test tool with a built-in stdio MCP server (`pathprobe mcp`, 30 tools + `--read-only` mode). The Free tier never expires. A computer with no license gets a 72-hour free Pro trial (no email, no card). After the trial, standalone **PathProbe Pro ($9.99 USD one-time, 1 license = 1 computer)** unlocks `pathprobe mcp` at https://getpathprobe.com/#pricing. **Free** and **Lab Bundle ($24.99)** do **not** include MCP.

## 1. Download PathProbe 1.5.0

Direct verified download links:

| Platform | Direct download | SHA-256 |
|---|---|---|
| Windows 10/11 x64 (signed binary) | https://downloads.getpathprobe.com/pathprobe/v1.5.0/pathprobe-windows-amd64.exe | `e46685f91206cda1315e5e5c69d35e160ec005c4d13b4d88c09123681c8e1243` |
| Linux x86_64 · Ubuntu / Debian | https://downloads.getpathprobe.com/pathprobe/v1.5.0/pathprobe-linux-amd64 | `964b18d6cbdd7da0daf8b2b7187c3b25ffa363fd72394b6d2cd23cf0f8873933` |
| Linux arm64 · Raspberry Pi | https://downloads.getpathprobe.com/pathprobe/v1.5.0/pathprobe-linux-arm64 | `200e364bb14417a9373598be93eea2e20eee24e65b70954a945c9a169f1bb8e1` |
| Checksums (`SHA256SUMS`) | https://downloads.getpathprobe.com/pathprobe/v1.5.0/SHA256SUMS | — |
| Ed25519 Signature (`SHA256SUMS.sig`) | https://downloads.getpathprobe.com/pathprobe/v1.5.0/SHA256SUMS.sig | — |
| Verification guide (`VERIFY.md`) | https://downloads.getpathprobe.com/pathprobe/v1.5.0/VERIFY.md | — |
| Release notes (`RELEASE_NOTES.md`) | https://downloads.getpathprobe.com/pathprobe/v1.5.0/RELEASE_NOTES.md | — |

Linux download & verify example:

```bash
curl -fLO https://downloads.getpathprobe.com/pathprobe/v1.5.0/pathprobe-1.4.0-linux-amd64.tar.gz
curl -fLO https://downloads.getpathprobe.com/pathprobe/v1.5.0/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
tar xzf pathprobe-1.4.0-linux-amd64.tar.gz
```

Portable Linux archives: **keep `pathprobe.integrity` in the same directory as `pathprobe`** (a release build refuses to run if `pathprobe.integrity` is missing or does not match). Debian packages: `sudo apt install ./pathprobe_1.4.0_amd64.deb`.

Windows PowerShell download & verify example:

```powershell
Invoke-WebRequest -Uri https://downloads.getpathprobe.com/pathprobe/v1.5.0/PathProbe-1.4.0-windows-amd64.zip -OutFile PathProbe-1.4.0-windows-amd64.zip
Invoke-WebRequest -Uri https://downloads.getpathprobe.com/pathprobe/v1.5.0/SHA256SUMS -OutFile SHA256SUMS
Get-FileHash .\PathProbe-1.4.0-windows-amd64.zip -Algorithm SHA256
```

## 2. Check the license tier

```bash
/full/absolute/path/to/pathprobe license status
```

`pathprobe mcp` requires standalone **PathProbe Pro ($9.99 one-time)** or an active 72-hour Pro trial. Free and Lab Bundle ($24.99) do not include MCP. If Pro is not available, `pathprobe mcp` prints `pathprobe mcp is a Pro feature` and exits 1. Activate a purchased key with `pathprobe license activate --key PP1...`.

PathProbe has no EULA-accept command, so there is no EULA step before MCP.

## 3. Configure your MCP client

**Use a full absolute path in `"command"`.** MCP clients often do not inherit your shell `PATH`. Either put the full absolute path to `pathprobe` in `"command"` (for example `/usr/local/bin/pathprobe` or `/opt/pathprobe/pathprobe`), or add the binary's directory to the `PATH` the client sees. A bare `"command": "pathprobe"` fails when the binary is not on that `PATH`, which is normal after unpacking a portable archive.

**Headless Linux:** the Linux binary is statically linked and needs no WebKit/GTK libraries, so it runs headless. There is no separate CLI binary.

**Read-only mode:** pass `"args": ["mcp", "--read-only"]` (or set `"env": { "PATHPROBE_MCP_READ_ONLY": "1" }`) to hide active tools (`scan` and `dhcp_run`).

**Windows:** use the full path to `pathprobe.exe`, with forward slashes or doubled backslashes in JSON.

**Permissions:** `scan`, `internet`, `traceroute`, `hop_timeline`, and `dhcp_run` need raw sockets (root/Administrator, `setcap cap_net_raw,cap_net_admin+ep`, or the `.deb`, which sets the capabilities).

### Claude Desktop (`claude_desktop_config.json`) and Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)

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

- **Cline CLI:** `~/.cline/data/settings/cline_mcp_settings.json`
- **Cline in VS Code:** Cline panel, MCP Servers icon, Configure tab, **Configure MCP Servers**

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

## 4. Verify the setup

1. Restart or start a new session in your MCP client so it loads the config.
2. Call `interfaces` with `{}`.
3. Expected result: `pathprobe.v1` JSON listing the interfaces. All 8 tools in 1.4.0 are `interfaces`, `link`, `scan`, `internet`, `traceroute`, `dhcp_run`, `outside_in`, and `hop_timeline`. If the server fails to start, check that `"command"` is the full absolute path and `pathprobe.integrity` is beside `pathprobe`. If it exits with `pathprobe mcp is a Pro feature`, check `pathprobe license status`.

## 5. Safety reminder

- `scan` and `dhcp_run` need `authorized: true`. Only test networks you own or are authorized to test.
- `outside_in` sends the target to Globalping's public network (`https://globalping.io`).
- Output can include real interface names, MAC addresses and IP addresses; redact before sharing.
- Support: service@getpathprobe.com
