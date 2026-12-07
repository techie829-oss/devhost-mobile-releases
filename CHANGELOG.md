# Changelog

## v2.2.1
- Fixed **ngrok** on Android (`crl_url` local relay + `crl_noverify` + dynamic ISP/Wi-Fi DNS servers from `ConnectivityManager`)
- Fixed **Web cPanel login** over HTTPS tunnels (`Origin` same-host check in `ControlServer`)
- Added **MCP Streamable HTTP** compatibility (`GET /mcp` 405 SSE spec, JSON-RPC batch, `edit_file` & `search_code`, compressed 32-tool schemas, `?compact=1` Edge mode)
- Synced **Settings → AI & MCP Server** & **Docs (`?`)** with complete tokenized URLs + updated ngrok setup steps
- UI Polish: 1-tap cPanel password copy icon, `SET /` single-line layout, scrollable app terminal chips, single-line VPS host subtitle

## v2.2.0
- Added **ngrok Permanent Free Tunnel** (`libngrok.so` ARM64)
- Added **Laravel One-Click Installer** with DB selection & 1-tap Artisan migrations/seeding
- Added **AI Edge Gallery (Gemma 4) MCP Server** (`/mcp`, Local Root shell/files & ZIP Backups)
- Added **Full-Screen IDE Code Editor**, **Local Phone (DevHost Root) Terminal & File Manager**, **Edit VPS Host**, and **Built-in Docs & Guides (`?`)**
