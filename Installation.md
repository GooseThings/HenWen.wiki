# Installation

- [Requirements](#requirements)
- [Step 1 — Install](#step-1--install)
- [Step 2 — First Launch: Create Your Account](#step-2--first-launch-create-your-account)
- [Step 3 — Commission: AMI Setup](#step-3--commission-ami-setup)
- [Step 4 — Commission: Rotate the Secret Key](#step-4--commission-rotate-the-secret-key)
- [Step 5 — Verify Your rpt.conf](#step-5--verify-your-rptconf)
- [Updating HenWen](#updating-henwen)

---

## Requirements

- AllStarLink 3 on **Debian 12 (Bookworm)** or **Debian 13 (Trixie)**
- Asterisk already installed and running (`systemctl status asterisk`)
- Python 3.8 or later
- Root access (required to write `/etc/asterisk/rpt.conf` and restart Asterisk)
- `sudo` — **optional but recommended.** Not needed to install or run HenWen; without it the Manager's restart/update/port/secret-key buttons won't work and you'd use a root shell for those instead. See [Does HenWen need sudo?](#does-henwen-need-sudo)
- `ffmpeg` — required for Announcements/Node ID audio uploads, live audio streaming/recording, and the Stream Relay feature (`sudo apt install ffmpeg`)
- `piper-tts` — required only for the text-to-speech Announcements feature; installed automatically into the venv by `install.sh`/`requirements.txt`, unlike `ffmpeg` there's no separate apt step. On an existing install being upgraded in place, re-run `venv/bin/pip install -r requirements.txt` to pick it up (a HenWen restart alone won't).

**Hardware:** a Raspberry Pi Zero 2 W (quad-core, has NEON) is a reasonable minimum for everything in HenWen — **except the Stream Relay's YouTube target**, which encodes a live video overlay and is genuinely CPU-heavy; a Raspberry Pi 4 (4GB+) or better is recommended if you plan to use that specific feature. The Broadcastify relay target is audio-only and stays light on any hardware. The original Pi Zero/Zero W (no NEON) is not sufficient for real-time audio streaming or recording at all, regardless of which features you use.

---

## Step 1 — Install

`install.sh` must run as **root**. If your account has `sudo`:

```bash
git clone https://github.com/GooseThings/HenWen.git
cd HenWen
sudo bash install.sh
```

On a minimal Debian install with no `sudo`, run it as root directly — you do
**not** need to install `sudo` to install HenWen:

```bash
su -
git clone https://github.com/GooseThings/HenWen.git
cd HenWen
bash install.sh
```

### Does HenWen need sudo?

Not to install, and not to run. The kiosk board, node status, connect/disconnect,
live audio, recording, announcements, Smart Connector and the rest all work
without it.

What `sudo` buys you is a specific set of **Manager UI buttons that need root**.
The HenWen service deliberately runs unprivileged, as the `asterisk` user, so
anything requiring root goes through a narrowly-scoped passwordless rule that
`install.sh` writes to `/etc/sudoers.d/henwen-systemctl`. That rule grants the
`asterisk` account exactly these commands and nothing else:

| Command | What it powers |
|---|---|
| `systemctl restart asterisk` | Restart Asterisk button |
| `systemctl restart HenWen` | Restart HenWen button |
| `systemctl daemon-reload` | Applying unit-file changes |
| `rotate_secret_key.sh` | Rotating `SECRET_KEY` from Manager → Settings |
| `update_service_ports.sh` | Changing the web/AMI port from the Manager |
| `systemd-run` | The **Launch Updater** self-update button |
| `audiosocket-tap/apply.sh` | Enabling the low-latency audio tap |

**If `sudo` isn't installed, the install still succeeds.** `install.sh` validates
that rule with `visudo`, which ships as part of the `sudo` package — so on a box
without it, the installer skips the rule, says so plainly, and carries on to finish
normally. HenWen installs, starts and runs; only the buttons
in the table above stop working. You can always do those things over SSH as root
instead:

```bash
systemctl restart asterisk
systemctl restart HenWen
```

So installing `sudo` is a **recommendation**, not a requirement — if you'd rather
not have it on the box, that's a perfectly reasonable choice, and the only cost is
using a root shell for those actions rather than the Manager buttons. If you do
want it on a minimal Debian install:

```bash
su -
apt update
apt install sudo
```

The installer:
- Installs Python dependencies into a virtual environment
- Checks that Asterisk's `app_mixmonitor.so` module is loaded (needed for the Listen feature)
- Creates and enables the `HenWen` systemd service (runs on port 5000), plus the journald log cap and the sudoers rule the Manager UI's restart/update buttons need (that rule is skipped, with an explanation, and the install still completes, if `sudo` isn't present — see above)
- Starts the service, then runs AMI setup (see Step 3) and offers to set up HTTPS for the Browser TX button (see [Browser TX](Features#browser-tx-transmit)) interactively

Verify it is running:

```bash
systemctl status HenWen
```

---

## Step 2 — First Launch: Create Your Account

Open a browser and go to:

```
http://YOUR_NODE_IP:5000
```

The first time you visit, you will be prompted to create the **initial Owner account**. This account has full access to everything, plus exclusive Node Lockout control. Set a strong password — it is stored as a salted hash and cannot be recovered if lost.

After creating the account you will be logged in and taken to the Dashboard.

> **Tip:** You can add more accounts later under **Manager → User Management**. Use **Admin** for operators who need full access but not raw config editing. Use **User (Kiosk)** for accounts that can only connect and disconnect nodes.

---

## Step 3 — Commission: AMI Setup

Most features (node connect/disconnect, monitor, status board, smart connector, audio streaming, recording, stream relay, node ID) require a working AMI connection. This is set up once.

> `install.sh` already ran `ami-setup.sh` for you interactively at the end of Step 1 — if that succeeded, you can skip straight to **3c — Verify** below. Use the steps below if you skipped it, it failed, or you need to redo it manually.

### 3a — Configure manager.conf

Edit `/etc/asterisk/manager.conf`:

```ini
[general]
enabled = yes
port = 5038
bindaddr = 127.0.0.1

[henwen]
secret = your_secret_here
read  = system,call,log,verbose,command,agent,user,config,dtmf,reporting,cdr,dialplan
write = system,call,log,verbose,command,agent,user,config,dtmf,reporting,cdr,dialplan
permit = 127.0.0.1/255.255.255.0
```

> The stanza name (`henwen` above) becomes your `AMI_USER`. Choose any name and secret you like.

Reload Asterisk to apply:

```bash
sudo asterisk -rx "module reload manager"
```

### 3b — Add credentials to the service file

```bash
sudo nano /etc/systemd/system/HenWen.service
```

Set these two lines to match what you put in `manager.conf`:

```
Environment="AMI_USER=henwen"
Environment="AMI_SECRET=your_secret_here"
```

Apply and restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart HenWen
```

### 3c — Verify

In the web UI, go to **Dashboard → AMI Diagnostics** and click **Run Test**. All checks should show green. If any fail, the output includes an exact fix instruction.

---

## Step 4 — Commission: Rotate the Secret Key

HenWen ships with a default `SECRET_KEY` that signs session cookies. You should replace it before putting the system into service.

Go to **Settings** in the web UI and click **Generate & Apply New Key** (or type your own, 16+ characters). This writes the new key to the service file and restarts the service. The Dashboard shows a warning banner until the key has been rotated.

The same page's **Network Ports** card (superuser only) lets you change the web UI's own port and the AMI port without hand-editing the service file — useful if either default collides with something else already running on the box. Changing the AMI port also updates `manager.conf` to match automatically. Changing the web UI port disconnects the current page without reloading it, since the URL itself changes — you'll need to navigate to the new port by hand afterward.

---

## Step 5 — Verify Your rpt.conf

Go to **Manager** in the web UI. Your node stanzas from `/etc/asterisk/rpt.conf` will be listed in the sidebar. Click any node to see and edit its settings.

- Use **Reload rpt.conf** on the Dashboard after saving changes (runs `rpt restart` — no full Asterisk restart needed).
- Use **Restart Asterisk** for changes that require a full restart.

---

## Updating HenWen

HenWen's code installs to `/opt/HenWen`, while your configuration and data live elsewhere and are **not** touched by a code update:

- AMI credentials and `SECRET_KEY` — `/etc/systemd/system/HenWen.service`
- Users, favorites, connectors, announcements, recording/stream relay settings — `/etc/asterisk/henwen.db`
- rpt.conf backups — `/etc/asterisk/rpt_backups/`
- Saved audio recordings — `/var/lib/asterisk/henwen_recordings/` (see [`RECORDINGS_DIR`](Reference#environment-variables))

The SQLite schema migrates automatically on startup, so new features need no manual database steps.

### In-app update (easiest)

Superusers see a dismissible bar at the top of the Manager when a new release is available (checked once a day against GitHub). Click **Launch Updater** to pull `main`, reinstall Python dependencies, and restart — no SSH needed. It runs as its own systemd unit so its own restart step can't kill itself mid-update, and it verifies the new code actually compiles before touching the running service, rolling back automatically if it doesn't. Only works if `/opt/HenWen` is a git checkout (true for anything installed via `install.sh`'s documented `git clone` step); it does not touch system config (Apache/HTTPS, sudoers, journald), same as Quick update below.

### Quick update (recommended)

Pulls the latest code and restarts the service. Your service file, database, and backups are all preserved. See [Releases](https://github.com/GooseThings/HenWen/releases) or [CHANGELOG.md](https://github.com/GooseThings/HenWen/blob/main/CHANGELOG.md) for what's new.

```bash
cd ~/HenWen          # the directory you originally cloned into
git pull
sudo cp -r app.py audio_relay.py recording.py stream_relay.py templates static tx-spike /opt/HenWen/
sudo systemctl restart HenWen
```

If a release adds new Python dependencies (check `requirements.txt`), also refresh the virtual environment:

```bash
sudo /opt/HenWen/venv/bin/pip install -r /opt/HenWen/requirements.txt
sudo systemctl restart HenWen
```

Installer-driven system changes (Apache/HTTPS for the TX button, the MixMonitor module check, sudoers rules, the journald cap) only run from `install.sh` itself — neither this quick-update path nor the in-app "Launch Updater" self-update button touches system config, by design, since an unattended updater must never silently open ports or request a public certificate. If you're upgrading an existing install and want the browser TX button's HTTPS set up, run it directly: `sudo bash /opt/HenWen/tx-spike/setup-https.sh <hostname> <email>`.

### Full reinstall

Re-running the installer also refreshes Python dependencies and the systemd unit. **It overwrites the service file** (`/etc/systemd/system/HenWen.service`) with the default template and re-runs AMI setup — so back up your service file first and restore it afterward, or you will lose your AMI credentials and `SECRET_KEY`:

```bash
cd ~/HenWen
git pull
sudo cp /etc/systemd/system/HenWen.service ~/HenWen.service.bak   # save your credentials
sudo bash install.sh
sudo cp ~/HenWen.service.bak /etc/systemd/system/HenWen.service   # restore them
sudo systemctl daemon-reload && sudo systemctl restart HenWen
```

### Verify

```bash
systemctl status HenWen
```

Then open the web UI and run **Dashboard → AMI Diagnostics → Run Test**. Hard-refresh the browser (Ctrl-Shift-R) to pick up any updated UI.
