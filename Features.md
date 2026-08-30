# Features

- [Smart Connector (Auto Connector)](#smart-connector-auto-connector)
- [Announcements](#announcements)
- [Weather Alerts](#weather-alerts)
- [Node ID](#node-id)
- [Audio Recording](#audio-recording)
- [Stream Relay](#stream-relay)
- [Browser TX (Transmit)](#browser-tx-transmit)

---

## Smart Connector (Auto Connector)

Found under **Manager → Smart Connector**.

Automatically links to a remote node on a schedule, waits for the local node to go idle before connecting, observes a settle period, then disconnects after a configurable idle timeout.

**Schedule types:** Manual only, Daily, Weekly (choose days), Bi-Weekly, Monthly, Every 2 Months, Quarterly, Yearly, One-Time (auto-disables after firing).

Before enabling a connector, run the **Pre-flight Diagnostics** in the same section to verify all AMI paths work correctly.

---

## Announcements

Found under **Manager → Announcements**. Available to Admin and Superuser accounts.

Upload an audio file (mp3, wav, ogg, flac, m4a), or type a message and have it converted to speech — either way, schedule it to play on a node. Files are converted to 8 kHz mono ULAW automatically via `ffmpeg`. Each announcement has a time window, repeat interval, idle-settle period (waits for the node to be quiet before playing), and local-only vs all-links playback mode.

**Text-to-speech**: pick "Type Text" instead of "Upload File", choose a voice, and write the message (800 characters max). A voice must be downloaded once before it can be used — the picker shows which voices are already available and lets you fetch a new one (roughly 60-115MB per voice, from the [Piper voices](https://huggingface.co/rhasspy/piper-voices) project). Use the Preview button to hear a message on the node before saving it as a scheduled announcement. Editing a TTS announcement's text re-synthesizes the audio in place.

---

## Weather Alerts

Found under **Manager → Weather Alerts**. Available to Admin and Superuser accounts.

Polls the National Weather Service every couple of minutes for active Tornado Warnings, Severe Thunderstorm Warnings, and similar severe weather products for a configured county/zone, and automatically creates and schedules a TTS announcement for each one that's currently active — no manual action needed. Announcements disappear on their own once NWS shows the alert has ended, or can be removed manually from the Currently Active list (if the alert is still active in NWS's feed, it may reappear on the next check).

Click **Detect Zone** to auto-fill the zone from your node's configured location, or enter an NWS UGC code manually. Pick which alert types to watch (Tornado Warning and Severe Thunderstorm Warning are on by default), a node, playback mode, voice, and how often an active alert repeats. Unlike routine Announcements, these ignore the quiet-hours window entirely and have a "max defer" setting that can force playback even if the channel hasn't gone idle, so a real warning isn't silently delayed for too long. Use **Send Test Alert** to verify the whole pipeline without waiting for real weather.

---

## Node ID

Found under **Manager → Node ID**.

Plays a configurable sound file for FCC-required station identification. Triggers on initial key-up (optional), every N seconds of continuous activity, and M seconds after the node goes idle. Monitors multiple nodes simultaneously.

**Playback mode** controls where the ID is actually heard:

- **Local only** (`localplay`) — reaches other connected AllStarLink nodes, but never this node's own local RF-attached repeater/controller.
- **All connected links** (`playback`) — reaches your own local RF-attached repeater/controller too, *and* every currently-linked node along with their own equipment.

> **Know which mode you need before enabling this.** If this node's purpose is to *be* your repeater's own controller (in lieu of a traditional stand-alone controller/ID'er), **Local only** will never put the ID out over your own RF at all — you likely need **All connected links** for a valid FCC ID. But that mode also plays the ID out over whatever else happens to be linked at the time, including their RF equipment if they have any — identifying a station that isn't theirs on a system they don't control. There's no setting that avoids this tradeoff entirely; it's inherent to how AllStarLink audio routing works, so use it deliberately.

---

## Audio Recording

A **Record** button appears next to Listen on the Status Board for any account the owner has flagged **Can record** in User Management (a per-account flag, checked for every role including the owner). Configure the pipeline itself under **Manager → Recording Settings** (owner only).

Recordings trim continuous dead air down to a configurable ceiling (not to zero, so a natural pause still sounds natural), splice in a periodic spoken timestamp, and auto-stop at a configurable maximum duration. Stopping a recording — including by just closing the browser tab — triggers an automatic download to your device; the file also stays on the server under a global and per-user storage cap plus age-based retention (both enforced by a background sweep), browsable and deletable from **Manager → Recordings** (admin and above).

---

## Stream Relay

Found under **Manager → Stream Relay**. Owner only.

A persistent, always-on relay of one node's live audio to [Broadcastify](https://www.broadcastify.com/) and/or YouTube Live, targeting one node at a time. Each destination is enabled independently. Once turned on it keeps running continuously in the background — independent of any recording session, any browser tab, or whether anyone is actually listening — and reconnects automatically, including recovering a single target's connection on its own if it drops (a network blip, for example) without disturbing the other one.

The YouTube target pushes plain RTMP (the same mechanism OBS's "Go Live" uses — no Google sign-in needed here) and includes a live audio waveform video track with a text overlay: your station callsign/node, a live clock (Zulu/UTC), a configured website line, and a scrolling ticker of local weather, active NWS alerts, currently-connected nodes, and today's still-upcoming Smart Connector connections, all in front of a subtle animated background. See [Requirements](Installation#requirements) for the hardware this specifically needs — meaningfully more than the rest of HenWen. The Broadcastify target is audio-only and light on any hardware.

---

## Browser TX (Transmit)

Lets any logged-in account key up and talk through the node straight from the Kiosk — a **TX** button in the header opens a hold-to-talk bar (mic gain slider with live level meter, radio-style RX mute while keyed, and fail-safes that unkey on release/blur/tab-hide/page-close or after 5 minutes idle). No radio required. Audio goes browser → Asterisk directly over WebRTC; it never touches the HenWen/Flask process. Since only Owner/Superuser/Admin can create accounts in the first place, any account that exists has already been vetted to transmit.

This is opt-in and needs two things set up once, in order, from the box's own shell (not the web UI):

1. **HTTPS.** Browsers block microphone access outside a secure context, so the Kiosk needs to be served over `https://` (plain `http://<lan-ip>:5000`, the installer's default, doesn't qualify). If you don't already have this, `install.sh` offers to set it up interactively, or run it any time: `sudo bash /opt/HenWen/tx-spike/setup-https.sh <hostname> <email>` — needs a public hostname already pointed at this box and port 80 forwarded (for the cert challenge) plus port 443 (or `--port N` for a different one — useful if your ISP blocks forwarding ports below 1000). If your ISP blocks port 80 too, add `--dns-manual` to use a DNS-based challenge instead (works with any DNS provider, doesn't auto-renew). No public hostname or port forwarding available at all (CGNAT, blocked ISP, a cloud box you don't want publicly exposed)? HenWen doesn't script this case, but any third-party service that can front HTTPS for a local port works — Tailscale Serve/Funnel, Cloudflare Tunnel, and similar all fit, as long as they proxy plain HTTP to this box's Flask port and a WebSocket-capable proxy to Asterisk's `:8088` for `/asterisk-ws` (see `tx-spike/pjsip.snippet`/`apply.sh` for exactly what that endpoint needs).
2. **Asterisk PJSIP/WebRTC config:** `sudo bash /opt/HenWen/tx-spike/apply.sh` — enables the needed Asterisk modules, adds a locked-down SIP endpoint, and wires the WSS signaling proxy through Apache.

Once both have run, the TX button appears automatically for any logged-in session. Use **Manager → TX Diagnostics** any time to check readiness end to end (HTTPS, PJSIP endpoint, Apache, RTP/STUN, NAT) without leaving the browser — that diagnostics page itself is still Admin/Superuser/Owner only. Full network requirements (router forwards, LAN-only notes) and rollback are in [`tx-spike/README.md`](https://github.com/GooseThings/HenWen/blob/main/tx-spike/README.md).
