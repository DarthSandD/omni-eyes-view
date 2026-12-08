# Omni Eyes View

<p align="center">
  <img src="images/omni-eyes-view-hero.webp" alt="Omni Eyes View banner">
</p>

**Omni Eyes View: a photorealistic Cesium world viewer.**

A photorealistic 3D globe in the browser, built on CesiumJS, with live public data layered on one Earth: flights, satellites, vessels, earthquakes, active fires, weather, public cameras, and world radio. It starts with no API keys, using Esri satellite imagery and keyless terrain. Add a free Cesium ion token for Google Photorealistic 3D cities, or a Google Maps key for the direct route.

Built on [God's Eye View](https://github.com/bilawalsidhu/gods-eye-view), the open source project by Bilawal Sidhu. MIT License; third-party data and 3D models keep their own licenses. See [LICENSE](LICENSE), [DATA_SOURCES.md](DATA_SOURCES.md), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

**Live demo:**

- GitHub Pages: https://darthsandd.github.io/omni-eyes-view/
- Cloudflare Pages: https://omnieyes.pages.dev/

## Run it locally

```bash
git clone https://github.com/DarthSandD/omni-eyes-view.git
cd omni-eyes-view
npm ci
npm run dev
```

Then open `http://localhost:4173` and pick a first-run mission. Node.js 24.x (24.14.0 or later) or 26.x; `npm run doctor` checks readiness. Docker works too (`docker compose up`, same port). One-click install via Pinokio is available from the upstream app listing.

No keys to start. Flights, military traffic, satellites, earthquakes, public cameras, radio, and launches are available without keys.

## What is live on the globe

Twenty layers and map sources. Eighteen have a keyless path. (Green: no key. Yellow: free key. Red: metered.)

- **Live flights** - 11,000+ aircraft plus route history (OpenSky, adsb.lol). Military traffic in amber, emergency broadcasts in red.
- **Satellites** - 838-object catalog with SGP4 propagation and orbit rings (CelesTrak).
- **Live vessels** - thousands of ships worldwide (AISStream, free key).
- **Earthquakes** - global seismic activity, last 24 hours (USGS).
- **Active fires** - NASA FIRMS detections plus WFIGS / NIFC perimeters.
- **Weather** - forecast wind (GFS / ECMWF), rain radar, satellite clouds, lightning, cyclone tracks (NOAA NHC / CPHC).
- **Public cameras** - about 4,000 public CCTV cameras projected into the 3D scene, with estimated coverage volumes.
- **Street level** - Mapillary, Google Street View, KartaView, Panoramax photos behind one panel.
- **World radio** - geolocated stations with an analog tuner; the globe flies to each broadcaster.
- **Transit, bikeshare, directions** - live vehicles, station availability, and street-following routes (OSRM, no key).
- **Space missions** - rolling 30-day launches with a scrubbed ascent replay, labeled reconstructed estimate.
- **Traffic** - simulated vehicles on real roads; a TomTom key adds live flow speeds and congestion colours.

Plus GNSS integrity, air quality (Canada only), mapped ALPR cameras, mapped installations, and bundled static infrastructure: datacenters (4,351), dams (704), submarine cables (712).

## The first five minutes

1. **Light up the sky.** Take the **Live Contacts** mission: thousands of live aircraft. Click one and the camera locks on, a trail draws behind it, and its live telemetry card comes up.
2. **Take the controls.** Hit **COCKPIT** on your tracked plane and ride it down, switching sensors mid-flight: NVG into Ironbow FLIR.

![Riding with a live aircraft in cockpit view while switching sensor modes](docs/media/06-cockpit-ar.gif)

3. **Drop into a busy airport.** Search one and descend to the taxiways with 3D aircraft on: grounded contacts, taxi trails, the whole apron working in real time.
4. **Look through a public camera.** Turn on **Cameras** over Austin, London, California, Finland, or Delaware. The feeds project into the 3D city; **VIEWSHED** draws each camera's estimated coverage volume.
5. **Track something in orbit.** Turn on **Satellites** and click the ISS: you ride along at orbital distance, orbit ring and all.
6. **Switch the optics.** Tap `1`-`7`: CRT, NVG, FLIR, and the whole live planet re-renders through a different sensor.

![Cycling a dense live globe through CRT, FLIR, and NVG in one continuous view](docs/media/01-style-sweep.gif)

7. **Talk to it** (needs an OpenAI key): *"Take me to LAX and select the nearest airborne aircraft."*
8. **Come home.** Hit **Reset Globe**, or just say *"zoom out to a globe view."*

Keyboard: `1`-`7` visual styles, `H` HUD, `D` detection, `C` cockpit, backtick frame rate, `Esc` out. Trackpad pinch zooms the globe.

## The cockpit

Real-time cockpit mode, built from live flight data: the camera rides your contact with real terrain holding underneath, all the way down. Sensor styles come along for the ride, and **Contacts** keeps the 250 km roster one click away, so you can jump plane to plane and fall straight into the next cockpit. A briefing strip carries nearby live signals, regional headlines, and real local weather, with an opt-in WX mode that renders volumetric clouds from actual observations.

## Talk to it

Click **GEV MIC**, grant the microphone, and just talk (OpenAI key required; Gemini is also supported). The agent pulls live scene context before answering: coordinates, street names, active layers, view scale. It directs the camera (*"Take me to Tokyo"*), draws real boundaries and routes on the world (*"Outline the state of Texas"*), answers analyst questions against the live layers (*"How many flights are over Texas right now?"*), and runs the whole console hands-free (*"Switch to night vision and turn on the flights layer"*). Your OpenAI key never touches the browser; the client only gets a short-lived session token. The app is also an MCP server, so Claude Desktop, Codex, or ChatGPT desktop can open the live globe in the conversation; see [docs/MCP_SETUP.md](docs/MCP_SETUP.md).

## Field missions

Once the basics click: ask the planet (a military track's last 24 hours resolved as stacked 3D loops), ride a final approach in the cockpit, night watch over your own city in NVG, a port call at Long Beach, Tokyo FM on the radio tuner, a fire line over California, a walking route you then fly, LAX to DFW measured by voice, a launch replay, the aircraft boneyard, and Three Gorges with the dams layer on.

## API keys

Use **POWER UP** in the app (bottom-right) to add keys. None is required to start. Keys land in the app's ignored env file or the repo-root `.env`, made owner-only before a secret is written. The server binds to localhost, and Provider Settings answers requests only from your machine.

| | Key | Why |
|---|---|---|
| Yellow | **Cesium ion** | Google Photorealistic 3D, world terrain, ion-hosted imagery. Free Community plan for eligible personal, non-commercial use; quotas apply |
| Red | **Google Maps** | Direct Google Photorealistic 3D, Google place search, Street View. Billing-enabled, metered |
| Red | **OpenAI** | Voice + AI HUD summary. ChatGPT OAuth is an explicit choice in Provider Settings |
| Yellow | **AISStream** | Live global ships. Free signup |
| Yellow | **NASA FIRMS** | Live active fires. Free |
| Yellow | **TomTom** | Live flow speeds and congestion colours for the traffic layer. Free tier |
| Yellow | **Mapillary** | Street Level coverage and photos. Free client token |

Extras: OpenSky (more flight-polling credits; anonymous works without) and Launch Library 2 (optional paid token for higher limits; public access needs no key).

### What it actually costs

Roughly, as of mid-2026; always check the provider pricing pages. Most layers cost $0 with no signup. The free-key tier costs $0 with a signup. Google 3D tiles are free through an eligible Cesium ion Community account within its quota, metered through a direct Google key (the first 1,000 Photorealistic 3D Tiles sessions each month are currently free, but billing must still be enabled, so restrict the key and set a budget alert). OpenAI voice sessions keep a live spend readout, a $2 warning, and a $5 hard cap.

## Indonesia CCTV

12 public cameras across Jakarta, Serang, Bandung, Semarang, and Surabaya. Honest status: only the Serang Walantaka HLS feed was verified live (19 Oct 2026). The other HLS URLs from September have rotated or gone dead, so those cameras show **STREAM DOWN** with a steady placeholder, never a faked frame, plus a clickable **WATCH LIVE** link to the public portal. Opening CCTV never autoplays; playback starts only when you activate a camera.

## Sharing an instance

By default nobody else can reach your server: it binds to localhost. To share on your LAN, opt in explicitly (`npm run dev -- --host 0.0.0.0 --port 4173`). A LAN-visible server brokers your configured API keys to anyone who can reach it, so configure provider quotas, usage limits, and billing alerts first; app-level throttles are not billing caps. Full threat model in [SECURITY.md](SECURITY.md).

## Responsible and open

Omni Eyes View runs on **public data, clear sources, and local-first execution.** No secrets, no private datasets, no mystery scraping. Anything involving a private key is brokered server-side.

**The line.** This project models **events, assets, infrastructure, and systems**: aircraft, vessels, satellites, fires, cameras, cities. It does not build features for named-person search, face recognition, or tracking individuals, and pull requests that cross that line won't be merged. People are not a query type here.

**Status:** an evolving open-source client for exploration and learning: a fast, hackable foundation, not a hardened production service. Released under the **[MIT License](LICENSE)**. Bundled and live datasets carry their own terms, see **[DATA_SOURCES.md](DATA_SOURCES.md)**. Security model: **[SECURITY.md](SECURITY.md)**. Want to contribute? **[CONTRIBUTING.md](CONTRIBUTING.md)**.

> [!IMPORTANT]
> God's Eye View is an exploratory visualization of public and third-party data. Data may be delayed, incomplete, modeled, inferred, or wrong. Do not use it for flight or maritime navigation, emergency response, medical or health decisions, investment decisions, or other safety-critical or operational purposes. Verify important information with authoritative sources.

## What is next

This repo is the baseline and it stays open. The layers here are the signals one person could find and fuse: add a city pack, a data source, a style, a voice tool. One heads-up from the inside: the present is the cheap part. The moment you try to go back in time, tiling, serving, and scrubbing what happened and what changed at any real resolution, the data gets expensive and the compute gets brutal. That is the long game.

▶️ [Watch the God's Eye View series](https://youtube.com/playlist?list=PL6qSg2I-7_koPbDnSMo0QeeHX_RknA2uv&si=nBGYMoHWQw41v93Q) · 📬 [Map the World](https://maptheworld.ai/) — the newsletter behind the project

**Omni Eyes View. No place left behind.**
