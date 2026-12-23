# Root Hour

> A cinematic, browser-native deduction mystery for one phone or an entire table.

**Root Hour** is a complete Clue-style investigation wrapped in a dark 1987 downtown exchange. It is served as a single HTML file, includes its own artwork and game data, saves cases locally, and can connect nearby phones with WebRTC data channels—no app store, account, backend, or build step.

The default case begins in a cable-and-mainframe exchange during a November night: a vault has been opened from the inside, the night operator is missing, and someone at the table knows more than they are saying.

<div align="center">

**[Open `RootHour.html`](./RootHour.html)** · **[How to play](#how-to-play)** · **[Run locally](#run-it-locally)** · **[Multiplayer](#play-across-phones)** · **[Game design](#under-the-board)**

</div>

---

## Why it is different

- **Single-file distribution** — the HTML, CSS, JavaScript, portrait art, room art, and default lore are all in `RootHour.html`.
- **Three ways to play** — solo against rivals, pass-and-play on one phone, or a host-led table across several phones.
- **Private deduction** — cards, hidden evidence, suggestions, and disproving cards are separated for each seat.
- **Procedural table layouts** — rooms are shuffled into generated 24×24 floor plans, with one-floor and multi-floor scenarios.
- **A complete investigation loop** — dice, movement, secret passages, suggestions, private card reveals, accusations, elimination, and end-of-case reveal.
- **Persistent local saves** — the active local case resumes through `localStorage`.
- **Built for touch** — responsive mobile UI, safe-area support, directional controls, board zoom/panning, and a compact pass-the-phone interface.
- **No framework, package manager, or network service required** to run the default local game.

---

## Play modes

| Mode | Best for | How it works |
| --- | --- | --- |
| **This phone** | Solo or a local group | Add up to six people on one device, configure AI rivals, and pass the phone during turns. |
| **Host a party** | Starting a shared table | Choose the scenario and create an invite for each joining phone. |
| **Join a party** | Devices at the host's table | Paste the host invite, generate an answer, and send it back to the host. |

The Night Shift scenario supports 1–6 phone seats, one floor, and up to 6 players. The Whole Building scenario supports up to 3 floors, up to 4 people per phone, up to 16 players, and up to 4 devices.

---

## How to play

1. Choose **Play on this phone**, **Host a party**, or **Join a party**.
2. Enter a name and choose a character.
3. Select **Night Shift** or **Whole Building**.
4. Add local seats or AI rivals.
5. Roll both dice to determine movement.
6. Move through hallways and enter rooms.
7. Make a suggestion with a person and a tool in the room you entered.
8. The next player who can disprove one of those cards reveals a card privately.
9. Record what you learn in the **Notepad**.
10. Accuse when you are certain. A wrong accusation eliminates you from winning and leaves you able to show cards.

### Turn controls

| Control | Purpose |
| --- | --- |
| **?** | Open the rulebook |
| **✎** | Open the deduction notepad |
| **≡** | Review the chronological case log |
| **Follow** | Keep the camera on the active player |
| **Floor buttons** | Inspect a specific floor |
| **People on this phone** | Switch between local seats |
| **Peeking card** | Reveal or conceal your local hand |
| **+ / Fit** | Zoom and recenter the board |
| **Arrow buttons** | Move by one-direction movement on a phone |

---

## Play across phones

Root Hour uses peer-to-peer WebRTC data channels for live multiplayer. The host creates a short-lived invite and answer exchange; no game server or multiplayer account is involved.

### Host

1. Open `RootHour.html` on the host phone.
2. Choose **Host a party**.
3. Select the scenario and local seats.
4. Open the lobby.
5. Tap **Invite another phone**.
6. Share the generated `AH1`/`AH0` invite with the guest.
7. Paste the guest's answer into **Paste their answer**.
8. Repeat for each additional phone.
9. Tap **Seal the case** to deal the table.

### Guest

1. Open the same `RootHour.html` file on the guest phone.
2. Choose **Join a party**.
3. Paste the host's invite.
4. Tap **Make my answer**.
5. Send the generated answer back to the host.

The lobby is intended for devices on the same Wi-Fi network or for a phone hotspot. Browsers cannot use Bluetooth for this connection.

### Connection details

- STUN servers help peers discover usable network paths.
- Offer and answer payloads are Base64 and may use compression.
- A payload beginning with `AH1.` uses Deflate compression; `AH0.` is uncompressed.
- Game actions are validated by the host before the public match state is published.
- Private hands and private disproving-card messages are addressed to their recipient seats.

Browser networking policies, firewalls, VPNs, and mobile carriers can prevent a direct WebRTC connection. A modern browser and a reachable local network provide the best results.

---

## Run it locally

### Fastest

Open [`RootHour.html`](./RootHour.html) directly in a modern browser.

### Recommended local server

```bash
cd Root-Hour
python3 -m http.server 8080
```

Visit `http://localhost:8080/RootHour.html`.

You can also use any static server, for example:

```bash
npx serve .
```

No installation or build step is needed; the HTML is ready to serve as-is.

---

## Browser support

The project uses modern browser features, including:

- `localStorage`
- Pointer Events and touch-oriented CSS
- CSS `dvh`, container units, and `color-mix()`
- WebRTC, RTC data channels, STUN, Clipboard/Share APIs
- `CompressionStream`/`DecompressionStream` when available

Recent Chrome, Edge, Firefox, and Safari releases should provide the core experience. WebRTC and clipboard behavior may differ on mobile browsers, especially when the file is opened directly instead of through HTTPS or a local server.

For the most consistent multiplayer result, serve the file over a local network or use a static HTTPS host.

---

## Under the board

The file is organized as a small engine inside a self-contained presentation layer.

### Engine

- `Hearth` owns board generation, turn rules, card dealing, movement, suggestions, accusations, AI turns, public-state filtering, and lore parsing.
- `createMatch()` builds the case, shuffles the solution and evidence, deals hands, assigns starting positions, and assigns every seat.
- `apply()` processes turn actions and produces public match changes plus private “privy” reveals.
- `toPublic()` exposes only information that should be visible to spectators.
- `aiAction()` gives AI rivals movement, suggestion, and end-turn behavior.

### Presentation

- A responsive title, setup, lobby, and table shell uses plain DOM APIs.
- The board is rendered with CSS-positioned room plates, hallways, stairs, player tokens, and reachable spaces.
- Art is embedded as Base64 data, while fallback colors and silhouettes keep every card usable.
- The local notepad combines manual marks with coach-filled information derived from cards, private reveals, and public denials.

### Persistence and privacy

- **Local cases** are stored under `ashen-phone-save`.
- **The player's name** is stored under `ashen-phone-name`.
- Multiplayer data travels directly between peers.
- The app does not require an account and does not send match state to an application backend.
- STUN servers may receive network metadata as part of WebRTC connection setup.

---

## Lore and scenario data

The default 1987 setting is embedded near the engine:

- 21 suspects
- 12 tools/weapons
- 15 rooms
- 2 stories/scenarios
- One-floor and three-floor layouts

The code includes an ABI 1 lore parser and serializer for `[META]`, `[CHARACTER]`, `[WEAPON]`, `[ROOM]`, `[STORY]`, and `[HOUSE]` blocks. It preserves unknown blocks and extra fields, and falls back to default values for missing story or card fields.

To customize a fork:

1. Back up `RootHour.html`.
2. Locate `DEFAULT_LORE` and `SLOT_GEO`.
3. Edit names, epithets, blurbs, palette values, and scenario limits.
4. Add or replace embedded art in the `ART` map if desired.
5. Increase the floor/room plan data only when you understand the board geometry.

Keep IDs stable when adding content. Card IDs are used across dealing, movement, save state, hand ownership, lore serialization, and multiplayer synchronization.

---

## Project structure

```text
Root-Hour/
├── RootHour.html   # Complete app: data, engine, UI, styles, and embedded art
└── README.md       # Project overview and usage guide
```

There is intentionally no build directory and no dependency manifest. Deploying the project means publishing or copying `RootHour.html`.

---

## For contributors

The code is intentionally monolithic so the game can be downloaded, opened, copied to a phone, or shared between devices as one file.

Before submitting a change:

1. Preserve offline operation and embedded-art behavior.
2. Test the title, setup, local deal, resume, pass-and-play, host, guest, and end-game flows.
3. Test both scenarios and at least one four-plus-person table.
4. Exercise mobile portrait and desktop layouts.
5. Verify private hands and accusations remain hidden from spectators.
6. Preserve unknown lore blocks and parser fallbacks.

### Useful review checklist

- Use one browser console for the host and a separate browser/device for each guest.
- Confirm that every player receives only their own cards.
- Confirm that a wrong accusation leaves the player able to show cards.
- Confirm that leaving a peer closes the lobby cleanly.
- Confirm a direct refresh does not unexpectedly lose a local saved case.
- Confirm that a new card or lore ID is handled by both the parser and the renderer.
