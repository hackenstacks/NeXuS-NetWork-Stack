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
- 2026-12-21 — **NeXuS will have three operating modes.** *(Mode 1 defined; modes 2 and 3 to come.)*

## 🎛️ Operating modes

| # | Mode | What it's for | What runs | Notes |
|---|------|---------------|-----------|-------|
| 1 | **Command** | CLI only: no graphical desktop | [kmscon](https://github.com/Aetf/kmscon) (console in place of the old Linux text console) + tmux | Claude's reading, not confirmed: boots straight to a console, and the NeXuS tools (launch / status / doctor) run in tmux panes |
| 2 | _tbd_ | | | |
| 3 | _tbd_ | | | |

## 📝 Log

- **2026-12-21** — Read the README. Listed what's missing and what needs fixing. Asked whether this is the blueprint or the look. Started these notes.
- **2026-12-21** — hackenstacks decided NeXuS gets **three operating modes**. Waiting on what they are.
- **2026-12-21** — Mode 1 = **Command**: CLI only, running on kmscon + tmux.
