<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Miguel Taibo — I build the software I use every day." src="./assets/hero-light.svg" width="640" />
</picture>

<p>
  <a href="https://www.migueltaibo.com"><strong>migueltaibo.com</strong></a> &nbsp;·&nbsp;
  <a href="https://www.migueltaibo.com/cv/miguel-taibo-cv-en.pdf">Resume</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/migueltaibo/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:contact@migueltaibo.com">contact@migueltaibo.com</a>
</p>

From a native app on the App Store to my own cloud on a Raspberry Pi and custom firmware for the switches at home. I like understanding and building every layer myself — backend, systems architecture, firmware, and the interfaces that tie them together.

---

## [Grade](https://github.com/mtaibo/grade)

<sub>Native app for iPhone, Mac and Apple Watch &nbsp;·&nbsp; Live on the App Store</sub>

**Knowing what you actually need on the final.**

Generic planners break on real university rules: minimum exam marks to average in, grade caps when you miss a lab, ordinary and extraordinary sittings, and weights that depend on another grade. I modeled real UDC course guides as a typed evaluation tree, wrote the binary-search solver in pure Swift with 186+ unit tests decoupled from SwiftUI, and shipped it natively for iPhone, Mac and Apple Watch with private CloudKit sync — no external accounts, ads or tracking. Class schedules, subscribable calendars, widgets and an opt-in remote MCP server on Cloudflare Workers + D1 are in `main` for `v1.2`.

`Swift · SwiftUI · CloudKit · Swift Testing · Cloudflare Workers`

[App Store](https://apps.apple.com/es/app/grade/id6829423794) &nbsp;·&nbsp; [Read more](https://www.migueltaibo.com/grade) &nbsp;·&nbsp; [Website](https://grade.migueltaibo.com) &nbsp;·&nbsp; [Repository](https://github.com/mtaibo/grade)

---

## [TPCloud](https://github.com/mtaibo/tpcloud)

<sub>Self-hosted personal cloud &nbsp;·&nbsp; Single Linux binary · active</sub>

**A personal cloud in a single Linux binary.**

I got tired of maintaining separate logins, ports and Docker Compose stacks on my Raspberry Pi 5. TPCloud bundles everything into one static Rust supervisor binary under `systemd` — no Docker, no open ports. Caddy routes each module behind one FastAPI auth service (`/login`, `/store`, `/photos`, `/home`, `/brain`), reachable over local LAN (mDNS + local CA), Tailscale or Cloudflare Tunnel, with native apps that auto-switch to the home network.

<table>
<tr>
<td width="50%" valign="top">

**[`gateway`](https://github.com/mtaibo/tpcloud/tree/main/services/gateway) & [`auth`](https://github.com/mtaibo/tpcloud/tree/main/services/auth)**

Caddy reverse proxy with `forward_auth` validation, WebAuthn passkeys, QR phone sign-in, password + TOTP, activity log and revocable sliding sessions.

<sub>Caddy · Python · FastAPI · WebAuthn</sub>

</td>
<td width="50%" valign="top">

**[`store`](https://github.com/mtaibo/tpcloud/tree/main/services/store) & [`photos`](https://github.com/mtaibo/tpcloud/tree/main/web/photos)**

Replacement for Google Drive and iCloud Photos: resumable chunked uploads, share links, built-in PDF viewer, on-demand folders and background iPhone photo backup.

<sub>Python · FastAPI · SQLite · Vue 3</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[`brain`](https://github.com/mtaibo/tpcloud/tree/main/services/brain)**

Git-backed Markdown second brain with a web graph UI and an HTTP MCP server (OAuth 2.1) exposing branch-scoped notes, tasks, calendars, files and repos to AI assistants.

<sub>Python · FastAPI · MCP · OAuth 2.1 · SQLite FTS5</sub>

</td>
<td width="50%" valign="top">

**[`apple`](https://github.com/mtaibo/tpcloud/tree/main/apple), [`desktop`](https://github.com/mtaibo/tpcloud/tree/main/desktop) & [`cli`](https://github.com/mtaibo/tpcloud/tree/main/cli)**

Native SwiftUI app for iPhone and Mac, Rust/iced desktop app for Linux, and the `tpcloud` command that installs, supervises, backs up and updates the whole server.

<sub>Swift · SwiftUI · Rust · iced · ratatui</sub>

</td>
</tr>
</table>

`Rust · Python · FastAPI · Caddy · Vue 3 · SwiftUI`

[Read more](https://www.migueltaibo.com/tpcloud) &nbsp;·&nbsp; [Download](https://tpcloud.migueltaibo.com) &nbsp;·&nbsp; [Repository](https://github.com/mtaibo/tpcloud)

---

## [TPHome](https://github.com/mtaibo/tphome)

<sub>Embedded & home automation &nbsp;·&nbsp; Running at home</sub>

**No vendor cloud for the switches on my walls.**

I replaced the factory firmware on the blind controllers (`4 × ESP8266`) and wall light switches (`13 × BK7231N`) in my house and wrote every layer above them from scratch. Custom C++17 firmware runs with zero dynamic heap on 80 KB RAM, local OTA updates, multi-way master/satellite switching, 2-second hold scenes and a hardware admin lock. Devices talk to a local Mosquitto broker over a two-byte binary MQTT protocol; the FastAPI + SQLite backend ships bundled inside TPCloud and drives a live SVG floor plan over WebSocket in [`web/home`](https://github.com/mtaibo/tpcloud/tree/main/web/home) and the native apps.

<sub>`Switch (ESP8266 · BK7231N)` &nbsp;—&nbsp; `Broker (MQTT · 2 bytes)` &nbsp;—&nbsp; `API (FastAPI · SQLite)` &nbsp;—&nbsp; `Panel (Vue · WebSocket)`</sub>

`C++17 · ESP8266 · BK7231N · MQTT · FastAPI · Vue 3`

[Read more](https://www.migueltaibo.com/tphome) &nbsp;·&nbsp; [Repository](https://github.com/mtaibo/tphome)

---

## Other work

| Project | What it is | Stack |
|---|---|---|
| **[dotfiles](https://github.com/mtaibo/dotfiles)** | Single Nix flake keeping my MacBook (`nix-darwin`), NixOS Hyprland desktop & laptop (Lanzaboote) and Raspberry Pi reproducible with one `update` command. | `Nix · NixOS · nix-darwin` |
| **[hackUDC26_reto_inditex](https://github.com/mtaibo/hackUDC26_reto_inditex)** | Inditex challenge built in one weekend: visual fashion search indexing 4,012 catalogue items with fine-tuned OpenCLIP ViT-B/32 and FAISS, trained on CPU. | `Python · PyTorch · CLIP · FAISS` |
| **[udc](https://github.com/mtaibo/udc)** | Software Engineering coursework at UDC: data structures, algorithms, software design, computer architecture and operating systems. | `C · Java · ARM` |
| **[portfolio](https://github.com/mtaibo/portfolio)** | Source of [migueltaibo.com](https://www.migueltaibo.com) and its matching single-page EN/ES Swiss A4 resume generator. | `Vue 3 · Vite · Cloudflare` |

---

### I like knowing what happens underneath.

I started writing Python at twelve and moved into Linux and networking soon after. Almost everything here started as a real annoyance: university grading rules that don't fit a generic app, scattered logins on my server, or wall switches tied to a vendor's cloud. Backend, systems architecture and low-level plumbing are what I enjoy most, though I still build the interfaces myself so the whole thing feels finished.

<sub>Looking for a job or an internship &nbsp;·&nbsp; A Coruña, Spain &nbsp;·&nbsp; <a href="https://www.migueltaibo.com/story">Read my story</a> &nbsp;·&nbsp; <a href="https://www.migueltaibo.com/cv/miguel-taibo-cv-en.pdf">Resume</a> &nbsp;·&nbsp; <a href="mailto:contact@migueltaibo.com">contact@migueltaibo.com</a></sub>
