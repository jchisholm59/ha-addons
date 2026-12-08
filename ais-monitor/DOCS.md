# AIS Monitor

Keeps one connection to [Open Waters AIS](https://openwaters.io/ais/) (a free AIS feed; no receiver needed) and gives you:

> **aisstream.io shuts down on 31 December 2026.** Get a free Open Waters token at
> [openwaters.io/ais/token](https://openwaters.io/ais/token/) (one click, no account), paste it into `ais_key` and
> restart the add-on. An `aisstream_key` keeps working until the shutdown.

- **Ships** in HA's sidebar: the vessels closest to places you choose, on a map, in a list and one at a time (classed as
  military, government, commercial, service, fishing or private), 43 historic wrecks with their stories, and a **3D
  bridge view** from any vessel.
- **Harbour alerts**: warships and cruise ships (optionally Coast Guard) **entering and leaving** a harbour, with a
  photo of the ship; **tide alerts** before high and/or low tide. By Home Assistant, ntfy and/or email.
- **Port** tab: a log of the port calls at your home port (arrival, berth, anchorage wait, time alongside, departure,
  previous and next port), its numbers by hour, day, month and year, and the regular services and cruise calendar
  worked out from it. The log starts when the add-on does (there's no free archive of past AIS positions).

## Configuration
| Option | |
|---|---|
| `ais_key` | Your Open Waters token (`ak1…`), from [openwaters.io/ais/token](https://openwaters.io/ais/token/). One token per running monitor. A personal token covers up to 400 square degrees (e.g. 20° × 20°) |
| `aisstream_key` | Older installs: an aisstream.io key, used until aisstream shuts down on 31 December 2026 when `ais_key` is empty |
| `locations` | Places to watch, `Name:lat,lon;Name:lat,lon`; the first is the default. You can add more later in the dashboard |
| `ha_webhook` | Webhook for phone alerts through HA, e.g. `http://homeassistant:8123/api/webhook/<your-id>` (see below) |
| `ntfy_url` | Or/also [ntfy](https://ntfy.sh): a topic URL with a long random name |
| `ntfy_token`, `dashboard_url` | Optional: a token for a protected ntfy server; the page an ntfy alert opens |
| `gmail_user`, `gmail_password`, `gmail_recipient` | Optional: email alerts through Gmail: your address, a Gmail [app password](https://myaccount.google.com/apppasswords) (not your account password) and who gets them (default: yourself). Pick which alerts are emailed under **Send by** on the Alerts tab |
| `location_radius_nm` | Optional: AIS is received for a box this size around each location (default 40) |
| `worldwide` | Optional: receive every vessel the feed has (~6.5 GB/day download, more memory). Needs a key without an area limit: with a personal Open Waters token the add-on uses your locations' areas instead |
| `area_lat`, `area_lon`, `area_radius_nm` | Optional wider area to receive as well |
| `alert_radius_nm`, `closest` | Optional: starting harbour circle (nm); how many closest vessels to list |
| `admin_password` | Optional: share the dashboard's port with guests who can look but not change anything; you sign in on the Alerts tab. The sidebar panel (through Home Assistant) is always signed in |
| `cesium_token` | Optional: a Cesium ion token (`assets:read`) for the Bridge view, for everyone using the dashboard, guests included |
| `worldtides_key` | Optional: a [WorldTides](https://www.worldtides.info) API key for the Tides tab's places outside Canada and the US (else the free Open-Meteo tide model) |
| `sdr_url`, `sdr_channels` | Optional: a **Listen** panel (marine VHF) from a [Pi-SDR](https://github.com/jchisholm59/Pi-SDR) receiver: its address (e.g. `192.168.1.30:8073`) and channels as `Name:MHz;...`, `:noscan` to leave one out of Scan, all within about 6 MHz, e.g. `Ch 16:156.8;Ch 12:156.6;WX 21B:161.65:noscan`. Blank: channels 16, 13, 12 and 14. Your browser plays the audio straight from the receiver, so it must be able to reach it: away from home, e.g. over Tailscale. A plain-http receiver only works when Home Assistant itself is opened over http |
| `home_port_name`, `home_port_lat`, `home_port_lon`, `home_port_radius_nm` | Optional: the Port tab's port (default: the first of `locations`) and its area in nm (default 6; Halifax 9) |
| `home_port_berths`, `home_port_anchorages` | Optional: `Name:lat,lon,metres;...`, a circle around each terminal or anchorage (Halifax's are built in) |
| `home_port_codes`, `home_port_cruisemapper` | Optional: the UN/LOCODEs ships use for the port in their AIS destination (e.g. `CAHAL`); CruiseMapper's port number for the cruise calendar (blank: looked up by name; `off`: none) |
| `card_options` | Optional card options as JSON, e.g. `{"title": "Harbour", "n": 30}` |

### Phone alerts through Home Assistant
Create an automation from [`ha-automation.yaml`](https://github.com/jchisholm59/ais-monitor/blob/main/ha-automation.yaml)
with a long random webhook ID, and set `ha_webhook` to `http://homeassistant:8123/api/webhook/<that id>`. Choose which
harbours and ship types alert in the dashboard's **Alerts** tab, and test it there.

## The 3D bridge view
Needs a free [Cesium ion](https://ion.cesium.com/tokens) token (scope `assets:read`), pasted into the Bridge tab once;
restrict its *Allowed URLs* to your Home Assistant address(es).

**Follow view** (button in the Bridge tab) shows the vessel itself in 3D: a realistic model for its AIS type (CC BY
4.0, see the monitor's CREDITS.md), stretched to its length and beam, with a wake when it's under way: drag to circle it, wheel or pinch to zoom, **View** for Behind, Side, Front, Above or Auto. **Smooth** (on by
default) shows it 20 s behind live along its real path between position reports.

## The Lovelace card, and other browsers
The sidebar panel needs nothing else. For the [card](https://github.com/jchisholm59/ais-monitor) on a dashboard, or to
open the page from another device, set a host port for `7110/tcp` under **Network**; the card's `monitor` is then
`http://<ha-address>:7110`.

## Data
Known vessels, locations, settings, the alert log, the port-call log and cached ship photos live in the add-on's storage: they survive
updates and are included in HA backups.
