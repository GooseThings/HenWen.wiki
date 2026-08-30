# Troubleshooting

**Service won't start:**
```bash
journalctl -u HenWen -n 50
systemctl status HenWen
```

**Can't reach the web UI:**
- Confirm the service is running: `systemctl status HenWen`
- Check that port 5000 is not blocked by a firewall: `ss -tlnp | grep 5000`
- Try `http://127.0.0.1:5000` directly on the node

**Permission denied saving rpt.conf:**
- The service runs as the `asterisk` user, which must be able to write `rpt.conf`. Check: `grep User= /etc/systemd/system/HenWen.service` — should say `User=asterisk`, and confirm that user has write access to `/etc/asterisk/rpt.conf`.

**rpt.conf changes don't take effect:**
- Click **Reload rpt.conf** on the Dashboard after saving. If that doesn't help, use **Restart Asterisk**.

**AMI login failed:**
- Confirm `AMI_USER` and `AMI_SECRET` in the service file exactly match the stanza name and secret in `manager.conf`.
- Verify `enabled = yes` in `[general]` of `manager.conf`.
- Confirm the AMI user stanza has `write` permissions including `command`.
- Check Asterisk is running: `systemctl status asterisk`
- Run the AMI Diagnostics test in the Dashboard for a step-by-step report.

**Node connect/disconnect has no effect:**
- Confirm AMI test passes first.
- Verify your node number appears in the local node dropdown (it must be in `rpt.conf`).
- Check the rpt.conf has a valid `[NODENUMBER]` stanza with a `rxchannel` configured.

**Asterisk restart fails from the UI:**
- Service must run as root.
- Verify Asterisk is managed by systemd: `systemctl status asterisk`

**Audio streaming (Listen) produces no sound:**
- Requires an active Asterisk channel on the node. The node must be keyed or have an active link.
- Check that `app_mixmonitor.so` is loaded: `asterisk -rx "module show like mixmonitor"`
- `install.sh` checks for this at install time (unloads any `noload =>` blacklist entry in `modules.conf` and loads the module live if Asterisk is already running) — re-run `sudo bash install.sh` if you're not sure it ran, or if the module truly isn't installed, reinstall/repair your Asterisk modules package.

**TX button doesn't appear on the Kiosk:**
- Only shows for logged-in sessions, and only when the browser considers the page a secure context (`https://`, not plain `http://<lan-ip>:5000`) and the server confirms TX is configured.
- Go to **Manager → TX Diagnostics** and click **Run Diagnostics** for a full end-to-end check (HTTPS, PJSIP endpoint, Apache, RTP/STUN, NAT) — see [Browser TX](Features#browser-tx-transmit) if it hasn't been set up yet.

**Announcements or Node ID audio won't upload:**
- Confirm `ffmpeg` is installed: `ffmpeg -version`
- Install if missing: `sudo apt install ffmpeg`

**Record button doesn't appear on the Status Board:**
- The account needs **Can record** checked in **Manager → User Management** — this isn't implied by any role, including the owner's own account.
- Confirm `ffmpeg` is installed (same requirement as Announcements/Node ID above).

**Stream Relay shows a target as disconnected:**
- Check **Manager → Stream Relay** for the current per-target status, and confirm the target node number, and Broadcastify/YouTube credentials, are entered correctly.
- The relay reconnects automatically on its own — including recovering a single target without touching the other one — so a brief disconnected state during a real network blip should resolve within about 15 seconds on its own.
- If it stays disconnected, check `journalctl -u HenWen -f` for `[STREAM-RELAY]` lines while it retries.

**Text-to-speech announcements fail with "piper: command not found" or similar:**
- An in-place upgrade needs its own pip step — a HenWen restart alone doesn't install new Python dependencies. Run `sudo -u asterisk venv/bin/pip install -r requirements.txt` from `/opt/HenWen`, then restart the service.
- Confirm it resolved correctly: `sudo -u asterisk /opt/HenWen/venv/bin/piper --help`
