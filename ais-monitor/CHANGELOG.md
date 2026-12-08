## 1.24.0
3D views: ships are drawn where they really are. An AIS position is the GPS antenna's, often near the stern, and the hull used to be centred on it (a 177 m bulk carrier came out 66 m too far aft); now the hull is placed around the antenna's real spot from the ship's own reported dimensions. [ais-monitor v1.24.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.24.0).

## 1.23.2
3D views: tugs and LNG carriers no longer sit low in the water (every ship model was measured; these two joined the tanker in needing a lift). [ais-monitor v1.23.2](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.23.2).

## 1.23.1
3D Bridge and Follow views: tankers no longer sit awash (their model now has about 4 m of freeboard), and a ship at a berth no longer takes its water level from the quay, the cranes or the real ship in Google's 3D tiles (which put a container ship's bridge view up among the cranes). [ais-monitor v1.23.1](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.23.1).

## 1.23.0
**aisstream.io shuts down on 31 December 2026**, so the add-on now uses [Open Waters AIS](https://openwaters.io/ais/), which speaks the same format. Get a free token at [openwaters.io/ais/token](https://openwaters.io/ais/token/) (one click, no account), put it in the new **`ais_key`** option and restart. Your `aisstream_key` keeps working until the shutdown. A personal token covers up to 400 square degrees: plenty for a coast's harbours, but not `worldwide` (the add-on then uses your locations' areas and says so). [ais-monitor v1.23.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.23.0).

## 1.22.0
New **Port** tab: every port call at your home port is logged (arrived, berth and anchorage wait, time alongside, departed, previous and next port from the AIS destinations, the line where the ship's name tells it), with the numbers by hour, day, month and year, busiest-first tables, and a Schedule view: ships heading here by their AIS ETA, liner services (a line's calls on the same weekday), ships that keep coming back, and a cruise calendar beside CruiseMapper's published schedule. New optional `home_port_*` options. [ais-monitor v1.22.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.22.0).

## 1.21.2
The Listen panel now escapes the receiver URL and the channel names before putting them into its markup (HACS review). [ais-monitor v1.21.2](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.21.2).

## 1.21.1
The Listen controls in the Bridge view are now a row above the 3D view, so they no longer cover the compass, speed and the rest of the HUD. [ais-monitor v1.21.1](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.21.1).

## 1.21.0
Tides at harbour towns the tide model counts as land (e.g. Greenock): it now uses the nearest water within 15 km, and the Tides tab says so ("model point 7 km W of here"). [ais-monitor v1.21.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.21.0).

## 1.20.1
With `sdr_url` set but no channels, the Listen panel now shows how to add them (`sdr_channels`) instead of not appearing. [ais-monitor v1.20.1](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.20.1).

## 1.20.0
New options **`sdr_url`** and **`sdr_channels`** set up the Listen panel without `card_options` JSON (channels as `Name:MHz;...`, blank = marine Ch 16, 13, 12, 14). Big Class A ships are no longer stuck as "Class B", and in the Follow view a ship whose details haven't arrived yet is a cargo ship rather than a tug. [ais-monitor v1.20.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.20.0).

## 1.19.0
**Tide alerts** before high and/or low tide at the Tides tab's stations, and **email alerts** through Gmail (new options `gmail_user`, `gmail_password`, `gmail_recipient`). Ship and tide alerts each choose Home Assistant, ntfy and/or email under **Send by** on the Alerts tab. [ais-monitor v1.19.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.19.0).

## 1.18.1
The Listen panel shows when Scan is waiting (pulsing Scan, outlined channel) versus playing; several browsers can listen at once. [ais-monitor v1.18.1](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.18.1).

## 1.18.0
A Listen panel on the map and in the Bridge: channel lights, Scan, Lock, squelch and ⊘ to skip a channel (the marine weather broadcast), with a Pi-SDR receiver (needs Pi-SDR from 2026-10-21). [ais-monitor v1.18.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.18.0).

## 1.17.0
Listen can switch to a harbour's traffic channel when the vessel you follow sails in (a channel `area` in `card_options`). [ais-monitor v1.17.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.17.0).

## 1.16.0
A squelch slider (with an open light) while listening in the Bridge view. [ais-monitor v1.16.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.16.0).

## 1.15.2
Closing the tab while listening in the Bridge view works like Stop: the Pi-SDR is tuned back where it was. [ais-monitor v1.15.2](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.15.2).

## 1.15.1
The map opens on satellite imagery (the satellite button still switches to the gray map). [ais-monitor v1.15.1](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.15.1).

## 1.15.0
A **Listen** button in the Bridge view plays marine VHF from a [Pi-SDR](https://github.com/jchisholm59/Pi-SDR) receiver on your network. Set it up with `sdr` in `card_options`, e.g. `{"sdr": {"url": "http://192.168.1.30:8073", "channels": [{"name": "Ch 16", "freq": 156.8}]}}`. [ais-monitor v1.15.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.15.0).

## 1.14.1
Addresses in the options work without `http://` (it's added for you; `https://` for an ntfy topic). [ais-monitor v1.14.1](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.14.1).

## 1.14.0
CesiumJS (the Bridge and Follow views) now comes with the add-on instead of from Cesium's CDN, so the 3D views no longer depend on cesium.com. [ais-monitor v1.14.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.14.0).

## 1.13.1
The Vessel tab shows the ship's whole photo, scaled to fit, instead of a cropped strip. [ais-monitor v1.13.1](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.13.1).

## 1.13.0
Ship photos: the Vessel tab shows the selected ship's photo (photographer and licence underneath, tap for full size) and the Bridge and Follow views show it framed bottom left (tap to enlarge, **Photo** button to hide). Photos are now also found in Wikimedia Commons' "IMO <number>" categories, so more ships (and alerts) have one. [ais-monitor v1.13.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.13.0).

## 1.12.2
The AIS feed no longer stops for good when aisstream refuses a reconnect ("AIS feed problem" until the add-on was restarted): a connect attempt that hasn't opened within 2 minutes is retried. [ais-monitor v1.12.2](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.12.2).

## 1.12.1
*Manage locations* place search falls back to OpenStreetMap's Nominatim when Photon doesn't answer, instead of "Place search unavailable". [ais-monitor v1.12.1](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.12.1).

## 1.12.0
**Watched ships**: tap Watch on a ship's Vessel tab and it alerts whenever it arrives at or leaves a watched harbour, whatever its type. [ais-monitor v1.12.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.12.0).

## 1.11.0
Leaving alerts can have their own, smaller **departure circle** (Alerts tab), so a departure alerts as the ship pulls away from its berth rather than once it's out of the harbour circle (suggested in #2). [ais-monitor v1.11.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.11.0).

## 1.10.2
The Tides tab's moon is tilted as it really is in each place's sky. [ais-monitor v1.10.2](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.10.2).

## 1.10.1
Tides tab polish (icons, chart labels). [ais-monitor v1.10.1](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.10.1).

## 1.10.0
A Tides tab: tides at your locations (Canadian and US stations, a tide model anywhere else), following the location picker. Optional `worldtides_key` for WorldTides. [ais-monitor v1.10.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.10.0).

## 1.9.3
Steadier vessel in the Bridge and Follow views: it eases onto the water height instead of snapping to each reading. [ais-monitor v1.9.3](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.9.3).

## 1.9.2
The Bridge view's 3D world appears sooner: coarse first, then sharp. [ais-monitor v1.9.2](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.9.2).

## 1.9.1
The Bridge view loads the shore to either side without switching to Follow view first. [ais-monitor v1.9.1](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.9.1).

## 1.9.0
CruiseMapper links for cruise ships in the Vessel tab (suggested in #2). [ais-monitor v1.9.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.9.0).

## 1.8.2
Locations edited in the card are saved in the add-on's storage and survive restarts (#2). [ais-monitor v1.8.2](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.8.2).

## 1.8.1
Follow view: swapped AIS dimensions corrected (beam reported longer than length), and pleasure craft under 10 m drawn as a runabout. [ais-monitor v1.8.1](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.8.1).

## 1.8.0
Realistic 3D ships (CC BY 4.0 models, stretched to each vessel's AIS length and beam) and wakes in the Follow view; the Bridge tab says why Google's 3D tiles are unavailable and retries them. [ais-monitor v1.8.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.8.0).

## 1.7.0
Follow view: the vessel in 3D, built to scale from its AIS type, length and beam, with an orbit camera and Behind / Side / Front / Above / Auto angles; Smooth plays it 20 s behind live along its real path. [ais-monitor v1.7.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.7.0).

## 1.6.0
Guest mode: with `admin_password` set, people you share the dashboard with can look but not change alerts or saved locations; `cesium_token` gives them the Bridge view. [ais-monitor v1.6.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.6.0).

## 1.5.0
First release as an add-on: [ais-monitor v1.5.0](https://github.com/jchisholm59/ais-monitor/releases/tag/v1.5.0). See its release notes.
