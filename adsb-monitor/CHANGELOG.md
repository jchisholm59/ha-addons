## 1.19.3
Clearer messages when something older is answering: the Local Airport tab says the server has no airport requests (instead of "None within 300 nm" / "No airport in OurAirports"), and a taken port is named in the log. [adsb-monitor v1.19.3](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.19.3).

## 1.19.2
The Local Airport tab's header says "records since" (OpenSky history included). [adsb-monitor v1.19.2](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.19.2).

## 1.19.1
Correct airline names and flight numbers on the Local Airport tab (from Virtual Radar Server's airline table: PAL Airlines, Air Canada Rouge, Provincial Airlines and many charter carriers were wrong or missing). [adsb-monitor v1.19.1](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.19.1).

## 1.19.0
With the OpenSky options set, the Local Airport tab also gets, each morning, the previous day's arrivals and departures your receiver missed (light aircraft low near the field, flights with no known route, any downtime); ones already logged are skipped. [adsb-monitor v1.19.0](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.19.0).

## 1.18.0
The **Local Airport** tab can start with months of history: set `opensky_client_id` / `opensky_client_secret` (a free OpenSky Network API client) and it fills in the `opensky_days` (90) days before the add-on started logging. [adsb-monitor v1.18.0](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.18.0).

## 1.17.0
New **Local Airport** tab: your airport's arrivals and departures as the receiver sees them, by hour / day / month / year, filterable by airline, flight, airport, type or registration, busiest first, and the regular **schedule** per airline worked out from the log. Change the airport on the tab. New option `tz` (the airport's time zone, also used for alert times). [adsb-monitor v1.17.0](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.17.0).

## 1.16.5
Routes come from adsb.im again (position-checked, more regional flights than adsbdb): the monitor batches them every 30 s with the contact User-Agent adsb.im now requires; new optional `routes_contact`. adsbdb fills the gaps. [adsb-monitor v1.16.5](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.16.5).

## 1.16.4
Routes show again: adsb.im's route API now refuses app use (HTTP 403), so routes now come from adsbdb.com, checked against each plane's position. [adsb-monitor v1.16.4](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.16.4).

## 1.16.3
The Listen panel now escapes the receiver URL and the channel names before putting them into its markup (HACS review). [adsb-monitor v1.16.3](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.16.3).

## 1.16.2
The Listen controls in the Cockpit view are now a row above the 3D view, so they no longer cover the altitude tape and the rest of the HUD. [adsb-monitor v1.16.2](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.16.2).

## 1.16.1
With `sdr_url` set but no channels, the Listen panel now shows how to add them (`sdr_channels`) instead of not appearing. [adsb-monitor v1.16.1](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.16.1).

## 1.16.0
New options **`sdr_url`** and **`sdr_channels`** set up the Listen panel without `card_options` JSON (channels as `Name:MHz;...`, e.g. `Tower:118.4;Ground:121.9;ATIS:121.0:noscan`). [adsb-monitor v1.16.0](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.16.0).

## 1.15.1
The Listen panel shows when Scan is waiting (pulsing Scan, outlined channel) versus playing; several browsers can listen at once. [adsb-monitor v1.15.1](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.15.1).

## 1.15.0
A Listen panel on the map and in the Cockpit: channel lights, Scan, Lock, squelch and ⊘ to skip a channel, with a Pi-SDR receiver (needs Pi-SDR from 2026-10-21). The map opens on satellite imagery. [adsb-monitor v1.15.0](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.15.0).

## 1.14.0
A squelch slider (with an open light) while listening in the Cockpit view. [adsb-monitor v1.14.0](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.14.0).

## 1.13.1
Closing the tab while listening in the Cockpit view works like Stop: the Pi-SDR is tuned back where it was. [adsb-monitor v1.13.1](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.13.1).

## 1.13.0
A **Listen** button in the Cockpit view plays the airband from a [Pi-SDR](https://github.com/jchisholm59/Pi-SDR) receiver on your network (Tower switches to Ground when the aircraft you follow lands). Set it up with `sdr` in `card_options`, e.g. `{"sdr": {"url": "http://192.168.1.30:8073", "channels": [{"name": "Tower", "freq": 118.4}]}}`. [adsb-monitor v1.13.0](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.13.0).

## 1.12.1
Addresses in the options work without `http://` (it's added for you; `https://` for an ntfy topic). [adsb-monitor v1.12.1](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.12.1).

## 1.12.0
CesiumJS (the Cockpit and Follow views) now comes with the add-on instead of from Cesium's CDN, so the 3D views no longer depend on cesium.com. [adsb-monitor v1.12.0](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.12.0).

## 1.11.5
Smoother climbs and descents in the Cockpit view: no more pitching every couple of seconds. [adsb-monitor v1.11.5](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.11.5).

## 1.11.4
Aircraft no longer bob up and down in the Cockpit and Follow views (altitude's 25 ft steps are smoothed). [adsb-monitor v1.11.4](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.11.4).

## 1.11.3
The Cockpit's 3D world appears sooner: coarse first, then sharp. [adsb-monitor v1.11.3](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.11.3).

## 1.11.2
The Cockpit's 3D world loads the ground to either side straight away, not only in the middle of the screen. [adsb-monitor v1.11.2](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.11.2).

## 1.11.1
The Cockpit tab says why Google's 3D tiles are unavailable (rate limit, usage allowance, asset, Allowed URLs, network) and retries them, carrying on over a plain globe meanwhile. [adsb-monitor v1.11.1](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.11.1).

## 1.11.0
Follow view, like Flightradar24's 3D view: the aircraft in 3D (Flightradar24's models for its type, fetched from jsDelivr the first time they're needed) with an orbit camera and Behind / Side / Front / Above / Auto angles; Smooth plays it 3 s behind live along its real path. [adsb-monitor v1.11.0](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.11.0).

## 1.10.0
Guest mode: with `admin_password` set, people you share the dashboard with can look but not change alerts or watched flights; `cesium_token` gives them the Cockpit view. [adsb-monitor v1.10.0](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.10.0).

## 1.9.0
No receiver needed: `source` can be `adsb.lol` or `adsb.fi` (aircraft around `lat`/`lon`). [adsb-monitor v1.9.0](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.9.0).

## 1.8.0
First release as an add-on: [adsb-monitor v1.8.0](https://github.com/jchisholm59/adsb-monitor/releases/tag/v1.8.0). See its release notes.
