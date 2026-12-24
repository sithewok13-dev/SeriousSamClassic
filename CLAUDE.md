# Serious Sam Classic for iOS: notes for Claude Code sessions

Unofficial iPhone builds of Serious Sam: The First Encounter (app **Sam FE**) and
The Second Encounter (app **Sam SE**), on Croteam's open-source Serious Engine 1,
with touch controls. The owner plays them on an iPhone, isn't a programmer, and
reads everything on a phone.

- **Build branch:** `ios`. Upstream's `main` is left alone.
- **iOS code** is in `ios/`. `IOSTouch.m` / `IOSTouch.h` are the overlay (a C core
  plus a UIKit view). `patch_engine.py` holds every game-side change as idempotent
  anchored hunks: re-run it and commit the patched sources with it.
  CAMERA (photos, bursts, selfies, Action Freeze, the cinematic burst; ported from
  the Jedi Knight port) is `IOSCapture.c`, `IOSPhotos.m`, `IOSSelfieShots.c` (with
  the overlay) and `IOSPhotoCam`, `IOSSelfie`, `IOSStance`, `IOSFreeze`, `IOSCinema`
  (`.cpp`, in the game library).
  MULTIPLAYER is the games' own (Network menu): `IOSNet.c` (the phone's Wi-Fi
  address, the addresses SEARCH LAN asks) and hunks in `GameAgent.cpp` (LAN search
  asks every address on the Wi-Fi, no broadcasts), the menus (iOS keyboard for text
  fields, tap-to-join server list) and player IDs (mixed with a per-install key
  when joining someone else's game; saves keep the stored IDs).
  CHEAT (`sithewok`, modelled on the Jedi Knight port's) is `IOSCheat.h` (the action
  bits), `IOSCheatGame.cpp` (the levels and their names, Sam's lines, what the overlay needs), the
  overlay's cheat section, and hunks: `IOSCheat_*` in `Player.es` (god mode, ammo kept
  full, fly, noclip, pits caught), `IOSCheatFillAmmo` in all three `PlayerWeapons*.es`,
  the bits in `Game.cpp`, the typed word in `Console.cpp`, `sp_bIOSAllowCheats` in
  `SessionProperties` and ALLOW CHEATS in `Menu.cpp`. It is driven by bits in the
  player's own actions, so a network game stays in step.
  `ios_app.cmake` sets names, bundle ids and icons. `RELEASE_NOTES.md` is the
  release text and full player guide.
- **CI:** `.github/workflows/ios.yml` (`RELEASE_IPAS`, `RELEASE_TITLE`). Each
  ios-latest publish also moves the `ios-latest` tag to the built commit (its
  "Source code"); the release's own date stays its first publishing's.

**First, read the house style guide** in the owner's private files repo
(`docs/HOUSE_STYLE.md`), if you have access. The rules below apply even without it.

## Rules

- **Pushing publishes.** A push to `ios` updates the public `ios-latest` release,
  which is the repository's Latest release and the top entry of the AltStore /
  SideStore source (`altsource.json`): every build goes to everyone (the owner's
  call, Dec 2026). Push only reviewed work, when the owner wants a build. Back up unreviewed work
  as a patch in the owner's private files repo (that also answers the
  uncommitted-changes stop hook).
- **Releases:**
  - Numbered releases are optional; one is Latest until the next push, whose
    `ios-latest` takes Latest back.
  - `ios-vX.Y` tags, made by a manual run of `ios.yml` on `ios` with input
    `release=<tag>` (`gh workflow run ios.yml --ref ios -f release=<tag>`). Only the
    IPAs in `RELEASE_IPAS` are attached. Commit and push the notes only after the
    owner's go. The notes need
    the exact line `### What's in <tag>`, one line per paragraph or list item, and
    absolute links.
  - **Before a numbered release or other public text** (README, website wording,
    release notes), build a preview (phone and desktop widths) and wait for the owner's explicit go, such as "Publish ios-v0.3".
  - After publishing, download the IPAs and verify: bundle ids, no game data (only
    the bundled `SE1_10b.gro` and `ModEXT.txt`), the new code present, Latest
    marked, the tag on the built commit.
- **Game data:** never commit, upload, bundle or publish the game's files
  (installers, Croteam's `.gro` files, levels, extracted folders, zips), here or
  anywhere public. Work on local copies only.
- **Commits:**
  - Identity `Claude <noreply@anthropic.com>` (already configured); never the
    owner's email or name. Subject `iOS: ...`, then a plain wrapped body.
  - End with the attribution trailer lines your session provides. Apart from those,
    no AI model names in commits, code or docs.
  - No PRs unless asked. Never stash, reset or check out over a working tree that
    another job may be editing.
- **Touch controls standard** (shared with the owner's other ports; keep it the same):
  - Move stick where the left thumb lands; drag elsewhere to look.
  - QUICK SAVE / QUICK LOAD: a 0.3 s hold with a ring. Sliding off cancels; QUICK
    SAVE wins a tie.
  - MENU: tap = game menu; hold 0.45 s = tray with LOOK, SENS, GYRO, FPS, CAMERA,
    CHEAT, LEVEL (only while the cheat is on, single player), keyboard.
  - LOOK: the drag's look speed, shown on it ("LOOK 1x"); a tap steps up 0.5, 0.75,
    1, 1.25, 1.5, 2, 2.5, 3x (round to 0.5x); held 0.45 s (ring) back to 1x with a
    toast and a haptic. Remembered.
  - FPS (tray): tap = show/hide the FPS readout; held 0.45 s (ring) = 60 <-> 120
    ("FPS 60", default 60) with a toast and a haptic. Remembered. A display link asks the
    screen for it, and `IOSGL_FrameCap` in `IOSGL.c` keeps frames 1/60 s apart at 60,
    waiting in the main run loop (`IOSGL_WaitRunLoop`), never asleep: a sleeping
    main thread had UIKit hold touches back for seconds in the Raze port. Any
    wait on the main thread must do the same.
  - CAMERA (top row): tap = photo, hold 0.5 s = selfie (1/3/5 photos; up to 48 nearest
    enemies posed in frames of their own animations, `IOSSELFIE_MAX_PEOPLE`), slide
    sideways = burst, slide down = Action Freeze, slide up = cinematic burst. The tray's
    CAMERA shows/hides it; held, its options (PHOTO kinds, SELFIES, FREEZE). Photos go
    to Photos (add-only), else Files > Screenshots. A selfie, freeze or burst changes
    nothing in the game: everything is put back exactly.
  - GYRO: OFF (default) / TOUCH (aims while either thumb is down; lifting both
    freezes the view) / ALWAYS. SENS 1.0/1.5/2.0/3.0, default 1.5. Remembered.
  - NEXT WPN / PREV WPN: tap = next/previous; a 10 pt slide opens the weapon wheel at
    once; a 0.3 s hold opens it to tap. One slice per weapon (HUD icon, ammo); out of
    ammo greyed, not found faint; bottom gap cancels; the game holds still while it's
    open (music plays on); a haptic tick per slice.
  - Envelope: tap = mark read, hold = NETRICSA. USE never opens NETRICSA. BOMB shows
    the bomb count. No corner ammo row.
  - CHEAT (`sithewok`): the tray's CHEAT shows the button and switches the cheat on
    (with one of Sam's lines from the game's files: FE four, SE "Sam I am" and
    "Yeehaw"), and tapped again leaves cheat mode; held 0.5 s, CHEAT switches it off
    (grey) or on (gold); a tap does nothing.
    Typing the word toggles it (and the button). While on: JUMP held still 0.5 s =
    fly (double-tap JUMP lands), USE = noclip; small red labels under them. CROUCH
    only crouches (held behind cover, it must never change the level). The tray's
    LEVEL opens the list of the game's single-player levels (from the player's own
    data: numbered, the level's name, its file; the one being played ticked) in the
    cheat's gold; the game holds still while it's open; a tap on one goes there, the
    X or a touch off the list closes it.
    Flying and noclip end at each new level. The button is remembered; the
    cheat starts off each launch. Network games: only with the host's ALLOW CHEATS.
  - Network games: the same controls, except QUICK SAVE / QUICK LOAD (only for the
    host of a co-op game), and nothing holds the game still (wheel, menu). Selfies and
    Action Freeze are single player only; photos work.
  - HUD clear of the corners, the notch or Dynamic Island, and the home bar. Don't
    move the right-hand buttons closer to the edge for now (the owner's request).
- **Testing:** a real-engine Linux rig (real data, local only; real overlay on a
  mock UIKit), harness, iOS SDK compiles, then independent reviews and a fix pass.
  The owner tests on the device. Say plainly what wasn't tested.
- **Lean mode:** small contexts, no full dumps (grep/sed/head/tail), reuse builds.
- **Talking to the owner:** plain words, short messages, direct links, honesty about
  mistakes and untested things. A skipped question means: use a sensible default
  and say which.
