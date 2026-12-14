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

From a native app on the App Store to my own cloud on a Raspberry Pi and custom firmware for the switches at home.

<table>
<tr>
<td width="58%" valign="middle">

### [Grade](https://github.com/mtaibo/grade)
<sub>iPhone · Mac · Apple Watch &nbsp;·&nbsp; Live on the App Store</sub>

**Knowing what you actually need on the final.**

Models real university course guides as a typed evaluation tree (minimums, caps, formulas, sittings) with a pure Swift binary-search solver (186+ tests) and private CloudKit sync — no accounts, ads or tracking. Schedules, subscribable calendars and an opt-in remote MCP server are in `main` for `v1.2`.

`Swift · SwiftUI · CloudKit · Swift Testing`

[App Store](https://apps.apple.com/es/app/grade/id6829423794) &nbsp;·&nbsp; [Read more](https://www.migueltaibo.com/grade) &nbsp;·&nbsp; [Website](https://grade.migueltaibo.com)

</td>
<td width="42%" align="center" valign="middle">
  <a href="https://www.migueltaibo.com/grade">
    <img src="./assets/grade-pass.webp" width="118" alt="Grade — To pass" />&nbsp;&nbsp;<img src="./assets/grade-subjects.webp" width="118" alt="Grade — Subjects" />
  </a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">

### [TPCloud](https://github.com/mtaibo/tpcloud)
<sub>Personal cloud &nbsp;·&nbsp; Single Linux binary · active</sub>

**A personal cloud in a single Linux binary.**

One static Rust binary under `systemd` on a Raspberry Pi 5 — no Docker, no open ports. Caddy routes [`auth`](https://github.com/mtaibo/tpcloud/tree/main/services/auth) (passkeys, QR, TOTP), [`store`](https://github.com/mtaibo/tpcloud/tree/main/services/store) & [`photos`](https://github.com/mtaibo/tpcloud/tree/main/web/photos) (resumable uploads, iPhone backup, FUSE), [`brain`](https://github.com/mtaibo/tpcloud/tree/main/services/brain) (git Markdown second brain over MCP + OAuth 2.1), plus [`apple`](https://github.com/mtaibo/tpcloud/tree/main/apple), [`desktop`](https://github.com/mtaibo/tpcloud/tree/main/desktop) and [`cli`](https://github.com/mtaibo/tpcloud/tree/main/cli) clients over LAN, Tailscale or Cloudflare Tunnel.

`Rust · Python · FastAPI · Caddy · Vue 3 · SwiftUI`

[Read more](https://www.migueltaibo.com/tpcloud) &nbsp;·&nbsp; [Download](https://tpcloud.migueltaibo.com) &nbsp;·&nbsp; [Repository](https://github.com/mtaibo/tpcloud)

</td>
<td width="42%" align="center" valign="middle">
  <a href="https://www.migueltaibo.com/tpcloud">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/tpcloud-files-dark.webp" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/tpcloud-files-light.webp" />
      <img src="./assets/tpcloud-files-light.webp" width="310" alt="TPCloud — Store" />
    </picture>
  </a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">

### [TPHome](https://github.com/mtaibo/tphome)
<sub>Embedded & home automation &nbsp;·&nbsp; Running at home</sub>

**No vendor cloud for the switches on my walls.**

Custom C++17 firmware with zero dynamic heap on 80 KB RAM running on `4 × ESP8266` blinds and `13 × BK7231N` light switches: local OTA, multi-way switching, 2 s scenes and hardware lock. Speaks a 2-byte binary MQTT protocol to a FastAPI backend bundled in TPCloud, driving a live SVG floor plan in [`web/home`](https://github.com/mtaibo/tpcloud/tree/main/web/home) and the native apps.

`C++17 · ESP8266 · BK7231N · MQTT · FastAPI · Vue 3`

[Read more](https://www.migueltaibo.com/tphome) &nbsp;·&nbsp; [Repository](https://github.com/mtaibo/tphome)

</td>
<td width="42%" align="center" valign="middle">
  <a href="https://www.migueltaibo.com/tphome">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/tphome-map-dark.webp" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/tphome-map-light.webp" />
      <img src="./assets/tphome-map-light.webp" width="290" alt="TPHome — Live floor plan" />
    </picture>
  </a>
</td>
</tr>
</table>

### Other work

| Project | What it is | Stack |
|---|---|---|
| **[dotfiles](https://github.com/mtaibo/dotfiles)** | Single Nix flake keeping MacBook (`nix-darwin`), NixOS Hyprland desktop & laptop and Raspberry Pi reproducible with one `update`. | `Nix · NixOS · nix-darwin` |
| **[hackUDC26_reto_inditex](https://github.com/mtaibo/hackUDC26_reto_inditex)** | Inditex challenge in one weekend: visual fashion search over 4,012 items with fine-tuned OpenCLIP ViT-B/32 and FAISS. | `Python · PyTorch · CLIP · FAISS` |
| **[udc](https://github.com/mtaibo/udc)** | Software Engineering coursework at UDC: data structures, algorithms, software design, architecture and operating systems. | `C · Java · ARM` |
| **[portfolio](https://github.com/mtaibo/portfolio)** | Source of [migueltaibo.com](https://www.migueltaibo.com) and its matching EN/ES Swiss A4 resume generator. | `Vue 3 · Vite · Cloudflare` |

---

<sub>I started writing Python at twelve and enjoy backend, systems architecture and low-level plumbing — building the interfaces myself so everything feels finished.</sub><br/>
<sub>Looking for a job or an internship &nbsp;·&nbsp; A Coruña, Spain &nbsp;·&nbsp; <a href="https://www.migueltaibo.com/story">Read my story</a> &nbsp;·&nbsp; <a href="https://www.migueltaibo.com/cv/miguel-taibo-cv-en.pdf">Resume</a> &nbsp;·&nbsp; <a href="mailto:contact@migueltaibo.com">contact@migueltaibo.com</a></sub>
