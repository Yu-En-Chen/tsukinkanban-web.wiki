# Tsukin Kanban front end: self-hosting guide and backend API specification

[日本語](Home) | [繁體中文](自行架設說明) | English

This guide is for anyone who wants to run their own site with this front end.

This repository contains only the front end (a static website) and **no backend**. All live data comes from an API server, and the front end contains no keys. To get the site running, you need to:

1. Put this repository on any static host as a website (no build step is needed).
2. Prepare your own backend that implements the 12 endpoints in chapters 4–9 (some, such as the 2 for train arrival information, are optional; see section 1.4).
3. Replace the API URL hard-coded in the front end with your backend (chapter 2).
4. Replace the branding, such as the site name and contact details (chapter 2).

This guide is based on the front-end source code (reference version: `527b64e` on `main`). It describes the API format the front end needs. How the backend fetches and processes data internally (for example, how delay minutes are calculated from train positions) cannot be seen from the front end and is outside the scope of this guide.

**License**: the code is released under AGPL-3.0 ([LICENSE](https://github.com/Yu-En-Chen/tsukinkanban-web/blob/main/LICENSE)). If you modify it and publish your own site, you must release your modified source code under the same license. The name "通勤看板" (Tsukin Kanban) and its logo are not covered by the license and must be replaced with your own ([NOTICE.md](https://github.com/Yu-En-Chen/tsukinkanban-web/blob/main/NOTICE.md), in Japanese).

The app's interface text is in Japanese. Japanese strings that appear on screen are quoted as they are in this guide, with an explanation where needed.

---

## Contents

1. [Overall architecture](#1-overall-architecture)
2. [Switching to your own backend: what to change in the front end](#2-switching-to-your-own-backend-what-to-change-in-the-front-end)
3. [Route IDs and card rules](#3-route-ids-and-card-rules)
4. [Railways (two modes)](#4-railways-two-modes)
5. [Flights](#5-flights)
6. [Buses](#6-buses)
7. [Ferries (Tokai Kisen) and island bus linkage](#7-ferries-tokai-kisen-and-island-bus-linkage)
8. [History](#8-history)
9. [Data source status](#9-data-source-status)
10. [Browser storage](#10-browser-storage)
11. [Upstream data and licensing](#11-upstream-data-and-licensing)

---

## 1. Overall architecture

### 1.1 Front end

- Plain HTML / CSS / JavaScript (ES Modules): no framework, no external modules, no build step needed to run it.
- To run locally: run `python3 -m http.server 8000` in the repository root and open `http://localhost:8000`.
- The official site is hosted on Cloudflare Pages, which minifies the JS and CSS on deploy (`npm run build`). Any static host works.
- Users' cards and settings are stored only in the browser (IndexedDB, falling back to localStorage), and are never sent to the server.

| Path | Contents |
|---|---|
| `index.html` | The only page (app shell) |
| `manifest.json` | PWA settings |
| `js/script.js` | Main program: cards, lamps, search, railway status |
| `js/flights.js` | Flights |
| `js/buses.js`, `js/bus-timetable.js` | Buses, stop timetables |
| `js/ship.js` | Ferries |
| `js/trains.js` | Train arrival information (the 「遅れ｜到着」 switch on line rows) |
| `js/history-daemon.js`, `js/menu.js` | Fetching and displaying history |
| `js/data-sources.js` | Data source status (notices when a data feed ends) |
| `js/clock.js` | The sync clock in the top left, which also triggers the per-minute update |
| `data/db.js`, `data/dictionary-db.js` | Browser-side databases |
| `data/data.js` | The 5 default cards |
| `data/route-id-migration.js` | Route ID rename table |
| `data/line-prefs.js` | Export and import of per-line display settings (bus stops, train arrival view) |
| `data/about.js`, `terms.js`, `data-source.js`, `supporter.js` | Content of the information pages in the menu |

### 1.2 Endpoints the front end calls

All are `GET` requests without any authentication. The current host is `https://api.tsukinkanban.com`.

| Endpoint | Purpose | When it is called |
|---|---|---|
| `/api/dictionary` | Railway route dictionary | Once when the site opens |
| `/api/status` | Railway service status | On open, then once a minute, and when returning from the background |
| `/api/flights` | Flight list | 1.5 seconds after opening (no wait if the board has a flight card), then once a minute together with `/api/status` |
| `/api/bus/routes?q={keyword}` | Search bus route names | When the user searches 2 or more characters, 250 ms after they stop typing |
| `/api/bus/stop/{stop name}` | Arrival information for a stop | When searching; every 55 seconds while a stop panel is open |
| `/api/bus/route/{route name}` | Bus route details | When opening a route; every 55 seconds when a card contains a bus route |
| `/api/bus/timetable/{stop name}` | Full-day timetable for a stop | Once when the timetable page opens (not refetched for the same stop within 30 minutes) |
| `/api/ship/schedule?date=YYYY-MM-DD` | Ferry sailings and service status | When a card contains a ferry route, the ferry page is opened, or a search matches ferry keywords; today's data every 5 minutes |
| `/api/history/all` | Railway, flight and ferry history | Every 60 seconds |
| `/api/sources` | Data source status | Once when the site opens |
| `/api/train/station/{station name}?limit=4` | Train arrivals per station | While a line row is set to 「到着」 with stations picked; only while the card is open, every 60 seconds |
| `/api/train/line/{line ID}` | All stations of a line and train positions | Every 60 seconds while the all-stations view is open; when the station picker opens |

Bus and ferry requests are only sent when the user searches or a card contains them; they are not called otherwise. Train arrival information is only requested while the user has switched a line row to 「到着」 and that card is open (section 4.6).

### 1.3 Common conventions

- **Format**: all responses are UTF-8 JSON.
- **CORS**: the front end calls the API directly from its own domain, so the backend must return `Access-Control-Allow-Origin` (allowing your site's domain). Requests carry no custom headers, so there is no preflight.
- **Errors**: while the backend is still initializing, the bus, ferry and timetable endpoints return HTTP 200 with `{ "error": "message" }`, and the front end shows the message or retries later. For `/api/status`, see section 4.5.
- **Train arrival information**: for `/api/train/*`, any response with `error` is shown as 「準備中」 (being prepared) and retried later, whatever the HTTP status. These requests use `cache: 'no-store'`.
- **Time**: ISO 8601 with `+09:00`; fields ending in `*_text` are `HH:MM` strings ready for display. Dates on the stop timetable and ferry pages, and "next departure" calculations, always use Japan time, regardless of the device time zone.
- **Caching**: the front end uses `cache: 'no-store'` for `/api/status`, `/api/flights` and `/api/bus/*` (except timetables). The other endpoints use the browser default and can be cached by a CDN; `/api/history/all` deliberately has no parameters and currently relies on a 1-minute CDN cache.
- **Names are IDs**: bus route names, operator IDs, ferry route names and railway route IDs are stored in users' cards. If the backend renames them, cards users have already saved stop working (railways have a fallback, see section 3.3).

### 1.4 Which endpoints are required (by transport type)

Each transport type is independent: if you don't provide the endpoints for a type, only that type stops working, and the rest of the site works as usual. With just `/api/dictionary` and `/api/status`, the site runs in a "railways only" state.

"Required" in the tables below means: needed for that transport type to work at all.

Whatever keyword is searched, the front end calls both bus search endpoints (`/api/bus/routes`, `/api/bus/stop`). If they are not implemented, returning 404 does not affect other search results.

**Trains (railways)**

| Endpoint | Required? | Without it |
|---|---|---|
| `/api/status` | Required | All railway lines show 「通信エラー」 (communication error), with only the speech bubble lamp lit |
| `/api/dictionary` | Required | With no cache in the browser: line names show 「未知の路線」 (unknown line), railway lines can't be found by search, and there are no official site links. With a cache, nothing changes, but new or renamed lines are not picked up |
| `railway` in `/api/history/all` | Optional | Railway cards in 「通知・履歴」 (notifications and history) keep showing 「履歴データを同期中...」 (syncing history). Nothing else is affected |
| `/api/sources` | Optional | Notices and countdowns for ended data feeds are not shown |
| `train_support` in `/api/status` | Optional | Line rows show no 「遅れ｜到着」 switch, only per-direction delays (section 4.6) |
| `/api/train/station/{station name}` | Optional | Trains for the stations picked in 「到着」 can't be shown. Needed if you return `train_support` |
| `/api/train/line/{line ID}` | Optional | The all-stations view and station picker don't work. Needed if you return `train_support` |

**Flights**

| Endpoint | Required? | Without it |
|---|---|---|
| `/api/flights` | Required | With no cache in the browser: flights can't be found by search. Saved flight cards show 「最新情報を取得できません」 (can't get the latest information) and keep only the flight number, airline, departure/arrival and destination, without times, terminals or gates (section 5.5). If the last successful fetch was less than 5 minutes ago, they display as usual |
| `flight` in `/api/history/all` | Optional | Flight card history keeps showing 「履歴データを同期中...」 |
| `/api/sources` | Optional | The notice about the end of the general Narita/Haneda flight feed is not shown |

**Buses**

| Endpoint | Required? | Without it |
|---|---|---|
| `/api/bus/route/{route name}` | Required | Bus route cards and panels keep showing 「更新中...」 (updating) and 「バス情報を取得しています...」 (fetching bus information) |
| `/api/bus/routes?q={keyword}` | Required | Routes can't be searched by name. With `/api/bus/stop`, routes can still be reached from a stop |
| `/api/bus/stop/{stop name}` | Optional | Stops can't be searched and there is no stop overview. Route features are not affected |
| `/api/bus/timetable/{stop name}` | Optional | The timetable page can't be shown. The "arrival port → bus timetable" link on the ferry page also doesn't work |

Buses have no history.

**Ferries**

| Endpoint | Required? | Without it |
|---|---|---|
| `/api/ship/schedule?date=YYYY-MM-DD` | Required | Ferry route cards show 「取得中」 (fetching), the ferry page fails to load, and search only offers the 「東海汽船 運航情報」 (Tokai Kisen service information) entry, without individual routes |
| `ship` in `/api/history/all` | Optional | The 「運航履歴」 (sailing history) for each sailing is not shown |

Linking ferries with island buses also needs the bus endpoints (`/api/bus/timetable`, plus `ship_link` and `active_today` in bus results); see section 7.4.

The current backend also has `/api/ship/status` and `/api/history/ship/{key}`, which the front end does not use; you don't need to implement them.

**Features enabled by optional fields**

The endpoints themselves are required, but the following fields can be omitted. Chapters 4–7 describe each field in detail.

| Type | Field | With it | Without it |
|---|---|---|---|
| Trains | `delay_minutes`, `advanced_details` | Lamps judged by minutes, per-direction delays shown (mode B) | Lamps judged from the text only (mode A) |
| Trains | `train_count: 0` in `advanced_details` | Directions with no trains running show 「列車なし」 (no trains); when every direction has 0, the line shows 「列車なし」 (speech bubble) | Directions left out are not shown. If all are left out, it is treated as "no data" and the line stays normal |
| Trains | `train_support` | The 「遅れ｜到着」 switch is shown (section 4.6) | Not shown |
| Trains | Dictionary `kana`, `en` | Search by kana and English | Search by line name and operator name only |
| Trains | Dictionary `hex`, `url` | Preview cards use the line color; official site link | Preview cards are dark gray; no official site link |
| Trains | `_meta.server_time` | The sync clock shows server time | Shows device time |
| Flights | `terminal`, `gate` | Terminal and gate shown; Google Maps searches for the terminal | Shows `-`; Google Maps searches for the airport only |
| Flights | 2nd and later entries of `fid` | Search by codeshare flight numbers | Search by the operating flight number only |
| Flights | `note` | Remarks shown, speech bubble lit | Not shown |
| Flights | `stale` | Warning shown when the data is old | No warning |
| Buses | `eta` | Arrival predictions shown (「まもなく」 arriving, 「あとN分」 in N min) | Scheduled times shown |
| Buses | `buses_approaching[]` | Bus positions, bus numbers and delays shown | No buses shown; the card lights the speech bubble |
| Buses | Bus `delay_minutes` | Used as each bus's delay | The front end estimates it from `eta` and the scheduled time |
| Buses | `occupancy` | Crowding shown | Not shown |
| Buses | `realtime: false` | Treated as a timetable-only operator | Treated as an operator with live data |
| Buses | `note`, `active_today`, `ship_link` | Port-specific services judged; arrival port hints | Treated as regular services |
| Ferries | `status` | Service status badges and lamps | Times only; if no sailing has it, the card shows 「情報なし」 (no information) |
| Ferries | `status.ports`, `status.changes` | Arrival ports and port changes shown; arrival ports link to bus timetables | Not shown |
| Ferries | `stops[].skipped`, `status.skipped` | Skipped ports marked on partial cancellations | Not shown |
| Ferries | `history_key` | Sailing history can be shown | Not shown |

---

## 2. Switching to your own backend: what to change in the front end

### 2.1 API URL

`api.tsukinkanban.com` is the API for Tsukin Kanban only. When running your own site, replace every location below with your own backend instead of connecting to this server.

The API host is hard-coded in 11 places across 7 files. This command lists them all:

```bash
grep -rn "api.tsukinkanban.com" js data
```

| File | Constant or location | Endpoint |
|---|---|---|
| `js/script.js` | `DICTIONARY_API_URL` | `/api/dictionary` |
| `js/script.js` | `STATUS_API_URL` (2 places) | `/api/status` |
| `js/script.js`, `js/flights.js` | `FLIGHTS_API_URL` (1 place each) | `/api/flights` |
| `js/buses.js` | `BUS_API_BASE` | `/api/bus` (also used by `bus-timetable.js`) |
| `js/ship.js` | `SHIP_API_BASE` | `/api/ship` |
| `js/trains.js` | `TRAIN_API_BASE` | `/api/train` |
| `js/ship.js`, `js/history-daemon.js` | `HISTORY_ALL_URL`, written directly in `fetch` | `/api/history/all` |
| `js/data-sources.js` | `SOURCES_URL` | `/api/sources` |

There is one more in `data/history-engine.js`, but that file is not currently loaded anywhere.

### 2.2 Branding and contact details

| Item | Location |
|---|---|
| Site name 「通勤看板」 | `index.html` (`<title>`, `apple-mobile-web-app-title`), `manifest.json` |
| Logo | `img/logo.png` |
| Information pages (About, Terms, Data sources, Supporter) | `data/about.js`, `data/terms.js`, `data/data-source.js`, `data/supporter.js` |
| Contact email address | `data-eu` (account) and `data-ed` (domain) in `data/about.js` and `data/data-source.js`, combined into an address by `js/main-menu.js` |
| The author's GitHub, X and Ko-fi links | `data/about.js`, `data/supporter.js` |
| The 「使い方」 (how to use) and 「テーマ集」 (color themes) buttons on the 「表示設定」 (display settings) page | `MANUAL_URL` and `COLOR_THEMES_URL` in `js/display-settings.js` |
| The 5 default cards | `railwayData` in `data/data.js` |
| List of supported lines on the 「データ元」 (data sources) page | `data/data-source.js` (maintained by hand; match it to the lines your backend actually provides) |

The IDs of the 5 default cards in `data/data.js` (`tokyo`, `kanagawa`, `saitama`, `chiba`, `personal`) are used as fixed slots by the import feature (`FIXED_IDS` in `data/db.js`). If you change the IDs, change both.

**Be sure to replace the route IDs in the default cards with IDs that exist in your own dictionary.** The defaults are Tokyo route IDs; if you don't replace them, first-time visitors will see 「未知の路線」 (unknown line) for every line on the default cards.

The site name and logo are not covered by the code's license (see [NOTICE.md](https://github.com/Yu-En-Chen/tsukinkanban-web/blob/main/NOTICE.md)), so you must replace them with your own when you publish your site.

The 「使い方」 and 「テーマ集」 buttons on the 「表示設定」 page link to materials made for this site (which use the name Tsukin Kanban). Replace the links or remove the buttons as needed.

### 2.3 Data hard-coded in the front end (with locations)

Line numbers are as of `527b64e`. If the code has changed since, search for the names or text in the table.

The short version:

- **Railway line names, operator names, line colors and official sites are not hard-coded in the front end.** They all come from `/api/dictionary` and are cached in the browser. The only hard-coded parts are the route IDs of the default cards and the text list on the 「データ元」 page.
- **Bus operator names and official sites, and ferry route names, are not hard-coded either**; they come from their respective endpoints.
- **The only hard-coded official sites** are 8 airlines, Haneda and Narita airports, and Tokai Kisen.

**Trains (railways)**

| Item | Location | Notes |
|---|---|---|
| The 5 default cards (card name, color, route IDs) | `data/data.js:15-41` | IDs only; line names come from the dictionary |
| Route ID rename table (5 lines) | `data/route-id-migration.js:5-11` | See section 3.3 |
| List of supported lines on the 「データ元」 page (operator and line names as text) | `data/data-source.js:57-169` | Maintained by hand. Descriptive text only; does not affect functionality |
| 「未知の路線」 (unknown line) and 「不明」 (unknown) shown when a line is missing from the dictionary | `js/script.js:2981` | |
| 「更新中...」 (updating) shown before the status arrives | `js/script.js:2983-2986` | |
| 「通信エラー」 (communication error) and its explanation, shown when the server can't be reached | `js/script.js:2988-2995` | |
| Default status 「監視中」 (monitoring) used in search and preview | `js/script.js:2222`, `2419-2425` | |
| Lamp rules: 5-minute and 15-minute delay thresholds, keywords used for judging | `js/script.js:2999-3053` (cards), `2224-2262` (search), `2428-2469` (preview) | The same rules are written in 3 places; change them together |
| Color thresholds for per-direction delays | `js/script.js:645-652`, `2319-2324` | 2 places |
| Descriptions on cards (「すべての路線は平常通り運転しています。」 "all lines are running normally", etc.) | `js/script.js:3089-3112` | |
| End-of-feed notices (including operator names and dates), 30-day countdown | `js/data-sources.js:6-9`, `52` | See chapter 9 |
| Notes on the history page (「最新5件」 latest 5 entries, 「毎日03:00にリセット」 reset daily at 03:00) | `js/menu.js:489-491` | Match these to your backend's retention rules |
| 「列車なし」 (no trains) check and wording | `js/script.js:43-52` | See section 4.4 |
| Train arrival information: update interval (60 seconds), trains shown per direction (2), `train_support` values that show the switch, train type classes | `js/trains.js:12-26` | See section 4.6 |
| Train type colors (per `type_class`) | `.tc-*` in `css/train.css` | |
| Google Maps search keyword for stations (station name + 「駅」) | `js/trains.js:547` | |

**Flights**

| Item | Location | Notes |
|---|---|---|
| Airline official sites (ANA, JAL, Skymark, Peach, Jetstar, AIRDO, Solaseed, StarFlyer) | `js/header.js:514-530` | Matched against the `airline` text |
| Airport official sites (Haneda, Narita) | `js/header.js:546-550`, `js/script.js:1005-1008` | 2 places |
| Airline colors (the same 8 airlines) | `js/flights.js:589-608` | Other airlines use the default blue |
| Airport names (NRT, HND) | `js/flights.js:53-56` | |
| Japanese domestic airport codes (to decide 「NRT国内線」 NRT domestic and 「HND国際線」 HND international) | `js/flights.js:63` | |
| English status codes → Japanese | `js/flights.js:186-194`, `282-290` | 2 places (search results, cards) |
| English remarks → Japanese | `js/flights.js:22-40` | |
| Lamp and color thresholds (15, 20, 25, 30 minutes), status categories | `js/flights.js:199-256`, `308-369` | 2 places |
| Google Maps search keywords (羽田空港, 成田空港, ターミナル) | `js/script.js:914-938` | See section 5.4 |
| Text shown when a flight can't be found | `js/script.js:2904-2917` | |
| String used to detect "no history for arrivals" | `js/history-daemon.js:21` | Must match the remark text from the backend |

**Buses**

| Item | Location | Notes |
|---|---|---|
| Operator colors (`Toei`, `YokohamaMunicipal`, `SeibuBus`) | `js/buses.js:31-35` | Other operators use the default green |
| Update interval (55 seconds) | `js/buses.js:9-10` | |
| Delay thresholds | `js/buses.js:15-28` | See section 6.7 |
| Crowding keywords (満員 full, 混雑 crowded, 立席 standing, 空 empty) | `js/buses.js:1185-1188` | |
| Google Maps search keyword (stop name + 「 バス停」 bus stop) | `js/buses.js:1476` | |
| Search conditions (at least 2 characters, 250 ms wait, 60-second cache, 6 routes per operator) | `js/buses.js:793-848` | |
| Timetable timeout, retries, cache time and day-type labels | `js/bus-timetable.js:7-11` | |

Operator names and official sites come from `label` and `url` in the `/api/bus/*` responses.

**Ferries**

| Item | Location | Notes |
|---|---|---|
| Company name 「東海汽船」 (Tokai Kisen) | `js/ship.js:22` | |
| Tokai Kisen official site and service status page | `js/ship.js:13-14`, `js/header.js:558` | 2 places |
| Ferry route card color | `js/ship.js:23` | |
| Service status levels, their Japanese names and lamp mapping | `js/ship.js:17-20`, `218-224` | See section 7.2 |
| Islands with bus data (大島 Oshima → `OshimaBus`, 三宅島 Miyakejima → `MiyakeVill`) | `js/ship.js:28` | |
| Port name → stop name conversion | `js/ship.js:102-105` | See section 7.4 |
| Search keywords (company name, island names, port names) | `js/ship.js:884-885` | |
| Update interval (5 minutes), timeout (30 seconds) | `js/ship.js:11-12` | |

Ferry route names come from `routes[].route` in `/api/ship/schedule`.

**Common**

| Item | Location | Notes |
|---|---|---|
| API URL (11 places) | See section 2.1 | |
| Limits on cards and lines (5 shown, 5 hidden, 6 lines per card, card names up to 10 characters) | `js/add-panel.js:426`, `436`, `671`; `js/route-appender.js:77`; `js/personalization.js:778`, `1605`; `data/db.js:589-616` | |
| Fixed card IDs used by import | `data/db.js:633` | See section 2.2 |
| Timing of the per-minute update, sync clock color thresholds (1 minute, 5 minutes) | `js/clock.js:154-195` | |
| History update interval (60 seconds) | `js/history-daemon.js:182`, `215` | |
| Site name, logo, information pages, contact details, the author's links, and the 「使い方」 and 「テーマ集」 links | See section 2.2 | |
| Google Fonts (loaded only on non-Apple devices) | `index.html:18-42`, `js/script.js:95-114` | |

### 2.4 What the front end can still show when the server is down

The front end copes with a server outage through the browser cache, not by hard-coding data. The table below shows what actually happened when all API access was cut off.

| Item | First visit | Returning visitor (with cache) |
|---|---|---|
| Railway line and operator names | Shows 「未知の路線」 and 「不明」 | Shown normally |
| Railway status | 「通信エラー」 | 「通信エラー」 |
| Railway search | No lines found | Search works |
| Flights | Not found by search; cards show 「最新情報を取得できません」 | Shows only the flight number, airline, departure/arrival and destination, plus 「最新情報を取得できません」. Times, service status, terminals and gates are not shown (shown as usual if the last successful fetch was less than 5 minutes ago) |
| Ferries | 「取得中」 | If fetched earlier that day, the cached content is shown |
| Buses | 「更新中...」 | 「更新中...」 |
| Train arrival information | 「到着情報を取得できません」 (can't get arrival information) | 「到着情報を取得できません」 |
| Hard-coded official site links, Google Maps, information pages | Work | Work |
| Sync clock in the top left | Shows the device time when the page was opened; does not change color | Shows the time of the last sync; turns yellow after 1 minute and red after 5 minutes |

Notes:

- If the server happens to be down on someone's first visit, every line on the default cards shows 「未知の路線」. Avoiding this would require hard-coding the line names used by the default cards in the front end, which is not done at present.
- Buses have a local cache (`Tsukin_Cached_BusData`), but it is restored only after the first render, so it doesn't help while the server is down.
- Flight times, terminals and gates are shown only when they have been "confirmed with the server within 5 minutes"; otherwise they are hidden (section 5.5). `stale` is a different thing: it is a field from the backend meaning the server is responding but the upstream data is old.

---

## 3. Route IDs and card rules

### 3.1 The ID format decides the card type

The front end tells types apart only by the shape of the ID string, so your backend's IDs must follow the table below.

| Type | ID format | Example |
|---|---|---|
| Railway | Any string that **contains `.` or `:`** and does not start with `bus:` or `ship:` | `odpt.Railway:JR-East.Yamanote` |
| Bus | `bus:{operator ID}:{route name}` (route name in half-width characters) | `bus:Toei:都01` |
| Ferry route | `ship:{route name}` | `ship:東京～三宅島・御蔵島・八丈島航路` |
| Flight | Flight number, **must not contain `.` or `:`** | `JL123` |

If the first ID on a card contains neither `.` nor `:`, the whole card is treated as a flight card.

### 3.2 Card limits

- Up to 5 cards on screen, plus up to 5 hidden.
- Up to 6 lines per card. Railways, buses and ferry routes can be mixed on the same card.
- A flight card holds one flight only and can't be mixed with other types.
- The export format is an array: `[{ "name": "card name", "hex": "#009100", "routes": ["ID", …], "lineSettings": { "ID": { … } } }]`. When exporting colors only, it is `["#009100", …]`. On import, card names are limited to 40 characters.
- Only the cards shown on screen are exported (hidden cards are not included).
- `lineSettings` holds per-line display settings: for buses, the direction, preview stops and collapsed state; for trains, delays/arrivals, the stations to show arrivals for, the train type filter and the direction. Only lines with settings are included, and the field is left out when there are none. The older format without `lineSettings` can still be imported.

### 3.3 Renaming railway route IDs

`data/route-id-migration.js` contains an "old ID → new ID" table. Each time the front end reads the settings, it replaces old IDs in users' cards only once the new ID appears in `/api/dictionary` or `/api/status`. This lets the front end ship first and the backend switch IDs later. For your own site, you can empty this table.

### 3.4 The seven lamps

Each card has 7 lamps in the top right corner, stored in the code as an array of booleans:

| Index | Icon | Meaning |
|---|---|---|
| 0 | Earthquake | The message contains 「地震」 (earthquake) |
| 1 | Rain and wind | The message contains 「雨」 (rain) or 「台風」 (typhoon) |
| 2 | Snow | The message contains 「雪」 (snow) |
| 3 | × | Major delay, suspension, cancellation, error, no service today |
| 4 | △ | Delays, conditional sailing, etc. |
| 5 | 〇 | Normal |
| 6 | Speech bubble | Announcement, data being checked, actual status can't be confirmed, no trains running |

---

## 4. Railways (two modes)

Railways use two endpoints: the dictionary (which lines exist) and the status (how they are doing now).

### 4.1 `GET /api/dictionary`

```jsonc
{
  "version": "c8080d4ba3bc",
  "routes": {
    "odpt.Railway:JR-East.Yamanote": {
      "name": "山手線",
      "company": "JR東日本",
      "kana": "やまのてせん",
      "en": "Yamanote",
      "hex": "#9acd32",
      "url": "https://www.jreast.co.jp/"
    }
  }
}
```

| Field | Required | Description |
|---|---|---|
| `version` | Yes | Any string. The front end stores the dictionary in the browser and **downloads it again only when `version` differs from last time**. Always change the version when the content changes |
| `routes` | Yes | An object keyed by route ID |
| `name` | Yes | Line name. Search results are de-duplicated by line name, so **don't give different lines the same name** |
| `company` | Yes | Operator name |
| `kana`, `en` | No | Used only for search matching |
| `hex` | No | Line color, used on search preview cards; dark gray when absent |
| `url` | No | Operator's official site, shown in the external link menu at the top right of a card |

Search happens entirely in the front end: it matches `name`, `company`, `kana` and `en` (lowercased, with spaces and `-` removed).

### 4.2 `GET /api/status`

Keyed by route ID, plus a `_meta` entry.

```jsonc
{
  "_meta": { "server_time": "2026-10-21T10:00:00+09:00" },

  // Mode A: service information (text) only
  "odpt.Railway:TokyoMetro.Ginza": {
    "status_type": "取得済",
    "status_text": "平常運転",
    "message": "平常どおり運転しています",
    "delay_minutes": 0,
    "update_time": "10:00"
  },

  // Mode B: with delay minutes (calculated from train positions)
  "odpt.Railway:JR-East.Yamanote": {
    "status_type": "取得済",
    "status_text": "平常運転",
    "message": "平常どおり運転しています",
    "delay_minutes": 8,
    "update_time": "10:00",
    "train_support": "realtime",
    "advanced_details": [
      { "direction_name": "内回り", "max_delay": 8, "train_count": 3 },
      { "direction_name": "外回り", "max_delay": 0, "train_count": 0 }
    ]
  }
}
```

| Field | Required | Description |
|---|---|---|
| `_meta.server_time` | No | Shown on the sync clock in the top left. Device time is used when absent |
| `status_type` | Yes | Status type, see 4.4 |
| `status_text` | Yes | **Must be a string** (an empty string is fine). If omitted, the front end errors when the message is not a normal one |
| `message` | Yes | Description shown on the line's card, also used to judge the lamps (see 4.4) |
| `delay_minutes` | No | The line's current delay in minutes. Absent or 0 means there is no minute data |
| `update_time` | Yes | `HH:MM`. `--:--` or an empty string shows `--:--`; `----` or `本日公式発表なし` shows 「公式発表なし」 (no official announcement) |
| `advanced_details` | No | Per-direction delays, see 4.3 |
| `train_support` | No | Support for train arrival information, see 4.6 |
| `url` | No | Official site. Shown as a link when the status is 「提供終了」 (feed ended); the dictionary's `url` is used when absent |

### 4.3 The two modes

The front end doesn't distinguish operators; it only checks whether the fields have values:

| | Mode A: service information | Mode B: delay minutes |
|---|---|---|
| Data source | Service information published by the operator (text) | Delays calculated by the backend from train location data |
| Fields | `status_type`, `status_text`, `message` | Plus `delay_minutes`, `advanced_details` |
| Lamps based on | Keywords in the text | Minutes (take priority over the text) |
| Currently supported | All lines | JR East, Tobu Railway, Toei Subway, Yokohama Municipal Subway |

Each entry in `advanced_details` is one direction:

| Field | Description |
|---|---|
| `direction_name` | Direction name, shown as is. A form that makes the destination clear is recommended (e.g. 「大宮・上野・東京方面」, toward Omiya / Ueno / Tokyo) |
| `max_delay` | The largest delay in minutes in this direction. 5 or less shows 「平常」 (normal), 6–15 yellow, 16 or more red |
| `train_count` | Number of trains. When greater than 0, shown as 「(N列車)」 (N trains); when 0, shown as 「列車なし」 (no trains) instead of 「平常」 (normal) |

**List directions with no trains running too** (`train_count: 0`, `max_delay: 0`); the front end uses this to show 「列車なし」. When `advanced_details` is missing or an empty array, it is treated as "no data", not as "no trains" (to tell it apart from a failed fetch). Don't return this field for lines without train location data. Keep the order of the directions the same every time.

How directions are named and how through trains are classified (Shonan-Shinjuku Line, Ueno-Tokyo Line) is the backend's job; the front end only displays them.

### 4.4 How the front end decides the lamps

Each line is checked in the following order, stopping at the first match:

| Order | Condition | Result |
|---|---|---|
| 1 | `status_type` is `通信エラー` (communication error) | Speech bubble (no red lamp) |
| 2 | `status_type` contains 「エラー」 (error) | × |
| 3 | `status_type` is `非対応` (unsupported), `対象外` (not covered), `提供終了` (feed ended) or `更新中...` (updating), or `status_text` is `公式発表なし` (no official announcement) or `情報なし` (no information) | Speech bubble only, no green lamp |
| 4 | `delay_minutes` is greater than 0 | 5 or less 〇; 6–15 △; 16 or more × |
| 5 | The message is not a normal message, and `status_text` contains 「異常」 (abnormal), or `message` contains 「遅延」 (delay), or `status_type` contains 「見合わせ」 (suspended) or 「運転変更」 (service change) | △ |
| 6 | The message is a normal message, `advanced_details` has at least 1 entry, and every direction has `train_count: 0` (and `max_delay` of 5 or less) | Speech bubble only (no 〇). The badge shows 「列車なし」 and the description 「現在、運行中の列車はありません。」 (no trains are running right now) |
| 7 | Anything else | 〇 |

- **Normal message**: `message` contains any of 「ありません」 (none), 「平常」 (normal), 「正常」 (normal) or 「取得しています」 (fetching).
- **The speech bubble also lights when**: `message` has content but is not a normal message, or `status_type` or `message` contains 「お知らせ」 (notice).
- **Weather lamps**: `message` contains 「地震」 (earthquake), 「雨」 (rain), 「台風」 (typhoon) or 「雪」 (snow).

A card's lamps are the union of the lamps of all lines on the card. When every line on the card is 「列車なし」, the card description is 「現在、運行中の列車はありません。」; when mixed with lines running normally, it is 「一部の路線は現在、運行中の列車がありません。」 (some lines have no trains running right now).

### 4.5 Special states

| `status_type` | Meaning | Shown in the front end |
|---|---|---|
| `取得済` | Fetched normally | As in 4.4 |
| `通信エラー` | The backend couldn't reach the upstream source | Speech bubble |
| `対象外` | The upstream source doesn't provide data for this line | Speech bubble |
| `提供終了` | The data feed period has ended | Gray ℹ︎ badge, shows `message` and a link to `url`, hides `advanced_details` |

When `/api/status` itself has a problem:

| Situation | Front-end behavior |
|---|---|
| Can't connect when the site opens (non-2xx or network error) | All railway lines show 「通信エラー」 |
| Can't connect during a per-minute update | The current screen is kept |
| The response has a top-level `error` | That per-minute update is skipped |
| The response is `{}` (backend just started) | The sync clock is not updated; lines show 「更新中...」 (speech bubble) |
| A line is missing from the response | That line shows 「更新中...」 (speech bubble) |

The sync clock in the top left turns yellow 1 minute or more after the last successful sync, and red after 5 minutes or more.

### 4.6 Train arrival information (optional)

When a line in `/api/status` has `train_support`, the card row for that line shows a 「遅れ｜到着」 (delays | arrivals) switch at the bottom. If you don't return `train_support`, only the per-direction delays are shown, as before.

| View | Content | Endpoint used |
|---|---|---|
| 遅れ (delays, default) | Per-direction delays (section 4.3) | `/api/status` only |
| 到着 (arrivals) | Trains coming to the stations the user picked (up to 2): train type, destination, predicted arrival | `/api/train/station/{station name}` |
| 全駅を表示 (all stations) | Every station in each direction, trains running between stations or stopped at one, and each station's predicted arrival | `/api/train/line/{line ID}` |

- The first time the user switches to 「到着」 (no stations picked yet), the 「全駅を表示」 view opens first, with a 「駅を選ぶ」 (pick stations) prompt at the top. Once stations are picked, the view changes to show only those stations.
- Tapping a station name in the all-stations view opens a menu for Google Maps (searching for the station name + 「駅」).
- Requests are only sent while the card is open and set to 「到着」. Each URL is fetched at most once every 60 seconds. 「あとN分」 (in N min) is recalculated from `eta` every 15 seconds, so it keeps counting down between fetches.
- The view, the picked stations, the train type filter and the direction in the all-stations view are saved in the browser per line, and are included in the settings export (section 3.2, chapter 10).

**Values of `train_support`**

| Value | Switch | What 「到着」 shows |
|---|---|---|
| `realtime` | Shown | Predicted arrivals, delays, 「停車中」 (stopped at the station); trains that haven't left their first station yet show scheduled times |
| `timetable` | Not shown | Timetable-only lines are not treated as arrival information (scheduled times are not mixed into arrival predictions) |
| `positions` | Shown | No arrival predictions, so it opens the all-stations view straight away |
| `loading` | Shown | A 「準備中」 (being prepared) note |
| `none`, `ended`, unknown values, field missing | Not shown | － |

If a line that was set to 「到着」 changes to `timetable` or another value without the switch, it goes back to the 「遅れ」 view automatically.

**`GET /api/train/station/{station name}?limit=4`**

Called once for each picked station. When filtering by train type, it fetches with `limit=10` so that enough trains remain after filtering. The fields the front end uses:

```jsonc
{
  "loading": [],
  "results": [{
    "operator": "YokohamaMunicipal",
    "live": { "state": "ok" },
    "stations": [{
      "name": "新横浜",
      "railways": [{
        "id": "odpt.Railway:YokohamaMunicipal.Blue",
        "support": "realtime",
        "directions": [{
          "name": "上り",
          "title": "あざみ野方面",
          "trains": [{
            "type": "快速", "type_class": "rapid",
            "destination": "あざみ野",
            "scheduled_text": "11:50",
            "eta": "2026-11-18T11:50:00+09:00", "eta_text": "あと2分",
            "delay_minutes": 0, "realtime": true, "stopped": false,
            "position": { "from": "岸根公園", "to": "新横浜" }
          }]
        }]
      }]
    }]
  }]
}
```

| Field | Description |
|---|---|
| `stations[].name` | Station name. A station whose name matches exactly is used first; otherwise the first station that includes this line |
| `railways[].id` | The same line ID as in `/api/status`. Only this line's part is shown |
| `railways[].support` | For `timetable`, `none`, `ended` and `loading`, a note is shown instead of trains |
| `directions[].title` | Direction name (e.g. 「あざみ野方面」 toward Azamino). Falls back to `name` |
| `trains[]` | Sort by arrival time. The first 2 trains per direction are shown (when filtering, the first 2 after filtering) |
| `type`, `type_class` | The type name is shown as is; its color depends only on `type_class` (`local`, `rapid`, `express`, `limited_express`; anything else is `other`). Trains without a type are labeled 「列車」 (train) |
| `destination` | Shown as 「○○行」 (bound for ○○). When missing (loop lines and the like), `position` is used to show 「次は○○」 (next stop ○○, while running) or 「○○ 停車中」 (stopped at ○○, at another station) |
| `eta`, `eta_text` | Predicted arrival, shown on the right. Trains with `realtime: false` show `scheduled_text` instead |
| `stopped` | `true` means the train is stopped at this station; the right side shows 「停車中」 |
| `delay_minutes` | Shown as 「+N分」 when greater than 0. `null` means unknown |
| `live.state` | When `error`, a note says live information can't be retrieved |
| Top-level `loading` | When it includes the line's operator (the part after `odpt.Railway:` in the line ID) and there are no results, 「準備中」 is shown |

**`GET /api/train/line/{line ID}`**

Called while the all-stations view is open, and when the station picker opens (not refetched within 10 minutes). The `:` and `.` in the line ID are sent unencoded (e.g. `/api/train/line/odpt.Railway:Toei.Asakusa`).

```jsonc
{
  "loading": [],
  "results": [{
    "live": { "state": "ok" },
    "railways": [{
      "id": "odpt.Railway:YokohamaMunicipal.Blue",
      "support": "realtime",
      "directions": [{
        "title": "あざみ野方面",
        "stations": [{
          "name": "新横浜",
          "eta": "2026-11-18T11:50:00+09:00", "eta_text": "あと2分",
          "next_text": "11:50",
          "trains_approaching": [
            { "type": "快速", "type_class": "rapid", "destination": "あざみ野", "delay_minutes": 0, "stopped": false }
          ]
        }]
      }]
    }]
  }]
}
```

| Field | Description |
|---|---|
| `directions[]` | Become the direction buttons |
| `stations[]` | List them in running order. Also used for the station picker (stations from all directions, merged without duplicates) |
| `eta` / `eta_text`, `next_text` | Right side of each station: predicted arrival; otherwise 「次HH:MM」 (next HH:MM); otherwise 「--」 |
| `trains_approaching[]` | `stopped: false` means between the previous station and this one; `true` means stopped at this station. Both are shown as separate rows just above the station; stopped trains are labeled 「停車中」 |

**Common**

- When the top level has `error` (initializing), 「準備中」 is shown and the request is retried a little later, whatever the HTTP status.
- When the server can't be reached, 「到着情報を取得できません」 (can't get arrival information) is shown. Data fetched earlier stays on screen, and the 「到着情報 HH:MM 時点」 (arrivals as of HH:MM) line at the bottom gets a warning mark after 3 minutes.
- **Train type filter**: when the trains shown include 2 or more types, buttons for 「すべて」 (all) and each type appear.
- `occupancy`, `train_number`, `type_code`, `destination_id` and `stops_away` are not used at the moment. Unknown fields are ignored.

---

## 5. Flights

### 5.1 `GET /api/flights`

Returns an array with one entry per flight.

```jsonc
[
  {
    "fid": ["UO625", "CX5625"],
    "airline": "香港エクスプレス",
    "type": "Departure",
    "airport": "羽田（HND）",
    "location": "香港（HKG）",
    "scheduled": "06:35",
    "latest": "06:35",
    "status": "搭乗手続中",
    "terminal": "3",
    "gate": "105",
    "note": "",
    "system_updated": "05:48:06",
    "stale": false
  }
]
```

| Field | Required | Description |
|---|---|---|
| `fid` | Yes | **An array.** The first entry is the operating flight number; the rest are codeshare flight numbers. Users can find the flight by any of them |
| `airline` | Yes | Airline name, shown as is. The front end matches it to pick the color and official site |
| `type` | Yes | `Departure` or `Arrival` |
| `airport` | Yes | The Tokyo-side airport. `HND`, `NRT` or forms like `羽田（HND）` all work; the front end extracts the 3-letter code |
| `location` | Yes | The other airport, e.g. `札幌（CTS）`. The front end shows it as `CTS（札幌）` |
| `scheduled` | Yes | Scheduled time `HH:MM`; give `--:--` when unknown. **Must be a string** |
| `latest` | Yes | Latest time, same format. When it differs from `scheduled`, 「変更」 (changed) and the difference in minutes are shown |
| `status` | Yes | Status, see 5.2 |
| `terminal` | No | Terminal. Give `---` or an empty string when unknown |
| `gate` | No | Gate. Give `---` or an empty string when unknown |
| `note` | No | Remarks. When present, the speech bubble lights and the text is shown at the bottom of the card |
| `system_updated` | No | When this entry was updated, `HH:MM:SS`; the front end shows the first 5 characters |
| `stale` | No | `true` means the upstream source hasn't updated for a while (the current backend uses 15 minutes); the front end shows 「⚠ 情報が古い可能性があります」 (information may be out of date) |

Users save flights by flight number. Once a flight disappears from the list (finished, or the backend has no data), the card shows 「フライト情報が終了したか、取得できません」 (the flight has ended or its information can't be retrieved).

### 5.2 Values of `status`

The front end accepts English codes (converted to Japanese) or Japanese directly:

| English code | Shown as | | English code | Shown as |
|---|---|---|---|---|
| `Normal` | 通常 | | `NowBoarding` | 搭乗中 |
| `Delayed` | 遅延 | | `FinalCall` | 最終案内 |
| `Cancelled` | 欠航 | | `GateClosed` | 搭乗終了 |
| `EstimatedDeparture` | 出発予定 | | `GoToGate` | 搭乗口へ |
| `EstimatedArrival` | 到着予定 | | `LeftGate` | 滑行中 |
| `Estimated` | 変更予定 | | `InAir` | 飛行中 |
| `CheckIn` | 搭乗手続中 | | `Takeoff`, `Departed` | 出発済 |
| `NewArrival` | 新規到着 | | `Landed` / `Arrived` | 着陸済 / 到着済 |

Values not in the table are shown as is (in yellow).

Lamps are decided in this order:
1. 「欠航」 (cancelled) → ×.
2. 「出発済」 (departed), 「着陸済」 (landed), 「到着済」 (arrived), 「飛行中」 (in flight) → 〇.
3. `latest` is more than 15 minutes later or more than 20 minutes earlier than `scheduled` → △.
4. The status is 「遅延」 (delayed) and the time has not changed → △.
5. Anything else → 〇.

In addition, when `latest` and `scheduled` differ by more than 25 minutes but the status is still 「通常」, 「出発予定」 or 「到着予定」, the front end changes the displayed status to 「遅延」 (later) or 「変更予定」 (earlier).

### 5.3 Terminals and gates

- `terminal` and `gate` are shown as they are; the front end doesn't look anything up or infer anything.
- Only the Tokyo-side airport's data is shown: departures in the 「出発」 (departure) column, arrivals in the 「到着」 (arrival) column, with `-` on the other side.
- An empty string or `---` is shown as `-`.

### 5.4 Google Maps links

**These are keyword search URLs. The Google Maps API is not used, and no key is needed.**

```
https://www.google.com/maps/search/?api=1&query={keyword}
```

The keyword is put together in the front end:

| Condition | Keyword |
|---|---|
| `airport` is HND | `羽田空港` |
| `airport` is NRT | `成田空港` |
| `terminal` is present | ` {terminal}ターミナル` is appended (not added again if the value already contains 「ターミナル」), e.g. `羽田空港 3ターミナル` |
| Other airports | No link |

So give `terminal` values like "1", "2" or "3" so that Google Maps can find the right terminal.

Bus stops work the same way: the keyword is `{stop name} バス停`.

### 5.5 Data freshness: hide what can't be confirmed

Times, terminals and gates can change at any moment, so the front end shows them only when they have recently been confirmed with the server.

- The front end records the device time of the last successful `/api/flights` fetch (`Tsukin_Cached_Flights_At` in `localStorage`). A response that is not an array counts as a failure.
- Less than 5 minutes since then: shown as usual. The threshold is the same as when the sync clock turns red (`FLIGHT_FRESH_MS` in `js/flights.js`).
- More than 5 minutes: only the flight number, airline, departure/arrival and destination are shown. Times, service status, terminals, gates and remarks are hidden, only the speech bubble lamp lights, and Google Maps searches for the airport only. This applies to board cards, panels and search results alike.

| Situation | Text on the card |
|---|---|
| Just opened, still waiting for the server | 「最新情報を確認中...」 (checking the latest information) |
| Can't reach the server (unreachable on open, or failing continuously for more than 5 minutes while in use) | 「最新情報を取得できません」 (can't get the latest information) |

Once the connection is back, the next per-minute update returns everything to normal automatically.

This is separate from `stale`. `stale` is a field from the backend meaning the server is responding but the upstream data is old; in that case the front end still shows the content, with a warning.

---

## 6. Buses

### 6.1 Two kinds of operators

| | With live data | Timetable only |
|---|---|---|
| Currently supported | Toei Bus (`Toei`), Yokohama Municipal Bus (`YokohamaMunicipal`), Seibu Bus (`SeibuBus`) | Oshima Bus (`OshimaBus`), Miyake Village Bus (`MiyakeVill`) |
| How it's detected | No `realtime` field in the result | The result has `realtime: false` |
| Bus positions, arrival predictions | Yes | No |
| Timetable page | Yes | Yes |
| Card lamps | Based on bus delays | Services still to run today → speech bubble; no services today → × |

The operator ID becomes part of the card ID users save (`bus:Toei:都01`), so keep it fixed.

Route names may contain full-width characters (「都０１」, 「Ａ 大島公園ライン」). The front end converts them to half-width for display and saving, and uses the backend's original form when querying. Make your backend's lookups ignore the full-width/half-width difference.

### 6.2 `GET /api/bus/routes?q={keyword}`

Route name search. It returns names only and should be lightweight.

```jsonc
{
  "results": [
    { "operator": "Toei", "label": "都営バス", "routes": ["都０１", "都０１折返"] },
    { "operator": "OshimaBus", "label": "大島バス", "realtime": false, "routes": ["Ａ 大島公園ライン"] }
  ]
}
```

The front end shows up to 6 routes per operator. When the keyword matches an operator name (e.g. 「大島」), the current backend lists all of that operator's routes.

### 6.3 `GET /api/bus/route/{route name}`

```jsonc
{
  "query": "都０１",
  "results": [
    {
      "operator": "Toei",
      "label": "都営バス",
      "url": "https://www.kotsu.metro.tokyo.jp/bus/",
      "source": "リアルタイム",
      "patterns": [
        {
          "id": "…",
          "title": "都０１ 新橋駅前行",
          "bus_count": 4,
          "stops": [
            {
              "name": "渋谷駅前",
              "eta": "2026-10-21T10:06:00+09:00",
              "eta_text": "あと6分",
              "next": "2026-10-21T10:05:00+09:00",
              "next_text": "10:05",
              "prev": "2026-10-21T09:55:00+09:00",
              "buses_approaching": [
                { "number": "D329", "occupancy": "空席あり", "delay_minutes": 3 }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

Operator level:

| Field | Description |
|---|---|
| `operator`, `label`, `url` | Operator ID, display name, official site |
| `source` | Text describing the type of data. If it contains 「リアルタイム」 (real time), normal running lights the green lamp; otherwise only the speech bubble lights |
| `realtime` | `false` for timetable-only operators |
| `today`, `ship_link` | Timetable-only operators only; see 6.6 and chapter 7 |
| `patterns` | Array of service patterns (directions) |

`patterns[]`:

| Field | Description |
|---|---|
| `title` | **Format: "route name + space + direction".** The front end groups by the text before the first space as the route name (one query may return several routes, e.g. 東42 → 東42-1, 東42-2), and uses the text after the space as the direction label. For timetable-only operators, whose route names themselves contain spaces, the front end groups by `query` instead |
| `stops` | Array of stops in stopping order. Patterns with an empty array are ignored |
| `bus_count` | Number of buses in this direction. The search list uses it to show 「運行中 N台」 (N buses running); the count in the panel is based on the buses in `buses_approaching` |
| `note`, `active_today` | Timetable-only operators only; see 6.6 |

Patterns with exactly the same stops are merged into one by the front end.

`stops[]`:

| Field | Description |
|---|---|
| `name` | Stop name |
| `eta` | Predicted arrival time of the next bus (ISO). The front end uses it to compute 「まもなく」 (arriving), 「あとN分」 (in N min) and 「HH:MM頃」 (around HH:MM) live |
| `eta_text` | Text shown as is when there is no `eta` |
| `next`, `next_text` | **Scheduled** time of the next service (ISO and `HH:MM`) |
| `prev` | Scheduled time of the previous service (ISO), used to estimate delays |
| `scheduled` | Optional array of scheduled times (ISO), used to estimate delays |
| `buses_approaching` | Buses approaching this stop |

`buses_approaching[]`:

| Field | Description |
|---|---|
| `number` | License plate or bus number. The front end uses it to tell whether it's the same bus |
| `occupancy` | Crowding text, shown as is. Text containing 「満員」 (full), 「混雑」 (crowded), 「立席」 (standing) or 「空」 (empty) gets its own color |
| `delay_minutes` | This bus's delay in minutes (negative means early). Give `null` (not 0) if it can't be calculated |

### 6.4 `GET /api/bus/stop/{stop name}`

```jsonc
{
  "results": [
    {
      "operator": "Toei", "label": "都営バス", "url": "…", "source": "リアルタイム",
      "stops": [
        {
          "name": "渋谷駅前",
          "poles": [
            {
              "pole_no": "1",
              "routes": [
                {
                  "route": "都０１",
                  "destination": "新橋駅前行",
                  "buses": [
                    { "number": "D329", "occupancy": "空席あり", "eta_text": "あと6分", "stops_away": 3 }
                  ],
                  "departures": ["2026-10-21T10:05:00+09:00"],
                  "departures_text": ["10:05"]
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

| Field | Description |
|---|---|
| `stops[].name` | Stop name. Several stops can be returned for a partial match |
| `poles[].routes[]` | Routes serving this boarding point. The front end doesn't show boarding point numbers and merges the routes of all boarding points into one list |
| `route`, `destination` | Route name and destination |
| `buses[]` | Buses heading to this stop; the front end uses only the first. `eta_text` takes priority; otherwise `stops_away` (stops remaining; 0 shows 「まもなく」) is used |
| `departures`, `departures_text` | Upcoming scheduled departures (ISO and `HH:MM`), in matching order |
| `note`, `active_today` | Timetable-only operators only |

Display priority for each row: live arrival → bus position → next scheduled service → service ended.

### 6.5 `GET /api/bus/timetable/{stop name}`

Full-day timetable for a stop (weekday, Saturday, holiday).

```jsonc
{
  "query": "渋谷駅前",
  "today": "weekday",
  "results": [
    {
      "operator": "Toei", "label": "都営バス", "url": "…",
      "updated": { "data_date": "2026-10-02T03:00:00+09:00", "effective_from": "2026-10-01", "fetched_at": "2026-10-15T22:26:28+09:00" },
      "matched": 1,
      "stops": [
        {
          "name": "渋谷駅前",
          "poles": [
            {
              "pole_no": "1",
              "routes": [
                {
                  "route": "都０１",
                  "destination": "新橋駅前行",
                  "timetable": {
                    "weekday":  [ { "hour": 6, "minutes": ["05", "25"] }, { "hour": 24, "minutes": ["10"] } ],
                    "saturday": [ { "hour": 6, "minutes": ["05", "30"] } ],
                    "holiday":  []
                  },
                  "count": { "weekday": 3, "saturday": 2, "holiday": 0 }
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

| Field | Description |
|---|---|
| `today` | Today's day type: `weekday`, `saturday` or `holiday`. The front end opens this tab by default. Times before 4 a.m. count as the previous day |
| `results[].today` | Optional: the operator's own day type (with national holidays already applied); takes priority when present |
| `timetable.{day type}` | Sorted by hour. `minutes` are two-digit strings. An empty array means no services that day |
| `hour` | 4–27. 24 and above are late-night services; the front end shows 「24」, 「25」 as they are |
| `count` | Number of services per day type |
| `pole_no` | When present, shown as 「N番のりば」 (boarding point N) |
| `matched` | Number of matching stops. When it is greater than the number of `stops`, the front end shows 「候補が多すぎます」 (too many candidates) |
| `updated` | `effective_from` (revision date), `data_date`, `fetched_at`, `valid_to` (expiry), `expired`. When `expired: true`, a notice that the timetable has expired is shown |
| `note`, `active_today`, `ship_link` | Timetable-only operators only |

How the front end handles it:
- 60-second timeout (the first time a stop is queried, the current backend downloads the data on the spot).
- When an `error` is received, it retries automatically after 5 seconds.
- The "next service" is calculated by the front end in Japan time and recalculated every minute, without refetching the API.

### 6.6 Timetable-only operators

When the result has `realtime: false`, the front end behaves as follows:

| Item | Behavior |
|---|---|
| Arrival predictions, buses, delays | Not shown (`eta` and `buses_approaching` should be `null` and an empty array) |
| Time at each stop | Shows `next_text` (scheduled). Services already past, or belonging to tomorrow's operating day, are filtered out by the front end |
| Route card lamps | Services still to run today → speech bubble + 「時刻表のみ・次発 HH:MM」 (timetable only, next HH:MM); none → × + 「本日の運行はありません」 (no service today) |
| Stop cards | Show `departures_text`; past services are filtered out by the front end |
| `note` | Service note, shown as 「※錆ヶ浜港着岸時」 (when arriving at Sabigahama port) |
| `active_today` | See section 7.4 |

The "operating day" changes at 4 a.m. Japan time.

### 6.7 Operators with live data: delay rules

Delays are calculated in the front end, with the thresholds at the top of `js/buses.js`:

- Delay per bus: `delay_minutes` is used first; when it is `null`, it is estimated as the stop's `eta` minus the closest scheduled time (`scheduled`, `prev`, `next`).
- Estimates later than +30 minutes or earlier than −5 minutes are treated as matched to the wrong service and ignored. A `delay_minutes` earlier than −3 minutes is not shown either.
- Whole route: any bus 10 minutes or more late, or an average of 5 minutes or more across 2 or more buses → ×; any bus 6 minutes or more late, or an average of 4 minutes or more → △.
- No buses on the road: with a next scheduled service → speech bubble + 「運行中の車両なし」 (no buses running); without → 「本日の運行は終了しました」 (today's service has ended).

---

## 7. Ferries (Tokai Kisen) and island bus linkage

### 7.1 `GET /api/ship/schedule?date=YYYY-MM-DD`

Sailings and service status for all routes on a given day. This is the only ferry endpoint the front end uses.

```jsonc
{
  "date": "2026-10-16",
  "is_today": true,
  "updated": { "effective_from": "2026-10-01", "valid_to": "2026-12-31", "expired": false },
  "alerts_updated_at": "2026-10-16T11:30:33+09:00",
  "alerts_error": null,
  "routes": [
    {
      "route": "東京～三宅島・御蔵島・八丈島航路",
      "trips": [
        {
          "name": "2500便",
          "ship": "さるびあ丸",
          "departure": { "port": "八丈島", "text": "09:40" },
          "arrival":   { "port": "東京・竹芝", "text": "20:55" },
          "stops": [
            { "port": "八丈島", "skipped": false },
            { "port": "御蔵島", "skipped": true },
            { "port": "三宅島", "skipped": false },
            { "port": "東京・竹芝", "skipped": false }
          ],
          "status": {
            "level": "conditional",
            "label": "条件付き運航",
            "ports": { "三宅島": "錆ヶ浜（阿古）港", "八丈島": "底土港" },
            "changes": [ { "island": "三宅島", "from": "三池港", "to": "錆ヶ浜（阿古）港" } ],
            "messages": [ "(original service information text)" ],
            "skipped": [],
            "url": "https://www.tokaikisen.co.jp/schedule/"
          },
          "history_key": "20261016_76043f4b03"
        }
      ]
    }
  ]
}
```

| Field | Description |
|---|---|
| `date`, `is_today` | The date of this data; whether it is today in Japan time. Today's page is refetched every 5 minutes |
| `updated` | Timetable revision date and expiry; a notice is shown when `expired: true` |
| `alerts_updated_at` | When the service information was updated, shown as 「運航情報 11:30 更新」 (service information updated 11:30) |
| `alerts_error` | Message when fetching the service information failed. When it is not `null`, the list is shown as usual with a notice above it |
| `error` | Present only when there is no timetable for that day (the HTTP status can be 200 or 404). The front end shows the text and a link to the official site |
| `routes[].route` | Route name. **The ID users save is `ship:` plus this name**, so keep it fixed |
| `trips[]` | That day's sailings on this route, sorted by departure time |
| `name`, `ship` | Sailing number (can be `null`) and ship name |
| `departure`, `arrival` | `port` (port name) and `text` (`HH:MM`; written as `翌 15:40` when it crosses midnight) |
| `stops[]` | Ports of call. The front end uses only `port` and `skipped` (not calling today), shown struck through on partial cancellations |
| `status` | Service status. **`null` means there is no service information, which is not the same as cancelled** (all future dates are `null`); the front end shows no badge |
| `history_key` | History key for this sailing, matching `ship` in `/api/history/all` |

`status`:

| Field | Description |
|---|---|
| `level` | Level, see 7.2 |
| `label` | Badge text |
| `ports` | Today's arrival port on each island, `{ "island": "port" }`. The value is `未定` (undecided) when the port isn't decided |
| `changes` | Port changes, `[{ island, from, to }]`, shown as 「⚠ 三宅島：三池港 → 錆ヶ浜（阿古）港」 |
| `messages` | Original service information text (array of strings), shown collapsed |
| `skipped` | Sections or ports skipped on a partial cancellation, e.g. `["新島〜神津島"]`, shown as 「一部欠航（新島〜神津島間）」 (partially cancelled between Niijima and Kozushima) |
| `url` | URL of the official service information |

### 7.2 `level` and lamps

| `level` | Meaning | Badge color |
|---|---|---|
| `cancelled` | 欠航 (cancelled) | Red |
| `partial` | 一部欠航 (partially cancelled: part of the sailing's sections or ports skipped) | Yellow |
| `conditional` | 条件付き運航 (conditional sailing) | Yellow |
| `changed` | 出帆港変更 (departure port changed) | Yellow |
| `pending` | 就航判断待ち (decision on sailing pending) | Orange |
| `undecided` | 出帆港未定 (departure port undecided) | Gray |
| `normal` | 運航予定 (scheduled to sail) | Green |
| Any other value | Treated by the front end as 「運航情報あり」 (service information available), yellow, never treated as normal | Yellow |

A ferry route card's lamps are decided from the `level` of all of today's sailings, checked in this order:

| Condition | Lamps | Badge |
|---|---|---|
| No sailings on this route today | × | 運航なし (no service) |
| All sailings cancelled | × + speech bubble | 全便欠航 (all cancelled) |
| Some sailings cancelled | × + speech bubble | 欠航あり (cancellations) |
| Some partially cancelled | △ + speech bubble | 一部欠航 (partially cancelled) |
| Some conditional | △ + speech bubble | 条件付き (conditional) |
| Some with a changed departure port | △ + speech bubble | 出帆港変更 (departure port changed) |
| Some with an unrecognized level | △ + speech bubble | 運航情報あり (service information available) |
| Some with a pending decision | Speech bubble | 判断待ち (decision pending) |
| Some with an undecided departure port | Speech bubble | 出帆港未定 (port undecided) |
| `status` is `null` for every sailing | Speech bubble | 情報なし (no information) |
| All scheduled to sail | 〇 | 運航予定 (scheduled) |

### 7.3 What the front end works out itself

- **Departed / arrived**: the official notice still says 「運航予定」 (scheduled) after a ship has left. The front end compares the timetable's departure and arrival times with the current time, and shows sailings that have left as 「出航済み」 (departed) and those that have arrived as 「到着済み」 (arrived). This applies only to sailings that are certain to run (`normal`, `conditional`, `changed`, `partial`). It is not a live position.
- **Next departure**: the first of today's sailings whose departure time hasn't come yet and that isn't cancelled.
- **Search**: the route list comes from today's `/api/ship/schedule`, plus matching against hard-coded company and island name keywords.

### 7.4 Linking ferries with island buses: who does what

On Miyakejima, the port the ferry calls at changes from day to day, and some Miyake Village Bus services only run when the ferry calls at a particular port. **The backend decides which services run today; the front end only displays the result.**

| Task | Responsible |
|---|---|
| Deciding whether each port-specific service runs today (`active_today`) | Backend |
| The stop's upcoming departures (`departures`; an empty array for versions not running today) | Backend |
| Collecting today's sailings calling at the island and their ports (`ship_link`) | Backend |
| Deciding national holidays (`today`) | Backend |
| Showing the 「本日運行」 (running today) and 「本日運休」 (not running today) labels, and dimming services that don't run | Front end |
| Leaving services that don't run out of the lamps and the next departure | Front end |
| Filtering out scheduled services already past | Front end |
| Arrival port on the ferry page → that port's bus timetable | Front end |
| 「⛴ 本日の着岸港」 (today's arrival port) on a bus card → the ferry page | Front end |

#### Fields the backend needs to provide

In `patterns[]` of `/api/bus/route`, and in `routes[]` of `/api/bus/stop` and `/api/bus/timetable`:

| Field | Value | Shown in the front end |
|---|---|---|
| `note` | e.g. `錆ヶ浜港着岸時` (when arriving at Sabigahama port), `三池港着岸時の船連絡バス` (ferry connection bus when arriving at Miike port), `登校日のみ` (school days only) | 「※…」 next to the route name |
| `active_today` | `true` | 「本日運行」 (running today) label |
| | `false` | The whole group is dimmed and labeled 「本日運休（着岸港が異なるため）」 (not running today: different arrival port), with times shown as 「運休」 (not running) |
| | `null` | The port hasn't been announced yet; only `note` is shown |
| | Field absent | Regular service |

At the result level of island bus operators:

```jsonc
"ship_link": {
  "island": "三宅島",
  "date": "2026-10-16",
  "sailings": [
    { "name": "3500便", "ship": "さるびあ丸", "from": "東京・竹芝", "arrival_text": "05:00", "port": "錆ヶ浜（阿古）港" }
  ]
}
```

When `port` is `null`, the front end shows 「未発表」 (not announced). `date` is used to open the ferry page for the same day.

#### How the backend decides (recommended)

1. In the bus timetable, each port-specific version of a service carries its port (e.g. three versions with the same times for Miike port, Igaya port and Sabigahama port).
2. Get today's arrival port for the island from Tokai Kisen's service information (that is, `status.ports["三宅島"]` in `/api/ship/schedule`).
3. For each port-specific version: same port → `true`; port announced but different → `false`; port not announced yet → `null`.
4. For versions with `active_today: false`, give the stop's `departures` as an empty array.

#### Port name → stop name in the front end

On the ferry page, a bus icon next to the arrival port opens that port's bus timetable. The mapping is in `busStopFor` in `js/ship.js`:

- Only Oshima (`OshimaBus`) and Miyakejima (`MiyakeVill`) have this link.
- The stop name is the port name with the text in parentheses removed: `錆ヶ浜（阿古）港` → `錆ヶ浜港`.
- `/api/bus/timetable/{stop name}` is called with that stop name, and only that operator's results are shown.

So stop names in the bus data must match "the port name without the parentheses".

---

## 8. History

### 8.1 `GET /api/history/all`

Returns all history at once. The front end fetches it every 60 seconds and picks out the lines on the user's cards.

```jsonc
{
  "railway": {
    "odpt.Railway:JR-East.Yamanote": [
      { "status_text": "平常運転", "message": "平常運転", "update_time": "05:48", "delay_minutes": 2, "timestamp": 1792529352090 }
    ]
  },
  "flight": {
    "Departure_UO625": [
      { "fid": ["UO625", "CX5625"], "type": "Departure", "status": "搭乗手続中", "note": "", "system_updated": "05:48:06", "timestamp": 1792529352090 },
      { "fid": ["UO625", "CX5625"], "type": "Departure", "status": "搭乗中", "note": "【状況変更】", "system_updated": "05:53:16", "timestamp": 1792529654482 }
    ],
    "Arrival_BA007": [
      { "fid": ["BA007", "JL7082"], "type": "Arrival", "status": "遅延", "note": "到着便の履歴機能はサポートされていません。", "system_updated": "06:24:00", "timestamp": 1792531467770 }
    ]
  },
  "ship": {
    "20261016_76043f4b03": [
      {
        "timestamp": 1792110900000, "date": "2026-10-16",
        "name": "2000便", "ship": "さるびあ丸",
        "route": "東京・横浜～大島・利島・新島・式根島・神津島航路",
        "departure_text": "10:30", "arrival_time": "2026-10-16T19:00+09:00",
        "level": "normal", "label": "運航予定",
        "ports": { "大島": "岡田港" }, "changes": [],
        "tags": ["状況変更", "出帆港決定"]
      }
    ]
  }
}
```

Each array runs from oldest to newest. The current backend keeps up to 5 entries per item. Each flight entry is the flight object at that time (all the fields in section 5.1) plus `timestamp`; the example above shows only the fields the front end uses.

| Section | Key | Fields the front end uses |
|---|---|---|
| `railway` | Route ID | `status_text`, `message`, `update_time` |
| `flight` | `Departure_` or `Arrival_` plus the first flight number in `fid` | `fid`, `status`, `note`, `system_updated` |
| `ship` | The sailing's `history_key` | `timestamp`, `date`, `name`, `ship`, `route`, `departure_text`, `arrival_time`, `label`, `ports`, `changes`, `tags` |

### 8.2 Rules for each type

**Railways**: when `status_text` contains 「平常」 or 「通常」 (normal), the entry is shown on one line; otherwise `message` is shown as well.

**Flights**:
- The front end looks for the key in this order: a key built from the live flight's `type` and `fid[0]` → `Departure_{flight number}` → `Arrival_{flight number}` → a reverse lookup through the `fid` of every entry (so cards saved under a codeshare flight number are found too).
- When every entry's `note` contains 「履歴機能はサポートされていません」 (history is not supported), the front end treats the flight as having no history and shows 「到着便は履歴の対象外です」 (arrivals have no history). This is how the current backend responds for arrivals.
- History has been fetched but this flight isn't in it → 「この便の履歴はありません」 (no history for this flight).

**Ferries**:
- Whether a sailing has history depends only on whether `ship[history_key]` is a non-empty array, not on `status` (the official notice is taken down after departure, but the history remains).
- The ferry routes on a card are matched by comparing the `route` of the last entry for each key with the route name.
- Values of `tags`: `状況変更` (status changed), `出帆港決定` (departure port decided), `出帆港変更` (departure port changed), `案内変更` (notice changed). The front end uses them to decide the second line of text.

**Buses** have no history; the front end shows 「バス路線は履歴の対象外です」 (bus routes have no history).

---

## 9. Data source status

### 9.1 `GET /api/sources`

Used to show notices before and after a data feed period ends. Fetched once when the site opens; a failure doesn't affect anything else.

```jsonc
{
  "challenge_name": "公共交通オープンデータチャレンジ",
  "challenge_end": "2027-02-28",
  "sources": [
    { "id": "jr_info", "label": "JR東日本 運行情報", "challenge": true, "state": "ok" },
    { "id": "flights_nrt_hnd", "label": "成田・羽田", "challenge": true, "state": "ok" }
  ]
}
```

The front end uses only these:

| Field | Use |
|---|---|
| `sources[].challenge` and `state` | A notice is shown when a source has `challenge: true` and `state` is `ended` |
| `sources[].id` | `flights_nrt_hnd` ended → the flight notice; any other source ended → the railway notice |
| `challenge_end`, `challenge_name` | From 30 days before the end, a countdown is shown in 「通知・履歴」 (notifications and history) |

The notice text is hard-coded in `js/data-sources.js` and lists specific operator names. Change that text if your backend covers different data. If you don't need this feature, have the endpoint return `{ "sources": [] }`.

---

## 10. Browser storage

User data is never sent to the server.

**IndexedDB**

| Database | Contents |
|---|---|
| `TsukinKanbanDB` | Card settings: names, colors, line lists, display order |
| `TsukinKanban_SandboxDB` | A separate copy used by the screen for adding and managing cards (written back to the main database after editing) |
| `TsukinDictDB` | Railway route dictionary and its version |
| `TsukinSettingsDB` | Display settings |

When IndexedDB is unavailable (e.g. private browsing in some browsers), localStorage is used instead: `TsukinKanban_Preferences_Fallback`, `TsukinKanban_Sandbox_Fallback`, `Tsukin_Dict_Data_Fallback`, `Tsukin_Dict_Version_Fallback`.

**localStorage**

| Key | Contents |
|---|---|
| `Tsukin_Cached_Dict`, `Tsukin_Cached_Status`, `Tsukin_Cached_Flights` | The last dictionary, railway status and flights, so the next visit has something on screen immediately |
| `Tsukin_Cached_Flights_At` | Device time (ms) of the last successful flight fetch. After 5 minutes, flight cards hide times, terminals and gates (section 5.5) |
| `Tsukin_Cached_BusData` | Cache of bus route data |
| `Tsukin_Cached_ShipData`, `Tsukin_Cached_ShipData_Prev` | Today's and the previous day's sailings |
| `Tsukin_Bus_Prefs` | Per bus route: direction, preview stops (up to 2), collapsed state |
| `Tsukin_Train_Prefs` | Per railway line: delays/arrivals, stations to show arrivals for (up to 2), train type filter, direction in the all-stations view |
| `Tsukin_Bus_RouteNames` | Original spelling of bus route names (full-width) |
| `TsukinKanban_HiddenCards` | Hidden cards |
| `tsukin_lite_mode` | Lightweight display mode. Forced on for non-Apple devices |
| `tsukin_setting_*` | Display settings |
| `tsukin_last_time`, `tsukin_last_sync_device_time` | Sync clock |

The parts of `Tsukin_Bus_Prefs` and `Tsukin_Train_Prefs` that belong to the lines on each card are included in the settings export (section 3.2).

---

## 11. Upstream data and licensing

The front end never touches upstream data directly, but if you build your own backend you need to obtain the data yourself and follow each source's terms of use. The official site currently uses the following data (per the site's 「データ元」 page and the README):

| Data | Source | Notes |
|---|---|---|
| Railway service information, train locations, timetables (train arrival information) | Public Transportation Open Data Center (ODPT) | |
| Service information for JR East, Tobu, Seibu, Keikyu, Keio and Tokyu; train locations for JR East and Tobu; Narita and Haneda flights | Data provided only for the Open Data Challenge for Public Transportation 2026 | Scheduled to be available until the end of February 2027 |
| Toei, Yokohama Municipal and Seibu buses | ODPT | |
| Bureau of Transportation, Tokyo Metropolitan Government data (Toei Subway, Toden Arakawa Line, Nippori-Toneri Liner, Toei Bus) | Bureau of Transportation, Tokyo Metropolitan Government / ODPT | CC BY 4.0; the source must be credited |
| Tokai Kisen timetables and service information | Tokai Kisen | Timetables are GTFS |
| Oshima Bus timetables | Oshima Ryokaku Jidosha | GTFS |
| Miyake Village Bus timetables | Miyake Village / ODPT | CC BY 4.0; the source must be credited |

Points to note:

- To use ODPT data, you need to register for your own developer account and key with ODPT. Keep the key on the backend only.
- The source credits on the site (the 「データ元」 page, 「公共交通オープンデータセンターのデータを利用しています」 "this uses data from the Public Transportation Open Data Center" at the bottom of the timetable and ferry pages, and the CC BY 4.0 credits for the Bureau of Transportation, Tokyo Metropolitan Government and the Miyake Village Bus) are there to meet the data's terms of use. If you use other data, adjust them to your actual sources rather than simply deleting them.
- Always check each provider's latest terms of use; this guide does not replace them.
