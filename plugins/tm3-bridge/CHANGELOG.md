# Changelog: tm3-bridge plugin

## 0.5.2 (2026-12-30)

- Client 0.6.3 (release `bridge-v0.6.3`): a chat that has been open for hours asks the server for its keys before giving one to a new device, instead of giving the one it remembers.
- A key that is no longer the one of its version is put aside as it was; 0.6.2 could write the new one over it.
- A long answer read through a pipe comes out whole; it stopped at 64 KB when the reader was slow.

## 0.5.1 (2026-12-30)

- Client 0.6.2 (release `bridge-v0.6.2`): a message opens with any key this computer holds for its channel, so the older messages of a channel that once had two keys open again. There was no client 0.6.1 release.
- A key this computer makes counts only once the server took it. One left by an older version is put aside, never deleted.
- Signing in again on the same computer gives its keys back to the server, so nobody else has to be online.

## 0.5.0 (2026-12-29)

- Client 0.6.0 (release `bridge-v0.6.0`): a new device waits for you. The e-mailed code alone no longer adds a device to someone who already has had one: a device where you already use the bridge approves it. Your first device enters with its code, as before, and nobody signed in today has to sign in again.
- New tools: `bridge_devices` (your devices, and the ones waiting) and `bridge_device_decide` (let one in or turn it down, only as you say).
- Logging in again on a computer that is still signed in keeps its keys, so nobody has to approve it.
- Skill `join` says what to do when a login answers `waiting`.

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
