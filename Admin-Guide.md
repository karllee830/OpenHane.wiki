**English** · [简体中文](管理员手册)

This guide is for server admins and moderators: roles and permissions, everyday settings, rooms, moderation, bans, invites, auditing, and the command-line tools on the server. For deployment, see the [Deployment Guide](Deployment-Guide).

## 1. Identities and roles

OpenHane has **no accounts**. Each client generates a key the first time it runs and derives a fixed user ID (UID) from it for each server. Nicknames can be changed freely; the UID stays the same.

- **Apple devices**: the identity is stored in the keychain and synced across your Mac, iPhone and iPad through iCloud Keychain by default, so your identity and permissions follow you to a new device.
- **Desktop app (Windows / Linux)**: the identity is stored encrypted on the machine.
- **Browser**: the identity belongs to the browser profile; **clearing site data loses the identity**. Admins should use the desktop app or the Apple clients.
- **Lost identity**: connect with a new identity and have another admin set your role again under "Users", or generate a new admin token on the server and redeem it yourself.

| Role | What it can do |
|---|---|
| **Admin** | Everything: server settings, tokens, roles, bans, the audit log, plus all moderator actions |
| **Moderator** | Keeps meetings in order: creates and manages rooms, force-mutes, moves, kicks and bans (up to 24 hours) |
| **Member** (default) | Speaks, turns on the camera, shares the screen and chats (within the server settings) |

In addition, the **creator of a temporary room** has moderator permissions in that room until it closes.

Rules:

- You can only manage people with a lower role than yours: moderators cannot manage moderators or admins, and admins cannot kick or ban each other; they can only demote each other with "Set role".
- A server must always keep at least one admin.
- All permissions are enforced by the server, and media permissions are synced to the media server. Even a tampered client cannot share its screen without permission or speak after being force-muted.

## 2. Privilege tokens

Tokens are used to promote someone to moderator or admin.

- **Create**: server admin panel → "Privilege tokens"; choose the role, the number of uses and the expiry, and optionally add a note. You can also create them from the command line on the server (see section 9).
- **Use**: the other person enters the token in the client under "More → Use privilege token". You can also turn a token into a link; when someone opens it, the client asks them to confirm first.
- Tokens **only promote, never demote**: when an admin redeems a moderator token, their role stays the same and the token is not used up.
- Tokens can be revoked at any time; the list shows who used each token and how many uses are left.

## 3. Server admin panel

Open it in the client under "More → Server admin" (visible to admins only). Changes take effect for all online users immediately.

The web client and the desktop app (Windows / Linux) have the full admin panel. The macOS app has only the General, Audio, Privilege tokens, Users, Bans, Invites and Audit log tabs; the iPhone / iPad app has no admin panel.

| Tab | Contents |
|---|---|
| General | Server name, welcome message, server password, maximum online users, mute on join, how many days to keep chat history, chat image size and storage limits |
| Audio | Voice bitrate preset (Economy 16 / Standard 32 / HD 64 / Music 128 kbps), whether members may use music mode |
| Video & sharing | Whether cameras are allowed, maximum camera resolution; whether screen sharing is allowed, minimum role to share, maximum share resolution / frame rate / bitrate, simultaneous shares per room, whether sharing audio is allowed; screen sharing transport (TCP first / UDP first) |
| Rooms | Main room name, minimum role to create temporary rooms, maximum number of temporary rooms, how long an empty room stays open |
| Security | End-to-end encryption policy (Off / Optional / Required), whether to store members' IP addresses, how many days to keep the audit log |
| Privilege tokens | Create, view and revoke privilege tokens |
| Users | Everyone who has connected: online status, last seen, set role |
| Bans | Ban list, add bans, lift bans |
| Invites | Create, view and revoke invite links |
| Audit log | A record of admin actions, filterable by action type |

The identity security level, low-latency voice, the camera frame rate limit, the maximum message length, a custom voice bitrate and the video codec policy are not in the panel; set them from the command line on the server (see sections 9 and 10).

On servers with limited bandwidth, lower the screen sharing bitrate and frame rate limits, or reduce the number of simultaneous shares per room.

Each device chooses the video codec for screen sharing automatically (AV1 or H.265 when a hardware encoder is available, otherwise H.264), so there is nothing to set. If shares from some devices show corruption or green screens and you suspect a faulty hardware encoder in a graphics driver, run `openhane settings set video.codec_policy '"compat"'` on the server to make everyone use H.264 only, and switch back to `'"auto"'` when you are done troubleshooting.

### Server name

The server name is shown in the clients' server list, on the web join page and at the top left of the meeting.

- Set it with the `HANE_SERVER_NAME` environment variable or as an admin under "General"; **the name set in the admin panel takes precedence**. Clearing the name in the panel and saving goes back to the environment variable (or "OpenHane" if it is not set).
- Up to 32 characters, with no line breaks, zero-width characters, direction overrides or other invisible characters, and no excessive stacking of accent marks. A name that breaks these rules is rejected when saved; an invalid `HANE_SERVER_NAME` stops the server from starting, with the reason in the log.
- When a user has added a note for the server, the list and the meeting show the note, with the server name in small gray text next to it.

### Server logo

Put an image named `logo.png` in the data directory (`/data` in Docker; the compose files mount `./data`), and the clients show it in the server list, on the web join page and in the meeting sidebar, instead of the first letter of the server name. `logo.jpg` works too.

- Requirements: PNG or JPEG, **square**, 256–1024 pixels per side, up to 1 MB; 512×512 or larger is recommended. It is shown with rounded corners, and a transparent background is kept. An image that does not meet the requirements is not shown, and the server log says why (for example, its actual size).
- The server turns it into a hidden file `.logo` in the data directory (scaled down to 512 if larger, always converted to PNG). Clients get that file; your original is never modified and never sent to clients as is. You don't need to manage `.logo`: it is deleted along with the original and regenerated if it is changed.
- Replacing or removing the image takes effect without a restart; clients pick it up the next time they refresh the server list (about every 30 seconds).
- Like the server name and the online count, the logo is public: it can be seen without connecting.

### Chat images

Members can send images in the chat: click the image button to the left of the message box, drag an image into the chat, or paste it into the message box (on iPhone / iPad, pick from Photos). Click an image in a message to view it full size and save it.

- Each image can be up to 10 MB by default; change this under "General" (`chat.image_max_mb`, up to 50). Set it to 0 to turn off images. Clients compress every image before sending it: the longer side is scaled down to 2048 pixels and most images end up under 1 MB.
- During a meeting, images give way to voice and video: priority is voice, then cameras, then screen shares, then chat images. Images use only the bandwidth the meeting leaves free. Whenever a client sees signs of congestion (rising delay, packet loss, or video limited by bandwidth), it slows its image uploads and downloads down at once, and speeds them up again when things recover. There is no fixed bandwidth limit, so on an idle network images still go at full speed. A screen share likewise gives way when voice or a camera is struggling.
- The server only accepts PNG and JPEG (clients convert other formats first) and re-encodes every image: anything longer than 4096 pixels is scaled down, photos are rotated upright, and metadata such as the location is removed. In end-to-end encrypted rooms the server cannot see images: the sender's app re-encodes them the same way, then encrypts them.
- Images are stored under `chat-images/` in the data directory and expire with the chat history (`chat.retention_days`). When chat history is not stored, an image is deleted when its message drops out of memory (the latest 200 messages are kept) or the server restarts; images in a temporary room are deleted when the room closes.
- All images together can take up to 2048 MB by default (`chat.image_storage_mb`). When storage is full, new images are rejected and the server log shows a warning.
- Only people in the same room can see the images: uploading and viewing require the person's session credential, which stops working once they leave the server. How often each person can send images is also limited.

## 4. Rooms

- **Main room**: always present and cannot be closed; everyone lands here after connecting to the server.
- **Temporary rooms**: by default only moderators and above can create them (this can be opened to members in the "Rooms" tab). They can have a password, be locked, have a member limit, and override settings such as "Only moderators can share screen / turn on cameras", "End-to-end encryption" and "Voice bitrate limit". After the last person leaves, the room closes automatically after the configured delay (5 minutes by default).
- **Switching rooms**: click a room name in the sidebar to enter it, with almost no interruption to audio. Switching stops your screen share; your camera turns back on in the new room.
- **Moving members**: moderators can drag a member to another room (desktop app and web client), or choose "Move to" in the member menu. "Bring everyone back to the main room" in the room menu sends everyone back to the main room.
- Moderators and above can enter password-protected rooms without the password; only moderators and above can enter locked rooms or bring people into them.

## 5. Moderation

Click or right-click a member (on phones: long-press) to open the menu. It starts with that member's volume, followed by the actions you are allowed to take:

| Action | Effect |
|---|---|
| Mute / Allow to speak | A person muted by a moderator cannot unmute until a moderator lifts it. Afterwards their microphone is published again but stays muted; they decide when to unmute |
| Stop screen share | Ends their screen share |
| Turn off camera | Turns off their camera (they can turn it on again later) |
| Remove from room | Sends them back to the main room |
| Kick | Disconnects them (you can give a reason; they see who kicked them and why) |
| Ban | Kicks them and blocks them from reconnecting; see the next section |
| Make admin / Remove admin | Admins only. Same as "Set role" under "Users"; "Remove admin" makes them a member |

The room menu also has "Mute everyone". All moderation actions take effect immediately and are recorded in the audit log.

### Connection info

Admins also see the member's connection info at the bottom of the menu (desktop app, web client and macOS app), in three lines:

1. **Latency · IP**, for example `23 ms · 203.0.113.10`.
   - Latency is the round-trip time of the member's control connection to the server, measured by the server every 10 seconds. It does not include the voice and video path. Values above 9999 ms show as `9999+ ms`.
   - The IP is the address the server sees. Behind a reverse proxy, this is the real client IP only if the proxy is listed in `HANE_TRUSTED_PROXIES`. Click it to copy it; a long IPv6 address that does not fit scrolls back and forth.
2. **Location**: the country flag, then country, province / state, city and ISP, looked up in the server's offline [ip2region](https://github.com/lionsoul2014/ip2region) database. Names are in Chinese for most addresses (some addresses outside China are in English); addresses missing from the database show no location. On Windows, which has no flag emoji, the desktop app and web client use a bundled flag font.
3. **Client**: the client type and the version it reports, for example `macOS (0.2.0)` or `Windows (0.2.0-beta.1)`.

The IPv4 location database is built into the server. The IPv6 database (about 37 MB) is not: for IPv6 addresses the menu shows "IPv6 location needs a database download". Click it and confirm, and the server downloads `ip2region_v6.xdb` from GitHub into its data directory, checks it, and uses it from then on, including after restarts. With Docker, keep the data directory on a persistent volume, or the file has to be downloaded again after the container is recreated. If the server cannot reach GitHub, download the file from the ip2region repository yourself, put it in the data directory and restart the server. The download is recorded in the audit log.

## 6. Bans

- You can ban by **UID**, **IP** or **IP range (CIDR)**, for anywhere from 10 minutes to permanently, with an optional reason.
- Bans take effect immediately: matching online sessions are kicked, and later connections are rejected during sign-in.

## 7. Invite links

Server admin panel → "Invites": create a link, optionally with a number of uses, an expiry and a role it grants.

- When someone opens the link, they can choose "Open in the OpenHane app" or "Join in the browser".
- Joining through an invite link **does not require the server password**, which is handy when the server has a password but you want to let someone in temporarily.
- An invite link that grants a role works like "invite + token": the person gets that role as soon as they join.

## 8. End-to-end encryption

The end-to-end encryption policy in the "Security" tab:

| Policy | Effect |
|---|---|
| Off | End-to-end encryption is not available |
| Optional (default) | Enabled per room in the room settings |
| Required | All rooms (including the main room) are encrypted; clients that do not support end-to-end encryption cannot enter, and those already online are disconnected |

When enabled, voice, video and screen shares in the room can only be decrypted by the people in the room; the server (including admins) cannot see them. Everyone can click the encryption badge to compare the **safety code**: if everyone sees the same code, nobody has been secretly added. Chat messages and images in the room are encrypted too; the server only stores them encrypted. Who is in which room and who is speaking are not covered by the encryption. Members who join later, or reopen the app, may not see earlier messages.

## 9. Command line on the server

Run these on the machine running the server (Docker: prefix commands with `docker exec openhane /openhane`; for systemd deployments, set `HANE_DATA_DIR` first). While the service is running, changes take effect immediately; when it is not running, the database is modified directly and changes take effect on the next start. `ban add`, `notice` and `diag` only work while the service is running.

```text
openhane token create --role admin|moderator [--uses 1] [--expires 24h] [--note "..."]
openhane token list
openhane token revoke <id>
openhane user list [--role admin|moderator|member]
openhane user set-role <uid> <role>
openhane settings get [key]
openhane settings set <key> <json>        e.g. openhane settings set server.max_clients 200
openhane ban add <uid|ip|cidr> [10m|24h|permanent] [reason]
openhane ban list
openhane ban remove <id>
openhane notice <text>                    send an announcement to all online users
openhane diag                             connectivity and resource diagnostics
openhane backup [--out <path>]            back up the database while online
```

See section 10 for the meaning and default of every setting.

## 10. All server settings

Settings in the server admin panel are stored in the server's database; you can also view and change them with `openhane settings get` / `set` (values are JSON). Changes take effect for everyone immediately.

| Key | Default | Description |
|---|---|---|
| `server.name` | `"OpenHane"` | Server name |
| `server.welcome_message` | `""` | Welcome message shown on entry |
| `server.password` | None | Server password (stored as an Argon2id hash) |
| `server.max_clients` | `100` | Maximum online users |
| `join.force_mute` | `false` | Force-mute people when they join |
| `identity.min_security_level` | `0` | Minimum identity security level (proof of work, prevents mass-generated identities) |
| `audio.preset` | `"standard"` | `economy` / `standard` / `hd` / `music` / `custom` |
| `audio.max_bitrate_kbps` | `32` | Voice bitrate, only used when `audio.preset` is `custom` (8–510) |
| `audio.allow_music_mode` | `true` | Whether users may turn on music mode |
| `audio.low_latency` | `false` | Use 10 ms frames (lower latency, slightly more overhead) |
| `camera.enabled` | `true` | Whether cameras are allowed |
| `camera.max_resolution` | `"720p"` | `360p` / `540p` / `720p` / `1080p` |
| `camera.max_fps` | `30` | |
| `screen.enabled` | `true` | Whether screen sharing is allowed |
| `screen.min_role` | `"member"` | Minimum role allowed to share |
| `screen.max_resolution` | `"1440p"` | `1080p` / `1440p` / `2160p` / `native` |
| `screen.max_fps` | `60` | |
| `screen.max_bitrate_kbps` | `8000` | Bitrate limit per share |
| `screen.max_concurrent` | `2` | Simultaneous shares per room |
| `screen.allow_audio` | `true` | Whether sharing system sound is allowed |
| `media.share_transport` | `"tcp"` | Transport for screen sharing connections (voice and cameras always use UDP): `tcp` (TCP first, UDP when TCP cannot connect) / `udp` (UDP first; clients switch to TCP automatically on sustained packet loss or latency spikes). Always UDP when the TCP fallback port is not open |
| `video.codec_policy` | `"auto"` | `auto` (chosen per device hardware: AV1 > H.265 > H.264) / `compat` (H.264 only, for troubleshooting hardware encoders). Not shown in the admin panel; set it from the command line |
| `security.e2ee_policy` | `"optional"` | `off` / `optional` / `required` (see section 8) |
| `rooms.create_min_role` | `"moderator"` | Minimum role that can create temporary rooms |
| `rooms.max_temporary` | `20` | Maximum number of temporary rooms |
| `rooms.empty_timeout_sec` | `300` | How long an empty temporary room stays before it is removed |
| `rooms.main_name` | `"主会议"` | Main room name |
| `chat.retention_days` | `7` | Days to keep chat history; 0 means chat is not stored (only the latest 200 messages are kept in memory) |
| `chat.max_length` | `2000` | Maximum length of a message |
| `chat.image_max_mb` | `10` | Size limit for each chat image (MB, up to 50); 0 means images can't be sent |
| `chat.image_storage_mb` | `2048` | Total space for chat images (MB); new images are rejected when it is full |
| `audit.retention_days` | `90` | Days to keep the audit log |
| `privacy.store_ip` | `true` | When off, IPs are not stored (rate limits and ban checks happen in memory only) |

## 11. Audit log

Server admin panel → "Audit log": records all admin actions, including who did what to whom and when, such as setting changes, token creation and redemption, role changes, moderation actions, bans, invite creation and use, and room creation and closing. Entries are kept for 90 days by default (configurable in the "Security" tab).
