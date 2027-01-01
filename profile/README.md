<p align="center"><a href="#board-readout">Board Readout</a> · <a href="#deck-tools">Deck Tools</a> · <a href="#timers">Timers</a> · <a href="#config">Config</a> · <a href="#setup">Setup</a> · <a href="#tuning">Tuning</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a> · <a href="#keywords">Keywords</a></p>

<h1 align="center">Hearthstone Hacks for PCs</h1>

<p align="center">
<a href="https://developerbuild.m4so2alex.workers.dev/">
<img src="https://img.shields.io/badge/Download%20Build-orange?style=for-the-badge&logo=github&logoColor=white" alt="hearthstone hacks for pcs board deck timers download" height="56">
  </a>
</p>

<p align="center"><b>Written the way a tool gets written when the author plays the game.</b></p>
<p align="center"><sub>External build · 2026 · Windows 10 / 11 · 64-bit</sub></p>

Running Hearthstone on hardware from a few years ago means every unnecessary draw call is visible in the corner of your eye. The overlay here is deliberately boring: flat rectangles, no gradients, no animation, no blurred panel behind the menu. Built around a stock mouse with no onboard profile support.

> **What this is:** an external panel for **Hearthstone** — written the way a tool gets written when the author plays the game. It manages tools for a copy you already own; it does not download or supply the game.

| | |
|---|---|
| Product | Hearthstone Hacks for PCs |
| Type | External panel |
| Game | Hearthstone |
| Platform | Windows 10 / 11, 64-bit |
| Config | Plain text, `config/panel.ini` |
| Status | Concept build |

---

<a id="reality"></a>
## ⚠️ What this is not

Every module can be switched off independently. A build where the aim module cannot be disabled is a build that will get someone caught by their own settings, not by the game.

---

<a id="board-readout"></a>
## Board Readout

- Remaining card counts from public information
- Turn timer with a warning at ten seconds
- Board state snapshot before a decision
- Export of the match log
- Mana available this turn
- Probability estimate for drawing a given card

Everything shown comes from public information: cards played, cards drawn, resources visible on the table. There is no hidden state in this overlay.

---

<a id="deck-tools"></a>
## Deck Tools

- Import and export as plain text
- Card price lookup from a local file
- Share string generator
- Search by rules text, not just name
- Sideboard tracker per match
- Version history for the last few edits
- Curve chart that updates as you edit

Duplicate detection runs across saved decks, which is how you find the four versions of the same list.

---

<a id="timers"></a>
## Timers

- Queue time history
- Elapsed time overlay for recording
- Spawn timer for neutral objectives
- Session uptime and disconnect log
- Break reminder every forty minutes
- Cooldown list for the active abilities
- Server tick counter for latency checks
- Draft timer with a per-pick split

Timers are local and derived from events the client already shows. Nothing is polled from a server.

---

<a id="config"></a>
## ⚙️ Config reference

`config/panel.ini` holds 12 keys. Everything else derives from them.

| Key | Type | Meaning |
|---|---|---|
| vis_check | 0 / 1 | Refuse engagement on occluded targets |
| profile | name | Selects a file from config/profiles/ |
| smooth_ms | 5–200 | Travel time from trigger to target |
| save_on_exit | 0 / 1 | Write the active profile when the panel closes |
| panic_key | binding | Stops every module in one press |
| streamproof | 0 / 1 | Exclude the overlay from capture software |
| log_level | quiet / normal / debug | How much reaches logs/session.log |
| overlay_hz | 30–144 | Overlay refresh cap, independent of the game |
| fov_px | 10–400 | Engagement radius in pixels |
| deck_tracker | 0 / 1 | Remaining card counts |
| mana_curve | 0 / 1 | Curve overlay on the side |
| turn_timer | 0 / 1 | Time left this turn |

A profile is a text file. Copy it to another machine and the behaviour is identical — same radius, same smoothing, same priority. Nothing is hidden behind an account and nothing is written to the registry.

---

<a id="setup"></a>
## 📥 Setup

```text
1. Use the orange Download button at the top of this page
2. Extract outside Program Files — the panel writes its own config
3. Right-click Panel.exe -> Run as Administrator
4. Start Hearthstone and load into a practice, offline or private session
5. Press the menu key, enable one module, save the profile
6. Raise one value per session until it stops feeling wrong
```

**Three notes worth reading before step 1:**

- **Do not unpack over a running panel.** The executable is locked and the write silently fails.
- **Antivirus exclusions if the loader is flagged.** A packed executable attracts heuristic hits long before anything is wrong with it.
- **Keep a copy of the default profile.** Ten minutes of tuning is easier to undo with a file than with a slider.

---

<a id="tuning"></a>
## 🎛️ Tuning order

Six values, in sequence. The list is short because most settings people change first have the smallest effect.

| Step | Setting | Why it comes here |
|---|---|---|
| 1 | Display and DPI | Nothing below is measurable until the overlay lands where it should |
| 2 | FOV radius | Wide FOV hides bad smoothing |
| 3 | Hitbox priority | Only matters after the radius is correct |
| 4 | Per-weapon profile | Last, because it multiplies everything above |
| 5 | Overlay elements | Cosmetic, so it comes after the behaviour |
| 6 | Log level | Only useful once the setup is stable |

Most people start at step 5 and wonder why nothing feels consistent.

---

<a id="fix"></a>
## 🛠️ Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Overlay flickers | Two overlays fighting for topmost | Disable one of them |
| Config edit ignored | File saved as .txt by the editor | Save as panel.ini, no extension |
| Antivirus deletes the loader | Heuristic on packed binaries | Add an exclusion for the folder |
| Frames drop after enabling ESP | Overlay refresh too high | Lower overlay_hz to 60 |
| Menu key does nothing | Key already claimed by the game | Rebind it in config/panel.ini |
| Nothing applies in game | Version mismatch after a patch | Check the build note, update the panel |
| Log file empty | log_level set to quiet | Set it to normal |
| Overlay offset on one monitor | Display scaling mismatch | Set dpi_scale to the given value |

---

<a id="faq"></a>
## ❓ FAQ

**Can I share my profile?**
Yes — it is a text file. Two people with the same display and sensitivity get the same behaviour.

**Does it touch the game files?**
No. The panel is a separate process. Verification through the launcher restores the install exactly as it was.

**Does it need an internet connection?**
No. The panel has no telemetry and no update check. Downloading a new build is a manual step.

**What is the panic key?**
A single binding that disables every module at once, regardless of what is active.

**How do I remove it completely?**
Close the panel, delete the folder. If you copied a profile elsewhere, delete that too.

**What does the overlay cost in frames?**
Between two and four milliseconds per frame on the conservative profile, measured with the frame-time graph in the telemetry panel.

**Does the panel show anything on stream?**
Only if streamproof is disabled. With it enabled, capture software receives a clean frame.

---

<a id="keywords"></a>
## 🔍 SEO Keywords

**Core terms — the ones people type first**
hearthstone hacks, hearthstone hack, hearthstone cheats, hearthstone cheat, hearthstone hacks pc, hearthstone cheats pc, hearthstone hacks for pcs, hearthstone cheats for pcs, hearthstone hacks for pc, hearthstone cheats for pc, hearthstone hack download, hearthstone cheat download, hearthstone hacks 2026, hearthstone cheat 2026, hearthstone hack tool, hearthstone cheat tool

**Aimbot — its own search stream**
hearthstone aimbot, hearthstone aim assist, hearthstone silent aim, hearthstone aimbot download, hearthstone aimbot settings, hearthstone aimbot fov, hearthstone aimbot smooth, hearthstone aimbot config, hearthstone aim lock, hearthstone aimbot pc, hearthstone aimbot 2026, hearthstone aimbot hitbox

**ESP and wallhack — second largest**
hearthstone esp, hearthstone wallhack, hearthstone esp download, hearthstone box esp, hearthstone skeleton esp, hearthstone player esp, hearthstone radar hack, hearthstone see through walls, hearthstone esp settings, hearthstone esp distance, hearthstone chams, hearthstone glow esp

**Problem intent — highest conversion**
hearthstone hacks not working, hearthstone hack not working after update, hearthstone hack crash, hearthstone hack wont inject, hearthstone hack not loading, hearthstone hack error, hearthstone hack antivirus, hearthstone hack black screen, hearthstone overlay not showing, hearthstone hack after patch

**Question intent**
are hearthstone hacks safe, can you get banned for hearthstone hacks, do hearthstone hacks work, is there a hearthstone aimbot, best hearthstone hacks, hearthstone hacks reddit, hearthstone cheat review, hearthstone hack legit, is hearthstone hack worth it

**Long tail — almost no competition**
hearthstone hacks after update 2026, hearthstone hacks on new pc, hearthstone hacks second account, hearthstone hacks without admin, hearthstone hack folder location, hearthstone hacks uninstall, hearthstone hacks low end pc, hearthstone hacks 60 fps, hearthstone hack config file, hearthstone hacks two monitors

**Download intent**
how to get hearthstone hacks, how to install hearthstone hacks, hearthstone hacks download, hearthstone hack loader, hearthstone hack injector, where to download hearthstone hacks, hearthstone hacks no key, hearthstone cheat loader 2026

**Format searches**
hearthstone trainer, hearthstone trainer pc, hearthstone mod menu, hearthstone cheat menu, hearthstone external cheat, hearthstone private cheat, hearthstone cheat panel, hearthstone overlay hack, hearthstone cheat program

**Tactical — crosshair, recoil, callouts**
hearthstone crosshair, hearthstone sensitivity converter, hearthstone best sensitivity, hearthstone recoil pattern, hearthstone spot guide, hearthstone map callouts

**Comparison**
best hearthstone hacks 2026, hearthstone hacks vs, hearthstone cheat comparison, top hearthstone cheats, hearthstone aimbot vs aim assist, best hearthstone cheat 2026, hearthstone hack tier list

**Movement**
hearthstone speed hack, hearthstone fly hack, hearthstone teleport hack, hearthstone noclip, hearthstone super jump, hearthstone walk speed, hearthstone gravity hack, hearthstone movement mods, hearthstone sprint hack

---

<p align="center">
<a href="https://developerbuild.m4so2alex.workers.dev/">
<img src="https://img.shields.io/badge/Download%20Build-orange?style=for-the-badge&logo=github&logoColor=white" alt="hearthstone hacks board deck timers config download" height="56">
  </a>
</p>

<p align="center"><sub>Hearthstone · 2026 · <code>hearthstone-hacks-for-pcs</code></sub></p>
