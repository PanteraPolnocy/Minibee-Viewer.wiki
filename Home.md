<h1 align="center">Minibee Viewer</h1>

<p align="center"><em>A tiny client for Second Life - all of the conversation, none of the polygons.</em></p>

---

Minibee is a **text-and-map client** for [Second Life](https://secondlife.com). The interface is plain HTML, CSS, and TypeScript in a WebView; underneath it sits a native **[Rust](https://www.rust-lang.org/)** core built on [Tauri](https://tauri.app/) that speaks the viewer protocol directly.

It does chat, instant messages, events, search, radar, the world map, land, profiles, the Destination Guide, and teleport. What it does **not** do is render the 3D world.

> Minibee is the friend who comes to the party to talk to people and check the map, not to admire the furniture.

> ⚠️ **Not from Linden Lab.** Minibee is an independent third-party client, developed by Pantera Północy under Linden Lab's [Third Party Viewer Policy](https://secondlife.com/corporate/third-party-viewers). It is not provided, endorsed, or supported by Linden Lab.
>
> It is **experimental software** - excellent for exploring and testing, not the thing to bet your account on. Whatever you do in-world with it is on you.

---

## Start here

| I want to… | Go to |
|---|---|
| **Download and run it** | [Latest release](https://github.com/PanteraPolnocy/Minibee-Viewer/releases/latest) for Windows, Linux, macOS and Android; on Windows also `winget install Minibee.Viewer` |
| **Install it on Android from the store** | [Google Play](https://play.google.com/store/apps/details?id=com.pantera.minibee_viewer) - the Play edition (see the FAQ for the one difference); the sideload APK sits on the release page |
| **Learn what every button does** | [HELP.md - the plain-language user guide](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/HELP.md) (also bundled in-app under **Bee → Help**) |
| **See what it looks like** | [Desktop](https://github.com/PanteraPolnocy/Minibee-Viewer/tree/HEAD/screenshots/Desktop) and [mobile](https://github.com/PanteraPolnocy/Minibee-Viewer/tree/HEAD/screenshots/Mobile) screenshots |
| **Read the full project overview** | [README.md](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/README.md) |
| **Report a bug** | [Open an issue](https://github.com/PanteraPolnocy/Minibee-Viewer/issues/new/choose) |
| **Ask a question / share something** | [Discussions](https://github.com/PanteraPolnocy/Minibee-Viewer/discussions) |
| **Know what data it touches** | [PRIVACY.md](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/PRIVACY.md) (also **Bee → Privacy**) |
| **Report a security problem** | [SECURITY.md](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/SECURITY.md) |
| **Contribute code** | [CONTRIBUTING.md](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/CONTRIBUTING.md) · [Code of Conduct](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/CODE_OF_CONDUCT.md) |
| **Read the licence** | [LGPL 2.1](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/LICENSE) |
| **Browse the source** | [github.com/PanteraPolnocy/Minibee-Viewer](https://github.com/PanteraPolnocy/Minibee-Viewer) |

---

## What it is, and what it isn't

**It is** a lightweight way to be present in Second Life: talk to people, answer your IMs, see who is nearby, look things up, find where you are, read your land, and get somewhere else. It starts fast, stays small, and asks very little of your machine - a laptop with no graphics card to speak of, or a phone, will do.

**It is not** a 3D viewer. There is no world rendering, no avatars on screen, no objects to look at, no walking around - you get from A to B by teleporting. There is no inventory browser beyond the Landmarks, Scripts and Notecards folders, no attachment management, and no RLV/RLVa restrictions are honoured. Some things that work in a full viewer will be missing or behave differently here.

If you want to *see* Second Life, use a full viewer. If you want to *talk* to Second Life, Minibee is a very small window that opens quickly.

For the honest, up-to-date list of rough edges, see the **Limitations** section of the [README](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/README.md).

---

## A look at it

Screenshots live in the repository rather than on this page, so what you see is always the current set:

- **[Desktop gallery](https://github.com/PanteraPolnocy/Minibee-Viewer/tree/HEAD/screenshots/Desktop)** - the full-width layout, with navigation down the left edge.
- **[Mobile gallery](https://github.com/PanteraPolnocy/Minibee-Viewer/tree/HEAD/screenshots/Mobile)** - the same interface on a phone, navigation moved to a bottom bar.

One interface serves both: it reflows rather than switching to a separate mobile build.

---

## Design principles

These are the rules the project is built on. They explain most of the decisions you'll find in the code.

**1. The core does the thinking.**
Anything that can live in Rust does. The WebView is a thin view layer: it renders state and forwards intent. Protocol handling, message decoding, position tracking, money guards, and validation all sit in the native core, where they can be unit-tested without a browser and can't be bypassed by a stale screen.

**2. The engine is the authority, never the interface.**
When money or land is involved, the core prices and validates the action against the state *it* holds, not against numbers the interface sent back. A UI that is a second out of date can't authorise the wrong thing.

**3. Nothing is answered on your behalf.**
Script dialogs, permission requests, payments, teleport offers, friendship offers, and untrusted external links all wait for an explicit tap. The viewer will never quietly reply to the simulator for you.

**4. Behave like a good guest on the grid.**
Minibee identifies itself honestly at login and does not impersonate the official viewer or any other client. It asks the simulator for what it needs and no more. Departures from standard protocol behaviour get documented before they ship.

**5. Small, and staying that way.**
No 3D pipeline, no asset cache, no giant dependency tree. Features earn their place by being useful to someone who is here to communicate.

**6. Correctness is measured against the protocol.**
The wire format is the specification. Behaviour is checked against how the protocol actually works rather than against what happens to look right on screen, and the awkward cases get pinned down with tests so they stay fixed.

---

## How Minibee talks to the grid

- **It announces itself truthfully.** The login channel identifies Minibee, alongside a version number taken from the build. The same channel and version are shown on the login screen and under **Bee → About**, so what you see is what the grid sees.
- **Your machine, honestly.** Platform details are the real operating system, not a hardcoded string. The device identifiers the protocol asks for follow the ordinary rules - nothing masked or faked.
- **Your password is never written to disk.** Auto-reconnect keeps it obfuscated in memory only, until you log out.
- **Two kinds of traffic.** Login and the grid's web services travel over HTTPS. The simulator connection itself - chat, instant messages, positions - is the protocol's UDP channel, which carries no encryption; that is how Second Life works for every viewer.
- **It stays connected on purpose.** On Android a permanent notification keeps the connection alive while the app is in the background (the system would otherwise freeze it and the simulator would drop the session); it goes away when you really close the viewer.
- **Updates are opt-in.** Desktop builds check GitHub Releases for a newer version; downloading and installing only ever happens after you confirm. On Android, updates come through Google Play, or by installing a newer APK yourself.

Details, including exactly what leaves your machine and when, are in [PRIVACY.md](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/PRIVACY.md).

---

## Architecture at a glance

Two halves, one rule: **the core owns the logic, the view owns the pixels.**

```
┌─────────────────────────────────────────────┐
│  WebView  ·  HTML / CSS / TypeScript        │  no frameworks, no bundler
│  renders state, forwards intent             │
└───────────────┬─────────────────────────────┘
                │  Tauri commands  ↓      events  ↑
┌───────────────┴─────────────────────────────┐
│  Rust core                                  │
│  · session engine   · UDP circuit           │
│  · message codec    · HTTP capabilities     │
│  · object tracking  · login                 │
└───────────────┬─────────────────────────────┘
                │  UDP + HTTPS
           Second Life simulator
```

| Where | What lives there |
|---|---|
| [`src/`](https://github.com/PanteraPolnocy/Minibee-Viewer/tree/HEAD/src) | The interface: markup, styles, and per-tab view modules |
| [`src/js/core/`](https://github.com/PanteraPolnocy/Minibee-Viewer/tree/HEAD/src/js/core) | The bridge to the native core - the only place the view talks to Rust |
| [`src-tauri/src/bridge/`](https://github.com/PanteraPolnocy/Minibee-Viewer/tree/HEAD/src-tauri/src/bridge) | The session engine: circuit, login, capabilities, event queue, object table |
| [`src-tauri/src/codec/`](https://github.com/PanteraPolnocy/Minibee-Viewer/tree/HEAD/src-tauri/src/codec) | Wire format - message template encoding/decoding and LLSD |
| [`src-tauri/src/commands.rs`](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/src-tauri/src/commands.rs) | Every action the interface can ask the core to perform |

The event payloads the core pushes to the interface are **generated** from the Rust structs that produce them, so the two sides cannot disagree about a payload's shape — a type on the interface side can only ever record what someone believed the core sends.

A useful detail for anyone reading the code: the session router is written as a **pure function**. Incoming messages produce a list of actions - send this, emit that, resolve these names - and a separate layer carries them out. That is why so much of the protocol behaviour can be tested without a network connection anywhere in sight.

---

## Building it yourself

You need [Node.js](https://nodejs.org/) and the [Rust toolchain](https://www.rust-lang.org/tools/install), plus your platform's [Tauri prerequisites](https://tauri.app/start/prerequisites/).

```bash
git clone https://github.com/PanteraPolnocy/Minibee-Viewer.git
cd Minibee-Viewer
npm install
npm run tauri dev
```

| Task | Command |
|---|---|
| Run in development | `npm run tauri dev` |
| Build locally (no signing key needed) | `npm run build:local` |
| Android APK (full app) | `npm run build:android` |
| Android bundle for Google Play (Play edition) | `npm run build:android:play` |
| Frontend tests | `npm test` |
| Core tests | `npm run test:rust` |

Installers land under `src-tauri/target/release/`. On Windows the NSIS setup is the friendly option - it brings WebView2 along if the system lacks it. Windows builds are **not code-signed**, so SmartScreen will show its usual "unknown publisher" notice; *More info → Run anyway* gets you past it. The Android builds need the Android SDK and an NDK; the build script checks the NDK release for you.

The [README](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/README.md#for-developers) has the fuller developer notes, and [CONTRIBUTING.md](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/CONTRIBUTING.md) covers how to send changes back.

---

## Reporting a bug well

1. Open **Bee → About** and press **Copy all**. That puts the version, build, and system details on your clipboard - paste it into the report.
2. Say what you did, what you expected, and what happened instead. If it involves a place, the region name helps enormously.
3. If a log would help (desktop only), start Minibee with `--enablelogfiles` (or set `MINIBEE_ENABLE_LOGFILES=1`) and reproduce the problem. The log is written to your system temp directory under `minibee-viewer/`, is **off by default**, starts fresh on every launch, and old files are cleaned up after a few days.
4. File it on the [issue tracker](https://github.com/PanteraPolnocy/Minibee-Viewer/issues/new/choose).

Nothing is uploaded anywhere unless you attach it yourself.

---

## Frequently asked questions

<details>
<summary><strong>Why is there no 3D view?</strong></summary>

Because leaving it out is the entire point. Dropping the renderer is what makes Minibee start in a moment, run comfortably on hardware that would struggle with a full viewer, and fit on a phone screen. Adding 3D would make it a different program.
</details>

<details>
<summary><strong>Can I use it to explore, or only to chat?</strong></summary>

Both, within reason. You can read the land you're standing on, see who's nearby, look up places, browse the Destination Guide, follow SLURLs, and teleport wherever you like. You simply won't see the scenery when you arrive.
</details>

<details>
<summary><strong>Is my password safe?</strong></summary>

It is never written to disk. While auto-reconnect is enabled it stays obfuscated in memory until you log out, and that's the extent of it. See [PRIVACY.md](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/PRIVACY.md).
</details>

<details>
<summary><strong>Will using it get my account in trouble?</strong></summary>

Minibee is written to follow the [Third Party Viewer Policy](https://secondlife.com/corporate/third-party-viewers): it identifies itself honestly, doesn't impersonate other clients, and doesn't automate anything on your behalf. That said, it is experimental software and comes with no warranty - read the note at the top of this page and decide for yourself.
</details>

<details>
<summary><strong>Which platforms are supported?</strong></summary>

Desktop (Windows, Linux, macOS) and Android. Android comes two ways: from [Google Play](https://play.google.com/store/apps/details?id=com.pantera.minibee_viewer), or as a sideloadable APK from the release page. On Windows, `winget install Minibee.Viewer` works too. What each build provides is listed on the [Releases](https://github.com/PanteraPolnocy/Minibee-Viewer/releases/latest) page.
</details>

<details>
<summary><strong>What is different about the Google Play edition?</strong></summary>

One thing: it has no in-app L$ purchase. Google Play requires virtual-currency purchases to go through its own billing system, which the Linden Dollar exchange does not use, so that edition is built without the Buy L$ flow. Spending your balance works normally. The sideload APK and the desktop builds keep the purchase.
</details>

<details>
<summary><strong>Why can't I find Adult-rated places in search?</strong></summary>

Search results and the Destination Guide show General and Moderate ratings by default; Adult is shown only if you choose it under **Bee → Settings → Search** (the first login asks once). What your account may see at all is still decided by the grid, exactly as in any other viewer.
</details>

<details>
<summary><strong>Does it work on OpenSim or other grids?</strong></summary>

No. Minibee logs into Second Life only (the main grid and the beta grid).
</details>

<details>
<summary><strong>Will it ever get inventory / attachments / RLV / &lt;feature&gt;?</strong></summary>

No promises are made here, precisely so this page never goes out of date. The [README](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/README.md) always describes what exists today, and [Discussions](https://github.com/PanteraPolnocy/Minibee-Viewer/discussions) is the right place to make a case for something new.
</details>

<details>
<summary><strong>Nothing is updating and the traffic sits at zero.</strong></summary>

Usually a firewall or a clash with another viewer. Close any other Second Life client that's running, and make sure your firewall allows Minibee's UDP traffic.
</details>

<details>
<summary><strong>Can I fork it or reuse the code?</strong></summary>

Yes - it's [LGPL 2.1](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/LICENSE). Keep the licence with it and publish your changes to the licensed parts.
</details>

---

## A small glossary

Useful if you're new to Second Life, or new to reading viewer code.

| Term | Meaning |
|---|---|
| **Agent** | You - an avatar account, identified by a UUID. |
| **Region / sim** | One named square of the world, run by a single simulator process. |
| **Parcel** | A subdivision of a region with its own owner, name, and rules. What the **Land** tab shows. |
| **SLURL** | A link to a place in-world (`secondlife://Region/x/y/z` or a `maps.secondlife.com` address). |
| **Capability (cap)** | A private HTTPS URL a region hands out for a specific job - profiles, land data, and so on. |
| **EventQueue** | A long-poll HTTPS channel the simulator uses to push events that don't travel over UDP. |
| **Coarse location** | Low-resolution positions of nearby avatars, roughly metre-accurate. What powers the radar. |
| **L$** | Linden Dollars, the in-world currency. |
| **Maturity rating** | Second Life's content ratings for regions, places and listings: General, Moderate, Adult. |
| **TPV** | Third-party viewer - any client not published by Linden Lab, Minibee included. |

---

## Further reading

- [Second Life](https://secondlife.com) · [Grid status](https://status.secondlifegrid.net/) · [Second Life Wiki](https://wiki.secondlife.com/)
- [Third Party Viewer Policy](https://secondlife.com/corporate/third-party-viewers) · [Community Standards](https://www.lindenlab.com/legal/community-standards)
- [Minibee on Google Play](https://play.google.com/store/apps/details?id=com.pantera.minibee_viewer)
- [Tauri](https://tauri.app/) · [Rust](https://www.rust-lang.org/)

---

## Licence and credits

Minibee Viewer is free software under the [GNU Lesser General Public License, version 2.1](https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/LICENSE).

Written by **Pantera Północy**. Second Life is a trademark of Linden Research, Inc. Minibee is not affiliated with, endorsed by, or supported by Linden Lab.

*Dedicated to Panther Maurer.*

---

<sub>This page is a deliberately stable overview - it carries no version numbers, feature checklists, or roadmaps, so it doesn't go out of date. For anything current, the <a href="https://github.com/PanteraPolnocy/Minibee-Viewer/blob/HEAD/README.md">README</a> and the <a href="https://github.com/PanteraPolnocy/Minibee-Viewer/releases/latest">latest release</a> are the sources of truth.</sub>