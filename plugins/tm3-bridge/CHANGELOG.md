# Changelog: tm3-bridge plugin

## 0.3.0 (2026-12-03)

- Client 0.4.0 (release `bridge-v0.4.0`): log in with your e-mail and a 6-digit code (`bridge_login`); invite links start the same login (`bridge_join`); `bridge_join_wait` is gone. The device stays logged in on its computer; a revoke or a copied `~/.bridge` folder answers "Log in again".
- Skill `join` rewritten for the login flow (e-mail, code, "Log in again").
- README: install-and-login line, tools table, privacy (machine hash).
- Needs the bridge server with `/api/login` (tm3-bridge, 2026-12-03).

## 0.2.2

- No duplicate MCP registration on CLI join under the plugin.
