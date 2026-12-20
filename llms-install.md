# PathProbe: install notes for agents (llms-install.md)

PathProbe is a closed-source, command-line network test tool with a built-in stdio MCP server (`pathprobe mcp`, a Pro feature). The Free tier never expires. A computer with no license gets a 72-hour free Pro trial (no email, no card). After the trial, a person can buy PathProbe Pro for $9.99 USD one-time (1 license = 1 computer) at https://getpathprobe.com/#pricing.

## 1. Download PathProbe

Get the package for your platform from https://getpathprobe.com/#download:

| Platform | File |
|---|---|
| Windows 10/11 x64 (portable zip) | `PathProbe-<version>-windows-amd64.zip` |
| Linux x86_64 (portable `.tar.gz`) | `pathprobe-<version>-linux-amd64.tar.gz` |
| Linux arm64 / Raspberry Pi (portable `.tar.gz`) | `pathprobe-<version>-linux-arm64.tar.gz` |
| Ubuntu / Debian x86_64 (`.deb`) | `pathprobe_<version>_amd64.deb` |
| Linux arm64 / Raspberry Pi (`.deb`) | `pathprobe_<version>_arm64.deb` |
| Checksums | `SHA256SUMS` |

<!-- DOWNLOAD LINKS PENDING: direct release URLs are offline as of Dec 20, 2026; add verified HTTP 200 links before publishing -->

Verify the download:

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

Portable Linux archives: extract, and keep `pathprobe.integrity` in the same directory as `pathprobe`. Debian packages: `sudo apt install ./pathprobe_<version>_amd64.deb`.

## 2. Check the license tier

```bash
/full/absolute/path/to/pathprobe license status
```

`pathprobe mcp` needs Pro or an active 72-hour Pro trial. If Pro is not available it prints `pathprobe mcp is a Pro feature.` Activate a purchased key with `pathprobe license activate --key PP1...`.

PathProbe has no EULA-accept command, so there is no EULA step before MCP.

## 3. Configure your MCP client

**Use a full absolute path in `"command"`.** MCP clients often do not inherit your shell `PATH`. Either put the full absolute path to `pathprobe` in `"command"` (for example `/opt/pathprobe/pathprobe`), or add the binary's directory to the `PATH` the client sees. A bare `"command": "pathprobe"` fails when the binary is not on that `PATH`, which is normal after unpacking a portable archive.

**Headless Linux:** the Linux binary is statically linked and needs no WebKit/GTK libraries, so it runs headless. There is no separate CLI binary.

**Windows:** use the full path to `pathprobe.exe`, with forward slashes or doubled backslashes in JSON.

**Permissions:** `scan`, `internet`, `traceroute` and `dhcp_run` need raw sockets (root/Administrator, or the `.deb`, which sets the capabilities).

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
3. Expected result: `pathprobe.v1` JSON listing the interfaces. If the server fails to start, check that `"command"` is the full absolute path. If it exits with `pathprobe mcp is a Pro feature.`, check `pathprobe license status`.

## 5. Safety reminder

- `scan` and `dhcp_run` need `authorized: true`. Only test networks you own or are authorized to test.
- Output can include real interface names, MAC addresses and IP addresses; redact before sharing.
- Support: service@getpathprobe.com
