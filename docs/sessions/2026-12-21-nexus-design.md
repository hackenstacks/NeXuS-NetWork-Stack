# 🐉 Session Notes — Nexus Design

| | |
|---|---|
| **Session** | Nexus Design |
| **Started** | 2026-12-21 |
| **Repo** | hackenstacks/NeXuS-NetWork-Stack |
| **Branch** | `claude/hopeful-brahmagupta-gcpcsu` |
| **Contact / co-creator** | hackenstacks@protonmail.com |
| **Status** | 🟡 In progress — figuring out what "design" covers |

---

## 📍 Where things stand

- The repo has **one file: `README.md`**. It describes the full stack, but the README itself says "code coming soon."
- **Promised but not built yet:**
  - Scripts: `nexus-launch.sh`, `nexus-status.py`, `nexus-doctor.sh`
  - Config: `nexus-compose.yaml`, `privoxy-config`, `templates/` (i2pd, yggdrasil, reticulum)
  - Docs: START-HERE, ONE-PAGE-GUIDE, BEAST-SLAYER-GUIDE, the *_IMPLEMENTATION docs, NEXUS_MESH_ARCHITECTURE, publishing guides, CONTRIBUTING, AUTHORS, LICENSE
  - Image: `nexus-hydra-01.jpg`
- No compass file or earlier session files were found in this repo.

## 🔍 Things found in the README to fix in the design

1. **"Five networks" doesn't add up.** It lists six components, and Privoxy and Unbound are helpers, not networks. That leaves four networks: Tor, I2P, Yggdrasil and Reticulum.
2. **Port clash:** Unbound on `5353` collides with mDNS (Avahi/Bonjour) on most Linux desktops.
3. **Anonymity claims:** it says "Truly anonymous" and "Maximum 🔒" while also telling people to use Tor Browser when it really matters. Firefox → Privoxy → Tor is easier to fingerprint than Tor Browser. We need an honest threat-model page.

## 🧭 Open question

**What should "Nexus Design" produce?**
- **A — The blueprint:** containers, traffic flow, the three commands, what v1 covers versus later.
- **B — The look:** the web dashboard and/or the visual identity (logo, hydra art, colors).

## 💡 Claude's proposal (not approved yet)

Blueprint first:
- **v1 compose:** Tor, i2pd, Privoxy (.i2p → I2P, everything else → Tor) and Unbound. Yggdrasil and Reticulum are optional add-ons you switch on.
- **Commands:** `launch` waits until everything is healthy. `status --live` shows service state, exit IP and logs. `doctor` checks ports, restarts dead containers and reports what it fixed.
- **Ports:** all bound to `127.0.0.1` only by default.
- **Threat model:** a short, honest page on what NeXuS protects against and what it doesn't.
- **Later, each with its own design:** IPFS, B.A.T.M.A.N., web dashboard, Sacred Scrolls.
- **Home:** `~/NeXuS/project/nexus-network-stack` with Fossil, GitHub and Codeberg repos.

## ✅ Decisions

- 2026-12-21 — Session named **Nexus Design**, with notes kept in `docs/sessions/`.
- 2026-12-30 — **Hydra profiles are threat models**, independent of the modes: any profile runs under any mode.
- 2026-12-27 — Mode names: **NeXuS-CLI**, **NeXuS-Terminal**, **NeXuS-Desktop**.
- 2026-12-21 — **NeXuS will have three operating modes.** *(All three defined and named by hackenstacks on 2026-12-27.)*

## 🎛️ Operating modes

| # | Mode | What it's for | What runs | Notes |
|---|------|---------------|-----------|-------|
| 1 | **NeXuS-CLI** | CLI only: no graphical desktop | [kmscon](https://github.com/Aetf/kmscon) (console in place of the old Linux text console) + tmux | Claude's reading, not confirmed: boots straight to a console, and the NeXuS tools (launch / status / doctor) run in tmux panes |
| 2 | **NeXuS-Terminal** | Wayland terminal workspace | labwc + foot + **tmux** (not tuios). DankMaterialShell off. Optional kiosk variant: cage + foot, one fullscreen terminal or browser | greetd sessions in `hackenstacks/nexus-greeter`: "NeXuS TUI" and "NeXuS Terminal" |
| 3 | **NeXuS-Desktop** | Riced desktop | labwc + DankMaterialShell (`dms run`), matugen dynamic theming, JetBrains Mono, DMS plugins dankSystemDoctor and dmsAgent | greetd session "NeXuS Desktop" ("NeXuS labwc" runs the same stack) |

**Where modes 2 and 3 came from:** hackenstacks confirmed them in a Claude Duet session on 2026-12-27, drawing on NeXuS core fossil v2 (2026-12-16), COMPASS r2 and the nexus-greeter README. Correction they made there: mode 2 uses tmux, not tuios.

**Names:** hackenstacks picked NeXuS-CLI, NeXuS-Terminal and NeXuS-Desktop in Claude Duet on 2026-12-27. NeXuS-CLI replaces the earlier working name "Command".

### 🐍 Hydra profiles: separate from the modes

**Decided 2026-12-30:** the Hydra profiles (Ghost, Shadow, Recon, Stealth, Open) are **threat models**, not modes. Each one answers "who am I protecting against right now?" and sets the networks to match. Any profile can run under any of the three modes.

- **What this means for the build:** the networking layer (containers, routing, profiles) gets built **once** and doesn't care which mode is running. Each mode only decides how you *see and control* it: tmux panes in NeXuS-CLI and NeXuS-Terminal, DankMaterialShell widgets in NeXuS-Desktop.
- **Combinations:** 3 modes × 5 profiles = 15.
- **Ties into an earlier finding:** the README promises more anonymity than the stack can deliver. With a threat model per profile, each profile can state plainly what it protects against and what it doesn't. That replaces the blanket "Truly anonymous" line.

| Profile | Protects against (adversary) | Networks on | Blocks / allows | What it does **not** protect against |
|---|---|---|---|---|
| Ghost | _tbd_ | | | |
| Shadow | _tbd_ | | | |
| Recon | _tbd_ | | | |
| Stealth | _tbd_ | | | |
| Open | _tbd_ | | | |
| SOS | _tbd_ | | | |

### ❓ Still open about modes
- **SOS:** hackenstacks said "Ghost and others" can run under any mode. Claude assumes SOS works the same way. Not confirmed.
- **What each Hydra profile does:** which networks it turns on and what it blocks. The definitions live in COMPASS / the NeXuS core fossil, which this session can't see.
- **Loose end in another repo:** the "NeXuS TUI" `.desktop` comment in `nexus-greeter` still says tuios. Not touched; it's outside this repo.

## 📝 Log

- **2026-12-21** — Read the README. Listed what's missing and what needs fixing. Asked whether this is the blueprint or the look. Started these notes.
- **2026-12-21** — hackenstacks decided NeXuS gets **three operating modes**. Waiting on what they are.
- **2026-12-21** — Mode 1 = **Command**: CLI only, running on kmscon + tmux.
- **2026-12-27** — Added modes 2 (labwc + foot + tmux, optional cage kiosk) and 3 (labwc + DankMaterialShell riced desktop), which hackenstacks confirmed in Claude Duet. Names still open.
- **2026-12-27** — hackenstacks named the modes NeXuS-CLI, NeXuS-Terminal and NeXuS-Desktop. Hydra profiles / SOS question still open.
- **2026-12-30** — hackenstacks confirmed the Hydra profiles run under any mode. Networking is a single layer shared by all three modes.
- **2026-12-30** — hackenstacks: the Hydra profiles are threat models. Added a profile table to fill in.
