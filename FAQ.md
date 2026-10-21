**English** · [简体中文](常见问题)

## Connecting

**Can't connect to the server (stuck on "Connecting…" or told the server can't be reached)**

- Check the address: when the address has neither a port nor `https://`, the client tries 9800 first and then 443, so `meet.example.com` reaches a server listening directly on 9800 as well as one behind a reverse proxy on 443; include the port if the server uses any other port.
- Check that the server's firewall and the cloud server's **security group** allow 9800/tcp.
- Run `openhane diag` on the server and look at the diagnostics.

**Sign-in and chat work, but there is no sound / it keeps saying it is connecting media**

The control connection works but the media connection was not established. This is almost always a network configuration problem:

- The server must allow **9800/udp** (and, recommended, 9801/tcp). Many people only open TCP.
- With Docker port mapping, frp or other forwarding, the external ports for UDP 9800 and TCP 9801 must match the server's ports (they cannot be mapped to different port numbers).
- If the domain is proxied through a CDN, UDP cannot reach the server; set `HANE_PUBLIC_HOST` to the server's real address.
- If your network blocks UDP (some corporate networks), the client switches to TCP 9801 automatically, as long as the server has that port open.

**Warned that the server certificate has changed**

The client remembered the server's certificate fingerprint on the first connection, and this time the fingerprint is different. Possible reasons:

- The admin reinstalled the server or changed the certificate's private key. Confirm the new fingerprint with the admin through another channel (it is shown in the server's startup log) and only trust it once it matches.
- **Someone is intercepting the connection** (for example on untrusted public Wi-Fi). If you cannot confirm the fingerprint, do not continue.

**The browser says "Your connection is not private"**

The server uses a self-signed certificate (the default). Once you have checked the address, you can choose to proceed. To get rid of the warning for good, the admin needs to set up a proper certificate (see section 4 of the [deployment guide](Deployment-Guide)). The desktop and mobile apps are not affected.

**What happens when the connection drops**

When the network drops briefly, the client reconnects automatically. If it comes back within 60 seconds, you stay in the same room, and others see you as reconnecting.

## Audio

**Others hear echo / noise**

- Use headphones if you can.
- Set noise suppression to "AI" (Settings → Audio; it is the default on computers and Apple devices). It removes keyboard clicks, barking dogs and background voices. On Apple devices you can also turn on the system's Voice Isolation in Control Center.
- In noisy environments, switch to "Push to talk".

**Voice activation isn't sensitive enough, or triggers by mistake**

Adjust the sensitivity in Settings → Audio: the automatic mode adapts to background noise, or you can drag the threshold manually.

**Push to talk in the web client only works while the page is in the foreground**

This is a browser limitation. To use push to talk in other programs (games, for example), use the desktop app or the macOS app, which support global shortcuts (including mouse side buttons).

**No sound (others can hear me, but I can't hear them)**

- The browser may have blocked autoplay: click "The browser paused audio playback. Click here to enable sound" when it appears at the top of the page.
- Check that you haven't clicked "Turn off sound" (the headphones icon), and check your system's output device.

## Cameras and screen sharing

**Can't share the screen on macOS / the share is black**

In "System Settings → Privacy & Security", find the screen recording permission (the name varies slightly between macOS versions), allow OpenHane, then reopen the app.

**How do I share my screen on iPhone / iPad?**

Tap "Share", choose OpenHane from the list the system shows, and start the broadcast. You can switch to other apps while sharing.

**Shared text is hard to read, or video is choppy**

You can choose a mode when sharing:

- **Smart** (default): detects the content automatically, prioritizing clarity for documents and code and smoothness for video and games.
- **Clarity**: for documents, code and spreadsheets.
- **Smoothness**: for video, games and animation.

When the server's bandwidth or your upload bandwidth is insufficient, quality and frame rate drop automatically. The admin may also have limited the resolution, frame rate or bitrate of shares.

Some ISPs throttle UDP: as soon as traffic flows, many packets are dropped, and the picture gets blurrier and the resolution drops very low. In that case the client switches screen sharing to TCP automatically and shows "UDP is unstable on this network (packet loss or high latency); screen sharing switched to TCP (voice is unaffected)". In the web client and desktop app, "Screen sharing transport" under "Connection info" shows whether the share currently uses UDP or TCP.

**The web client says "This browser can't encode the video formats screen sharing needs (H.264)"**

Screen sharing needs at least H.264. Firefox gets H.264 from the automatically downloaded OpenH264 plugin, which may be missing in offline environments or on locked-down corporate Firefox installs. Use Chrome, Edge, Safari or the desktop app instead.

**Someone's video shows "Poor connection, video paused"**

The bandwidth between you and the server cannot carry even the lowest video quality, so video is paused to keep audio working. It resumes automatically when the network improves.

## End-to-end encryption

**A video tile shows "Setting up encryption…"**

You haven't received that person's key yet, so their audio and video can't be decrypted for now. This usually disappears within a second or two; if it stays, the other person's network may have problems; ask them to rejoin the room.

**What is the safety code? What if mine differs from someone else's?**

The safety code is 8 emoji, each with its name below (for example 🐶 Dog, 🚀 Rocket), computed from the identities of everyone in the room. Read them out to each other in the meeting, or compare them side by side. If everyone sees the same code, everyone sees the same member list and nobody has been secretly added. If the codes differ, someone sees different members than you do: first check whether someone just joined or left (the code changes with membership) and compare again; if they still differ, do not discuss sensitive matters in that room, and contact the admin.

**What does end-to-end encryption protect?**

Voice, video, screen shares, and chat messages and images. Who is in which room and who is speaking are not encrypted end to end (the server needs this information to work). Someone who joins the room later, or reopens the app, may not see earlier messages: they don't have the keys for them.

## Identity and permissions

**I switched computers / cleared my browser data and lost my admin rights**

Identities are stored on the device: Apple devices sync them automatically through iCloud Keychain; the desktop app and the browser do not sync. Ask another admin to set your role again under "Users", or ask the server admin to generate a new token (`openhane token create --role admin`).

**I was kicked or banned**

The message shows who did it and why. If the ban has an expiry, you can reconnect after it ends; if you have questions, contact the server's admin.

## Privacy

**What does the server store?**

- Your nickname, user ID and last-seen time; your IP address (admins can turn off storing IPs in the settings).
- Chat messages and images (kept for 7 days by default; admins can change this or turn off storage). Images are re-encoded on the server, so metadata such as the location is not stored. In end-to-end encrypted rooms the server only stores encrypted messages and images it cannot read; the sender's app removes image metadata before encrypting.
- An audit log of admin actions (kept for 90 days by default).
- **No audio or video is recorded.** Without end-to-end encryption, audio and video pass through the server but are never stored.

**What can people see without connecting?**

The server name, whether it needs a password, how many people are online, and the server logo (`/api/v1/info`, `/api/v1/logo`). Clients use this to show the online count and signal strength in the server list. Nicknames and room names are only visible after connecting.
