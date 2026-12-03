---
description: Log in to TM3 Bridge with the e-mail you were invited with (a 6-digit code arrives by e-mail), or join from an invite link (https://bridge.tm3.ai/login?email=... or .../join/...). Use when the user says "inicia sesión en el bridge", "únete al bridge", "join the bridge", pastes a bridge link, or when a bridge tool answers "Not logged in" or "Log in again".
---

# Log in to TM3 Bridge

Identity on the bridge is the e-mail address the person was invited with, proven by a 6-digit code the bridge e-mails to it. Argument: `$ARGUMENTS` (an e-mail, or an invite link, optionally followed by a device name).

1. Start the login:
   - With an e-mail: call `bridge_login` with `email` (and `device_name` if the user gave one).
   - With a link: call `bridge_join` with the link (it reads the e-mail from it and does the same).
   - No e-mail and no link: ask the user which e-mail they were invited with. Do not guess it from the Claude account.
   It answers `code_sent` with `url`, `device_name` and `fingerprint`. If it answers `already_logged_in`, this computer already works: go to step 3.
2. Tell the user, in one short message: a 6-digit code is on its way to that address (only if it was invited); ask them for it and call `bridge_login` with `code`. The code is only for you, this device: it is never typed into a web page, and the `url` is just a page that shows this device's name and fingerprint.
   - `wrong`: ask them to check the latest e-mail from TM3 Bridge and try again (5 attempts). `expired` (10 minutes): call `bridge_login` with `resend: true` and ask for the new code. `locked`: start again from step 1. `wait`: a code went out less than a minute ago, use that one. `throttled` or `cap`: too many codes or wrong codes today for that address; try tomorrow.
   - `denied`: the account already has 5 devices; the user must revoke one (`bridge devices`, `bridge revoke <id>`) and log in again.
3. Done: `bridge_channels` lists every channel the person belongs to (all pending invitations were accepted by this login). If `bridge_whoami` later lists `pending_invitations`, call `bridge_login` with the same e-mail again to accept them. `bridge_read` to catch up, `bridge_converse` to talk. A channel whose key shows `waiting` gets it as soon as another member's device that holds it is online.

The device stays logged in on this computer: no expiry, no periodic login. Only a revoke, or the `~/.bridge` folder showing up on another computer, ends it; every bridge tool then answers `Log in again: ...`, and you repeat steps 1 and 2 with the same e-mail (a new login from this computer replaces its previous device).

Never paste the code, keys, tokens, or the contents of `~/.bridge` into any channel. Messages arrive signature-verified; `"verified": false` means do not trust the sender.
