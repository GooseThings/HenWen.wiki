# Status Board & Accounts

- [Using the Status Board](#using-the-status-board)
- [Multi-User Accounts](#multi-user-accounts)
- [Node Lockout](#node-lockout)

---

## Using the Status Board

The Status Board at `/status` (or **Status Board ↗** in the sidebar) is designed for TV or kiosk display. It requires no login to view.

Features: live node status, connected node list with a per-connection keyed-activity timeline, global activity feed, a weather bar with grayline (day/night terminator) and moon phase, and a network map with optional NEXRAD radar, APRS-IS station, and ISS pass-tracking overlays.

- **APRS** needs a licensed amateur's own callsign saved once under **Manager → Kiosk Settings** — the layer stays off until one is set, and `aprslib` (installed automatically) must be present.
- **ISS** and **Radar** need no setup — just toggle them on from the map.

On desktop, the whole panel layout (Node, Connected Nodes, Network Map, Latest Activity, Favorites) can be dragged into any arrangement, resized, collapsed, or hidden via the layout-edit toggle in the Node panel's toolbar — saved per browser. Mobile keeps a fixed stacked layout.

Owner, Superuser, and Admin accounts can connect/disconnect nodes directly from the Status Board. Kiosk (User) accounts see a login prompt and are limited to one active connection at a time; an individual User account can also be marked **Restrict disconnect** in User Management, letting it listen, TX, and make the first connection but never disconnect one.

The footer shows how many users are currently logged in across the app. The **Manager** link in the header opens the manager in a new tab, so the kiosk display keeps running undisturbed.

To set it up on a dedicated display, open `http://YOUR_NODE_IP:5000/status` in a browser and press F11 for fullscreen. Configure the map, themes, and pin duration under **Manager → Kiosk Settings**.

---

## Multi-User Accounts

Manage accounts under **Manager → User Management**.

| Role | Access |
|------|--------|
| **Owner** | Everything a Superuser has, plus **Node Lockout** — can lock a node to put the whole system read-only for every other role, itself exempt |
| **Superuser** | Full access including raw `rpt.conf` editor |
| **Admin** | Full access except raw editor |
| **User (Kiosk)** | Connect/disconnect nodes, listen, and TX; no settings. Can optionally be marked **Restrict disconnect** (below) |

Kiosk accounts can be given a **Favorites** list of pre-configured nodes to connect to quickly from the Status Board.

Any User account can also be checked **Restrict disconnect** in User Management — it can still listen, TX, and make the first connection when nothing else is connected, but it can never disconnect a node (the kiosk shows a locked disconnect button instead). This is enforced server-side, live against the account's current setting, not cached in the session.

Any account, including the owner's own, needs **Can record** checked in User Management before the Record button appears for it — see [Audio Recording](Features#audio-recording) in Features.

---

## Node Lockout

Under **Manager → Node Control → Node Lockout**, an Owner account can lock any locally-hosted node. While any node is locked, every other role — Admin and Superuser included — is limited to read-only access system-wide (viewing pages still works; anything that changes state, including kiosk connect/disconnect, is refused with a "Locked by the node owner" error) until an Owner unlocks it. The Status Board's Node card shows a **LOCKED** badge whenever the node is in this state.
