# PathProbe MCP client config examples

JSON files cannot hold comments, so read this first.

## Before the first MCP tool call

1. `pathprobe mcp` is a **Pro** feature. A computer with no license gets a 72-hour free Pro trial (no email, no card). After that, activate Pro with `pathprobe license activate --key PP1...`.
2. PathProbe has **no EULA-accept command** (checked on the 1.2.4 binary: `pathprobe eula` answers `unknown command "eula"`), so there is no EULA step before MCP.
3. `scan`, `internet`, `traceroute` and `dhcp_run` send packets and need raw-socket permission: run as root/Administrator, or install the `.deb`, which sets `cap_net_raw` and `cap_net_admin`.

## Choosing `"command"`

- MCP clients often do not inherit your shell `PATH`. Either set `"command"` to the **full absolute path** of the `pathprobe` binary, or add the binary's directory to the `PATH` the client sees. A bare `"pathprobe"` fails after unpacking a portable archive.
- **Headless Linux is fine.** The Linux `pathprobe` binary is statically linked and has no desktop (WebKit/GTK) dependency, and there is no separate CLI binary. Use the same `pathprobe` everywhere.
- **Windows:** use the full path to `pathprobe.exe`, for example `"C:/PathProbe/pathprobe.exe"`. In JSON, use forward slashes or doubled backslashes.
- **Linux portable archives (`.tar.gz`):** the extracted `pathprobe` is not on `PATH`, so use its full absolute path. Keep `pathprobe.integrity` beside it.

The JSON files below use `/full/absolute/path/to/pathprobe` as a placeholder. Replace it with the full absolute path on your system.

| File | Client |
|---|---|
| `cline_mcp_settings.json` | Cline (CLI: `~/.cline/data/settings/cline_mcp_settings.json`) |
| `claude_desktop_config.json` | Claude Desktop |
| `cursor-mcp.json` | Cursor |
| `vscode-mcp.json` | VS Code |
