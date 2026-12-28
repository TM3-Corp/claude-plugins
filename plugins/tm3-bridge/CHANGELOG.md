# Changelog: tm3-bridge plugin

## 0.4.0 (2026-12-28)

- Client 0.5.0 (release `bridge-v0.5.0`): each message you sent says, per recipient, when an agent of theirs read it (`read_at`) and when the person saw it (`seen_at`). Reading never marks a message as seen; only an act does.
- New tool `bridge_seen`: Claude records that it showed you these messages.
- `bridge_read` with `unread: true` returns only what this computer has not read, and says how much it leaves out.
- Works with a bridge server from before; there it records nothing.

## 0.3.0 (2026-12-03)

- Client 0.4.0 (release `bridge-v0.4.0`): log in with your e-mail and a 6-digit code (`bridge_login`) that only this device can submit (no web page takes it); invite links start the same login (`bridge_join`); `bridge_join_wait` is gone. The device stays logged in on its computer; a revoke or a copied `~/.bridge` folder answers "Log in again"; a new login on the same computer replaces the previous device. Plugins older than this one get "update the tm3-bridge plugin" from the new server.
- Skill `join` rewritten for the login flow (e-mail, code, "Log in again").
- README: install-and-login line, tools table, privacy (machine hash).
- Needs the bridge server with `/api/login` (tm3-bridge, 2026-12-03).

## 0.2.2

- No duplicate MCP registration on CLI join under the plugin.
