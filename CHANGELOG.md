# Changelog

All notable changes to Clawd Buddy will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.1.28] - 2026-12-04

### Changed

- **Hulk has big fists and wide arms.** The Hulk theme's hands used to
  be the same small rounded nubs as every other theme's. They are now
  big, rounded-square fists with three knuckle creases, in every pose.
  Each is about a quarter of the body's width (2.5 times the usual
  arm's), close to how the comics draw his fists against his torso.
  His arms are half as wide again as before. Both come from new
  costume parts, `fists` and `arm_width`, so any character can have
  them. Code: `_draw_fist` and `_draw_arms` in `ui/drawing.py`. Tests:
  `tests/test_drawing.py`, `tests/test_themes.py`.

## [0.1.27] - 2026-11-05

### Changed

- **A shorter README, with the details in `docs/`.** The README went from
  about 1,000 lines to a one-page overview: what the buddy does, install,
  a three-step quick start, everyday controls and links. Everything else
  moved to focused pages in `docs/`: `features.md`, `themes.md`,
  `animations.md`, `integrations.md` (hooks, every command, the signal
  protocol, the HTTP webhook), `platforms.md` and `troubleshooting.md`.
  The README's links and image now use full GitHub URLs, so they work
  on the PyPI page too, where the animated buddy never showed before.

### Fixed

- **The hooks example used an 83-minute timeout.** Claude Code hook
  timeouts are in seconds, so the documented `"timeout": 5000` let a
  stuck hook hold a session for well over an hour; the docs now use 5.
- **Docs described run-at-login as a Startup-folder script.** On Windows
  it has been a registry Run entry pointing at `clawd-buddyw.exe` for
  several releases; Platforms and Troubleshooting now say so, with the
  `reg query` to check it.
- **Other stale docs:** the command reference listed 8 themes instead of
  38, the controls table was cut in two, and the module layout in
  `CONTRIBUTING.md` predated the settings window, the webhook and the
  Windows host.

## [0.1.26] - 2026-11-04

### Added

- **Task Manager shows "Clawd Buddy" (Windows).** The buddy used to
  appear as **Python** / `pythonw.exe`, impossible to tell apart from
  any other Python program. It now runs as **`Clawd-Buddy.exe`**, with
  the buddy's name and icon in both the Processes and Details tabs, and
  as one process instead of two (the venv launcher is no longer in the
  middle). On first start the buddy copies the interpreter's
  `pythonw.exe` and the DLLs it needs into
  `<venv>\clawd-buddy-host-<hash>\`, then rewrites the copy's version
  resource and icon. The copy runs the same Python from the same
  environment. It's rebuilt when the buddy or Python is upgraded, old
  copies are removed once nothing runs from them, and a new copy must
  import the buddy successfully before it's used. If anything fails, or
  the buddy isn't installed in a venv, it runs as `pythonw.exe` as
  before. The run-at-login entry is unchanged. Code:
  `platform/_winhost.py`. Tests: `tests/test_winhost.py`, including a
  real build checked through Windows' own version-info API.

## [0.1.25] - 2026-11-01

### Added

- **`/release` for maintainers (Claude Code skill).** One command takes a
  release from `develop` to PyPI, which is where pip, pipx and `uv tool`
  install from. It works out what's left to do, so a half-finished
  release (for example tagged but never uploaded) carries on instead of
  starting over. It bumps the version and dates the CHANGELOG, runs the
  tests, merges into `main` and tags. It builds the wheel and sdist from a
  clean checkout of the tag and verifies them: every module present,
  metadata, dependencies, entry points, `twine check`, and an isolated
  `clawd-buddy --version`. Then it asks once before pushing, publishing
  with `uv publish`, creating the GitHub release and confirming that pip
  and uv can install the new version. `/release status` only reports.
  The skill lives in `.claude/skills/release/`, its helper is
  `scripts/release_tool.py`, and the decisions it makes are tested in
  `tests/test_release_tool.py`.

- **Size menu, with XL, XXL and XXXL.** The tray menu has a **Size**
  submenu: S (1×), M (1.25×), L (1.5×), L+ (2×), and the new XL (3×),
  XXL (4×) and XXXL (5×). Before, sizes were only reachable with
  Ctrl+1–4 while the buddy had focus; Ctrl+5, Ctrl+6 and Ctrl+7 now
  pick XL, XXL and XXXL. The size is remembered across restarts, and
  resizing keeps the buddy's feet where they were instead of growing the
  window from its top-left corner. XXL's 800×1040 window is the largest
  that fits a 1080p screen under a top bar; XXXL's 1000×1300 window
  hangs off the bottom of the screen, and the buddy slides up inside it
  so it stays in view, including while it's dragged.

- **Character themes.** Eight new themes dress the buddy up as
  characters: **Nemo** (orange with white, black-edged stripes), **Dory**
  (blue with a black marking and yellow fins), **Batman** (cowl ears and
  a yellow bat emblem), **Iron Man** (red armour, gold faceplate, arc
  reactor), **Hulk** (black spiky hair, purple shorts), **Spider-Man**
  (a web across the mask, blue arms), **Captain** (a star shield, red
  gloves and boots) and **Pikachu** (black-tipped ears, red cheeks).
  Besides colours, each wears a small costume drawn on top: stripes,
  ears, hair, an emblem or a web. They're listed below the classic
  palettes in the tray's Theme menu, in their own row in the settings
  window, and work with `--theme`. They're fan-made tributes, not
  affiliated with the characters' owners.

- **More characters, princesses and animals (38 themes in all).** New
  characters: **Minion** (goggles and overalls), **Wall-E** (binocular
  eyes), **Superman** (cape and S shield), **Stitch** (huge ears),
  **Kirby**, **Buzz** (purple hood, green panels) and **Deadpool** (eye
  patches). Princesses, with a face, their hair and their gown:
  **Elsa** (a braid), **Ariel**, **Belle**, **Cinderella** (a headband),
  **Snow White** (a bob and a bow), **Jasmine** and **Rapunzel** (hair
  that pools on the floor). Animals: **Panda**, **Fox**, **Cat**,
  **Tiger**, **Penguin** (a beak), **Frog**, **Bunny** and **Lion** (a
  mane). The settings window switches between Classic, Characters,
  Princesses and Animals instead of listing every theme in a row, and
  the tray's Theme menu has a submenu for each group.

- **Dock icon and app launcher (Linux).** The buddy installs a
  `clawd-buddy.desktop` launcher with a 256 px icon, and names its
  windows `clawd-buddy` instead of `app.py`. The dock now shows "Clawd
  Buddy" with the buddy icon, the buddy is in the app grid and can be
  pinned, and the dock icon's menu has Settings and Quit. Starting the
  buddy again while it runs opens its settings window instead of saying
  hello.

- **A settings window that controls everything.** The old About dialog
  is now a modern window with a sidebar and five pages. **Buddy** shows
  what the buddy is doing (a chip per working workspace) and has
  Celebrate, Bring to front, Center on screen, size, theme, reduce
  motion, workspace badges and start at login. **Sound** has the sound
  pack, volume, and quiet hours with any start and end time (the tray
  only offers presets). **Reminders** shows today's cups with a bar
  chart of recent days, plus the whole reminder schedule. **Focus** is a
  pomodoro timer with a live countdown ring, so a cycle no longer needs
  the command line. **About** has the version, links and shortcuts.
  Changes apply at once and are saved, and changes from the tray or the
  keyboard show up while it's open. It follows the desktop's light or
  dark preference. Open it by right-clicking the buddy, from the tray
  (**Settings & About…**, formerly **About…**), or with the new
  `clawd-buddy --settings [PAGE]`. The `--settings` route also works on
  desktops with no tray menu. Over HTTP the `settings` action needs
  `--http-token`, like `quit`.

### Changed

- **A new look, inspired by Codex pets.** The buddy is redrawn as a
  rounder, softer screen pet: glowing pill eyes and blush on its
  screen, nub arms and feet, and squash and stretch when it hops. A
  floating status pill above its head says what the assistant is doing
  ("Thinking…", "Needs input", "Done", "New session") in the same
  green / yellow / cyan / purple as before, and replaces the pulsing
  border. The workspace badge now sits at the front of that pill.
  Switching states crossfades the pose instead of snapping. With a
  compositor (Linux) edges are antialiased, and the buddy gets a soft
  ground shadow and a coloured glow while it reacts. Windows keeps hard
  edges, because anything translucent would blend into its colour-key
  background as a dark halo. Ctrl+2/3/4 now render at full resolution
  instead of upscaling a blurry 1x frame. The tray icon, window icon and
  README images match the new design.
- **Much lighter on the CPU.** The main loop used to redraw at 120 FPS
  all the time; it now runs at 60 FPS only while something moves
  quickly (a reaction, confetti, a transition, a drag) and at 30 FPS
  otherwise. Each frame only filters and uploads the part of the window
  that has something in it.
- **Faster hooks.** `clawd-buddy --send` / `--wave` / `--prompt-start`
  no longer import pygame, Pillow or the tray, so each hook call
  returns sooner (about 55 ms instead of 90 ms here). They also stop
  printing pygame's "pygame-ce 2.x.x" banner, which Claude Code showed
  as hook output.

### Fixed

- **The settings window could take 40 seconds to open (Linux).** Tk
  asks the input method (ibus, fcitx) for a context for every widget,
  so a busy input-method daemon stalled the window. It has no text
  fields, so it now opts out of input methods and opens in about a
  second regardless.

- **The buddy's invisible window blocked clicks (Linux).** The whole
  transparent rectangle around the buddy swallowed clicks, so it got in
  the way of menus and buttons underneath. Only the buddy itself takes
  input now (X SHAPE input region); clicks anywhere else go through to
  what's behind it. Windows already let clicks through its colour-keyed
  background.
- **The buddy couldn't be dragged near the top of the screen (Linux).**
  Window managers such as mutter keep a window inside the monitor's work
  area, and the buddy's window has room above its head for the pill,
  bubble and confetti, so the buddy itself stopped ~140 px below the top
  bar. Now, once the window can't go further, the buddy keeps following
  the pointer inside its own window, up to the top and sides of the
  screen, and the pill and bubble move below it when there's no room
  above. The window manager's limits are read per monitor from
  `_GTK_WORKAREAS_D0` (or `_NET_WORKAREA`) and double-checked after each
  drag.
- **Resizing threw the buddy into the top-left corner, where it seemed
  stuck (Linux).** After the window existed, pygame reported the
  *window's* size as the screen size, so every resize clamped the buddy
  into the top-left corner of the screen, against two edges. **Center on
  Screen** and **Bring to Front** had the same bug. The screen size now
  comes from the desktop, the buddy stays on the monitor it's on (using
  the window manager's work areas), and the clickable region is sent
  again once a resize has landed, in case the window manager worked it
  out against the old size.
- **With several Claude Code sessions, one finishing hid the others.**
  The buddy had a single "thinking" state, so the first session to stop
  sent it back to idle while the rest were still working, and pressing
  Space (or the tray's celebrate entry, or a pomodoro break) did the
  same. Each session is now tracked from its prompt to its own `Stop`,
  using the `session_id` the hooks already pipe in, which `--send` and
  `--wave` now pass along too. The buddy keeps thinking while any
  session is working. Space, the tray entry, `--test` and pomodoro
  breaks only play the celebration. The thinking pill shows a workspace
  chip for every working session, not just the last one to signal, and
  a count ("Thinking ×2"). Sessions taking turns no longer greet each
  other as new on every prompt, and a `Stop` that arrives during the
  greeting no longer gets stuck in the queue. A `Stop` without a session
  id (an older client, or `--send` typed by hand) still ends them all.
  `--status` reports `working_sessions`.
- **Release builds could pick up untracked files.** The documented
  `uv build` ran in the working tree, and hatchling packs every file that
  isn't gitignored into the sdist, so local scratch files could ship to
  PyPI. Releases are now built from a clean checkout of the tag, and the
  sdist is checked against the tag's file list. `CONTRIBUTING.md` is
  updated to match.

## [0.1.24] - 2026-10-31

### Fixed

- **Tray icon had no right-click menu on Linux.** pystray chooses its
  Linux backend at import time. Its menu-capable backends (AppIndicator,
  GTK) need PyGObject (`gi`), which isn't installed in a `uv tool`,
  `pipx` or pip venv and can't easily be built there. So pystray fell back
  to its `xorg` backend, which declares `HAS_MENU = False`: the icon
  showed up in the panel, but clicking it did nothing, and every
  tray-only setting (theme, sound, volume, quiet hours, reduce motion,
  reminders, About, Quit) was out of reach.
  - New `ui/sni.py` backend publishes the icon as a freedesktop
    **StatusNotifierItem** and its menu over **com.canonical.dbusmenu**,
    the protocols GNOME (AppIndicator extension, on by default in Ubuntu),
    KDE Plasma, Xfce, Cinnamon and others use for tray icons. The panel
    draws the menu natively, with checkmarks, radio groups, submenus and
    the disabled version label.
  - It is driven by the same `pystray.Menu` that `tray.py` already
    defines, so the menu is still declared once for all platforms.
    Menu ids are keyed by item, so they stay stable when items like
    *I drank water* or *Stop Pomodoro* appear and disappear. The menu is
    re-checked every second and the panel is told when it changes.
  - Uses **jeepney** (pure Python, no compiled code, no `gi`), added as
    a Linux-only dependency.
  - Chosen automatically only when pystray's backend can't show a menu
    and a StatusNotifierItem host is running. A menu-capable pystray
    backend (e.g. a system PyGObject), an explicit `PYSTRAY_BACKEND`, and
    Windows are all left unchanged. `--fg` logs which tray is in use.
  - Re-registers automatically if the panel restarts (GNOME Shell reload,
    extension toggled).
  - Verified on Ubuntu 26.04 / GNOME 50 with the real app. The watcher
    accepts the item, and GNOME Shell calls `GetAll`, `GetLayout`,
    `GetGroupProperties` and `AboutToShow`. Clicks over D-Bus toggle
    Reduce Motion, switch themes and quit, with checkmarks updating
    afterwards. The panel drops the icon about 0.5 s after Quit.

## [0.1.23] - 2026-10-31

### Fixed

- **Black rectangle around the buddy on Linux (Ubuntu / GNOME).** X11
  has no colour-key transparency like Windows' `LWA_COLORKEY`, so the
  Linux window was an opaque 200×260 box painted with the theme's
  `bg_fill`. The idea was that it would blend into a dark panel. On
  GNOME (Ubuntu 22.04+, including 26.04 on Wayland via XWayland) there
  is no panel behind the buddy, only the desktop, so a solid black
  rectangle (or a coloured one for other themes) showed around it.
  - The window is now created with a **32-bit ARGB visual** whenever a
    compositing manager is running (`_NET_WM_CM_Sn` has an owner, which
    is always the case for XWayland under GNOME Shell / Mutter and for
    KDE, Xfce with compositing, picom, etc.). The background is cleared
    to fully transparent each frame, so only the buddy itself is drawn.
  - Two SDL settings make this work, and both are set automatically
    before the window is created:
    `SDL_VIDEO_X11_WINDOW_VISUALID` picks the ARGB visual, and
    `SDL_FRAMEBUFFER_ACCELERATION=0` makes SDL use the native X11
    framebuffer. Without the second one, SDL draws through an OpenGL
    texture whose format has no alpha, and the window stays opaque even
    with the right visual. Values you export yourself are respected.
  - Frames are **premultiplied** before reaching the window, because X11
    compositors read the alpha channel as premultiplied. This keeps the
    semi-transparent attention border, `!` and thinking dots at the
    right brightness. It also means `Ctrl+2/3/4` scaling has no dark
    fringes.
  - **Graceful fallback:** the app checks the window surface it actually
    got, not just what it asked for. With no compositor, no 32-bit
    visual, or a non-X11 SDL driver, the buddy keeps the previous
    themed `bg_fill` background. A compositor-less ARGB window would
    show solid black, which is worse. Windows is unchanged (colour-key).
  - Launching with `--fg` prints `[buddy] Transparency: per-pixel alpha
    (visual 0x…)` when the transparent window is active.
  - Known limitation: the transparent area around the buddy still
    receives mouse clicks (as the opaque box did before), so you can't
    click *through* it to whatever is underneath.

## [0.1.22] - 2026-10-10

### Added

- **Tray → Center on Screen.** New right-click menu entry that moves the
  buddy to the middle of the screen — a one-click way to find it if it
  has been dragged to an awkward spot or a monitor was disconnected.
  Complements *Bring to Front* (which re-asserts z-order); centering
  uses the window's current size, so it stays centered at whatever scale
  (`Ctrl+2/3/4`) you're using.

### Changed

- **Bigger, sharper tray icon.** The buddy silhouette used only ~40×40
  of its 64×64 canvas, so after Windows shrank it to tray size (~16–24px)
  it looked noticeably smaller than neighbouring tray icons. It now fills
  the frame (2px margin) and is drawn 4× oversized then downsampled, so
  edges stay smooth at small sizes. The taskbar / Alt-Tab and About-dialog
  icons share the same image and get the same improvement.

### Fixed

- **Buddy invisible on scaled Windows 11 displays ([#1]).** On a display
  set to 125–200% scaling (the Windows 11 laptop default), the buddy
  process ran DPI-*virtualized*: `GetSystemMetrics` reported a
  shrunk logical screen (e.g. 800px tall at 150%) while
  `SHAppBarMessage` kept reporting the taskbar in physical pixels
  (top ≈ 1152). The initial-position math then placed the window ~120px
  **below** the logical screen — the process was alive and played its
  notification sound, but the window rendered nowhere on screen, and
  neither `--top` nor the tray's *Bring to Front* could recover it.
  - The GUI process now declares **Per-Monitor-v2 DPI awareness** at
    startup (before any screen metric is read or window is created), so
    screen and taskbar coordinates share one physical pixel space.
    Graceful fallback ladder — Per-Monitor-v2 → Per-Monitor (shcore) →
    System-DPI — covers older Windows; a total failure is non-fatal.
  - Initial placement is now **clamped fully on-screen** as a second
    line of defence: even if DPI awareness cannot be applied, or the
    taskbar rectangle is unavailable (auto-hidden bar, shell API
    failure), the window can no longer land off-screen. When no usable
    taskbar rect is found it anchors to the screen bottom with a margin.
  - Because `raise_window`'s off-screen recovery reuses this same
    clamped position, `--top` and *Bring to Front* now reliably snap a
    mis-positioned buddy back into view.

[#1]: https://github.com/ramymagdy-rm/clawd-buddy/issues/1

## [0.1.21] - 2026-06-06

### Added — Milestone 7: multi-session aware

- **Workspace badge.** When several Claude Code sessions (or any
  labelled senders) drive the same buddy, a small one-letter badge
  appears above the buddy's left shoulder showing **which workspace
  last signaled** — the answer to "three sessions are running; who
  just asked for permission?".
  - The label is derived automatically from the Claude Code hook
    payload's `cwd` (directory basename — `C:\dev\api` → `api`); an
    explicit `--workspace LABEL` flag overrides. Both path separator
    conventions are handled regardless of host OS.
  - Every outgoing signal now carries the label (celebrate, wave,
    prompt-start, message, drank, pomodoro — all of them), and the
    dispatcher records it before routing, so the TCP and HTTP
    transports behave identically. A webhook caller can badge its
    signals too: `{"action": "wave", "workspace": "ci"}`.
  - **Self-suppressing:** the badge only renders once a *second*
    distinct workspace signals in the current run — single-session
    users see zero change.
  - Visible while the buddy is thinking (session actively running)
    and for 8 seconds after the last labelled signal.
  - Each workspace gets a **stable color** (crc32 → 8-color palette,
    consistent across restarts); the badge letter is the label's
    first character, uppercased.
  - New tray toggle **Workspace Badge** (default on, persisted as
    `workspace_badge` in `config.json`). Disabling hides the badge
    but keeps recording, so re-enabling mid-session shows correct
    data.
- **`--status` payload** gains a `workspace` block: `label`, `ts`
  (when that label last signaled), `seen_count` (distinct workspaces
  this run), and `badge_enabled`.

### Changed

- `clawd-buddy` signal invocations now read the Claude Code hook JSON
  from stdin for **every** signal flag (previously only
  `--prompt-start` did) so Stop / PermissionRequest hooks contribute
  their `cwd` to the badge. Interactive (TTY) invocations are
  unaffected — stdin is still skipped.
- Workspace labels arriving over IPC/HTTP are sanitised (non-strings
  rejected, control characters stripped, capped at 24 chars); garbage
  never erases a previous good label.

## [0.1.20] - 2026-06-06

### Added — Milestone 6: driven by anything

- **HTTP webhook listener.** `clawd-buddy --http-port 8787` makes the
  running buddy also accept signals over HTTP on localhost:
  `POST /signal` takes the same JSON payloads as the TCP protocol
  (`{"action": "wave"}`, `{"action": "message", "text": "ci green"}`,
  …) and `GET /status` returns the same snapshot as `--status`. The
  webhook is a pure transport over the existing dispatch path, so
  every current and future action works over HTTP automatically —
  GitHub Actions, n8n, IFTTT, or a plain curl can now drive the buddy.
  - Opt-in only (no flag ⇒ no listener) and binds `127.0.0.1`
    exclusively — this is a localhost convenience surface, not an
    internet-facing API.
  - Optional `--http-token TOKEN` requires
    `Authorization: Bearer TOKEN` on every request.
  - The `quit` action is rejected over HTTP (403) unless a token is
    configured — no unauthenticated curl-able kill switch.
  - Request bodies are capped at 64 KB and always drained before
    responding (a Windows client would otherwise see the connection
    abort instead of the error status).
- **Pomodoro mode.** `clawd-buddy --pomodoro 25/5` starts a work/break
  cycle on the running buddy (minutes, 1–180 each). The buddy
  celebrates when a break starts ("Break time!" bubble) and waves when
  it's time to get back to work ("Back to work!"), repeating until
  `clawd-buddy --pomodoro-stop`, the tray's **Stop Pomodoro** entry
  (visible only while a cycle runs), or buddy exit.
  - Transitions ride the normal celebrate/wave channels, so volume,
    quiet hours, and reduce-motion apply with no special cases.
  - Wall-clock deadlines with M4.3-style catch-up: a tick arriving
    late (laptop suspend) fires the missed transition immediately and
    the next phase still ends on the originally scheduled boundary.
    A machine asleep through 48+ transitions stops the cycle instead
    of replaying it.
  - In-memory only — a pomodoro is a session-scoped ritual and does
    not survive a buddy restart.
- **`--status` payload** gains two blocks: `pomodoro` (`active`,
  `phase`, `remaining_seconds`, `cycles`, `work_seconds`,
  `break_seconds`) and `http` (`enabled`, `port`).
- **New IPC actions** `pomodoro_start` (optional `work_seconds` /
  `break_seconds`, validated, 25/5 defaults) and `pomodoro_stop` —
  available over both TCP and the new HTTP transport.

### Changed

- The Windows detached-process respawn forwards `--http-port` /
  `--http-token`, so the webhook works on default (non-`--fg`)
  launches.
- Durations arriving over IPC are re-validated in the state layer
  (60 s–3 h bounds, garbage falls back to 25/5) — raw payloads are
  untrusted input.

## [0.1.19] - 2026-05-25

### Added — Milestone 4.1: drinking history

- **Persistent cup counter.** Every `drink_acknowledged` path
  (Space, tray **I drank water**, About-window "I drank water now"
  button, `--drank` IPC) now increments `cups_today` and persists
  the new snapshot. The count is independent of the reminder
  firing — manual drinks count too.
- **Cross-platform data directory.** History lives in
  `~/.clawd-buddy/history.json` (`C:\Users\<name>\.clawd-buddy\`
  on Windows, `~/.clawd-buddy/` on Linux). New
  `clawd_buddy.history` module owns the path resolution,
  validation, and atomic write — settings (`config.json`) stay in
  the existing platform config dir; runtime data lives next to
  the home directory where it's easy to back up / sync.
- **Day rollover.** Crossing local midnight closes out the
  in-progress day into a `recent_days` tail (newest first, capped
  at 7 entries) and resets the count. Detected lazily on every
  `update()` tick and on every `drink_acknowledged` so the
  display is always correct without a real timer thread. Empty
  days (zero acks) are skipped so an idle day doesn't pollute
  the history list with a zero row.
- **About → Reminders tab** now shows two new lines at the top:
  a bold "**3 cups today**" headline (with singular/plural
  handling) and a "Recent days: 6 · 5 · 7 · 4" tail. Both
  refresh on the existing 1 Hz tick and update immediately when
  you click the **I drank water now** button. The Drank-now
  button is no longer gated on the reminder being enabled —
  manual logging works either way.
- **`--status` payload** gains three fields under `reminder`:
  `cups_today` (int), `today_date` (the YYYY-MM-DD that count
  belongs to, or `null` before the first ack), and
  `recent_days` (list of `{date, count}`, newest first).

### Changed

- `BuddyState.__init__` accepts new keyword arguments
  `cups_today`, `cups_today_date`, `recent_days`, and
  `history_save_fn`. The first three are the seed values app.py
  reads from `history.load_history()` on startup; the last is
  the testing seam (parallel to `clock` and `now_min_fn`) that
  production wires to `history.save_history`.
- `BuddyState.drink_acknowledged()` calls
  `_roll_history_day_if_needed()` before incrementing
  `cups_today`, then hands the new snapshot to the persistence
  layer. `BuddyState.update()` calls the same roll-check every
  frame so a buddy that's been idle past midnight reports the
  correct count without waiting for the next ack.
- Persistence failures (corrupt mount, no write permission, etc.)
  are non-fatal and log a single warning line — the in-memory
  count survives, the file is just stale until the next ack
  lands. Matches `config.save_config`'s "log and continue"
  contract.

### Documentation

- `.ai/decisions/2026-05-25-milestone-4.1-drinking-history.md`
  — design rationale covering the settings-vs-data split, why
  we count acks (not slot fires), the lazy day-rollover model,
  the YYYY-MM-DD on-disk format, and the `history_save_fn`
  injection seam.
- `README.md` — new **Drinking history** section under the M4
  block; `--status` example shows the three new fields.
- `.ai/feature-map.md` — three new M4.1 rows.
- `.ai/roadmap.md` — M4.1 marked shipped.

## [0.1.18] - 2026-05-25

### Changed — Milestone 4.3: scheduled water reminders

The water reminder switched from **"every N from the last drink"** to a
**wall-clock schedule**. A new `Start reminders at` HH:MM scroll in the
Reminders tab sets the daily anchor; reminders then fire at
`anchor, anchor+interval, anchor+2*interval, …` for the rest of the
local day. Example: anchor 09:00, interval 1 h ⇒ reminders at 09:00,
10:00, 11:00, … until end-of-day, restarting at 09:00 tomorrow.

- **New control:** *Start reminders at* HH:MM combobox (same widget
  shape as the quiet-hours scrolls, 30-min steps). Sits between the
  interval and sound pickers in the Reminders tab.
- **Same interval presets** (`30 min` / `1 h` / `1.5 h` / `2 h` /
  `4 h`) — kept from M4.2 as the natural set of "every-N" choices.
- **Drinking ack no longer shifts the schedule.** Pressing Space (or
  using the tray "I drank water" entry, or `--drank`) dismisses the
  current alarm only — the next slot still fires on time, even if
  the user drinks 30 seconds after the alarm.
- **Quiet hours still silence slots inside the window.** The slot
  tracker advances silently through them, so on exit the next *future*
  slot is what fires (not every slot they were meant to sleep through).
- **Missed slots are caught up.** If the buddy hadn't ticked yet when
  a slot's wall-clock time passed (e.g. enabled at 07:30, next tick at
  08:30 with anchor 08:00), the missed slot fires on the next tick
  rather than being silently skipped.
- **Config schema** gains `reminder.anchor_minute` (minutes-from-
  midnight, default 480 = 08:00). Out-of-range / non-int values fall
  back to the default; existing configs without the key continue to
  load with the 08:00 default — no migration needed.
- **`--status` payload** `reminder` block gains an `anchor` field
  (HH:MM string).

### Documentation

- `.ai/decisions/2026-05-25-milestone-4.3-scheduled-reminders.md` —
  design note covering why the schedule moved from elapsed-since-
  drink to wall-clock slots, the slot-tracker dedup model, and the
  three subtle edge cases (catch-up after a late tick, quiet-hours
  slot consumption, drink-ack doesn't shift schedule).
- `README.md` — Water-reminder section gains a "Start reminders at"
  row; quiet-hours wording updated to reflect "silence slots inside
  the window" rather than "interval doesn't accumulate".
- `.ai/feature-map.md` and `.ai/roadmap.md` — new Milestone 4.3 row
  marked shipped.

## [0.1.17] - 2026-05-25

### Changed — Milestone 4 polish

- **Interval picker is now a scrolling dropdown**, matching the
  quiet-hours selectors. The previous radio group occupied five rows
  for a single setting; replacing it with a `ttk.Combobox` (positioned
  directly under the **Remind me to drink water** checkbox) makes the
  Reminders tab visually uniform — every configurable value now uses
  the same widget shape. Behaviour is unchanged: same five presets
  (`30 min` … `4 h`), same save-on-change semantics, same fallback to
  1 h when a config drifts off-preset.

### Added

- **Main-window taskbar icon is the buddy silhouette**, not the
  default pygame/Python feather. Same procedural icon already used by
  the system tray and the About dialog — surfaced through a new
  `make_buddy_icon_surface()` helper in `clawd_buddy.ui.about` that
  converts the existing PIL icon into a `pygame.Surface` via
  `pygame.image.frombytes`. Failures are non-fatal (cosmetic-only):
  startup logs a single line and continues.

### Documentation

- `.ai/decisions/2026-05-25-milestone-4-ui-polish.md` — small design
  note covering why the interval moved to a Combobox (visual uniformity
  with quiet hours, single source of truth via label helpers) and why
  the pygame window icon is built by re-routing the existing PIL icon
  through `frombytes` rather than redrawing in pygame primitives.
- `.ai/feature-map.md` — two new rows for the interval combobox and
  the pygame window icon.
- `.ai/roadmap.md` — new **Milestone 4.2 — UI polish** entry marked
  shipped.

## [0.1.16] - 2026-05-25

### Added — Milestone 4: Wellness nudges

- **Water-drinking reminder.** The buddy can now nudge you to drink
  water on a configurable schedule. Off by default — opt in via the
  system-tray **Water Reminder** toggle or the new About-window
  **Reminders** tab.
  - **Interval**: pick one of `30 min`, `1 h`, `1.5 h`, `2 h`, `4 h`.
  - **Distinctive sound**: a high-pitched water-drop bell (default),
    a calmer two-bell chime, a square-wave triple-beep, or off.
  - **Acknowledge with Space** while the reminder is firing. Space
    keeps its old "test celebration" meaning when no alarm is active
    — the binding is mode-aware. The tray menu also surfaces an
    "I drank water" entry whenever an alarm is up.
  - **Quiet hours** independent from the M3 notification quiet-hours
    — default 23:00–08:00. Inside the window the timer doesn't
    accumulate, so a user wakes up to a full interval rather than a
    7am water-spam.
  - **Reminder bubble** ("Drink water!") appears above the buddy
    while the alarm is active, and survives a `--message` ping
    expiring (the user's bubble takes precedence briefly, the
    reminder text returns when their bubble clears).
- **Tabbed About dialog.** The existing card moved into an **About**
  tab; the new **Reminders** tab is the rich editing surface
  (enable, interval, sound, quiet-hours start/end via 30-min HH:MM
  comboboxes, a live countdown, and a "Drank now" button).
- **`drank` IPC action** + **`--drank` CLI flag**. External tools
  (smart bottles, wrist macros, scripts) can acknowledge the
  reminder remotely. Fire-and-forget — exits 0 on delivery, 1 if no
  buddy is listening.
- **`--status` payload** gains a `reminder` block: `enabled`,
  `interval_seconds`, `sound`, `quiet_hours` (null or HH:MM dict),
  `active`, `seconds_until_next` (null when the reminder is
  disabled; 0 when an alarm is firing; positive otherwise).

### Changed

- `BuddyState.__init__` accepts five new keyword arguments
  (`reminder_enabled`, `reminder_interval`, `reminder_sound`,
  `reminder_quiet_start`, `reminder_quiet_end`); defaults preserve
  pre-M4 behaviour (reminder off; if turned on, 1h interval with
  23:00–08:00 quiet hours).
- `BuddyState.update()` calls a new `_tick_reminder` once per frame.
  Cheap when disabled — single bool check + return — so users who
  haven't opted in pay almost nothing.
- `clawd_buddy.ui.sound` adds a `REMINDER_SOUNDS` registry (`water`
  / `chime` / `beep`), a `REMINDER_BASE_VOLUME` constant, and an
  `init_reminder_sounds(user_volume)` builder. `apply_volume()`
  takes a new `reminder_sounds=` keyword so the water drop respects
  the volume slider too.
- `clawd_buddy.config` exposes `REMINDER_INTERVALS`,
  `REMINDER_INTERVAL_LABELS`, and load/save helpers under a
  `reminder` sub-dict (clusters the prefs and makes a "settings
  reset" trivial later).
- System-tray menu gains a top-level **Water Reminder** checkmark
  toggle and a conditional **I drank water** entry that only
  appears while an alarm is active.
- The About menu item is now labelled **About…** to hint at the
  richer dialog content.

### Documentation

- `.ai/decisions/2026-05-25-milestone-4-wellness-nudges.md` — design
  rationale covering the resume-thinking-style flag flow, why
  reminder quiet-hours are separate from M3's, the bubble-overlay
  reuse for the visual cue, the play-time vs trigger-time sound
  gate, and the schema decision to cluster reminder prefs under a
  `reminder` sub-dict.
- `README.md` — new **Water reminder** section; tray menu list
  updated; CLI reference includes `--drank`; `--status` example
  shows the new `reminder` block.
- `.ai/feature-map.md` and `.ai/roadmap.md` — M4 marked shipped.

## [0.1.15] - 2026-05-25

### Fixed — thinking animation no longer drops after an attention cue

- The buddy used to fall back to **idle** once a wave (yellow border)
  or a greet animation cleared, even if Claude was still working.
  `BuddyState` now tracks a `_resume_thinking` flag set when a wave or
  greet preempts thinking — the flag survives chained reactives and
  is cleared by `celebrate` (`Stop` ends thinking) or explicit
  `end_thinking`. Result: thinking now resumes after every wave /
  greet until the next `Stop` arrives, matching what users expected
  during a long permission-heavy session.

### Added — Milestone 3: Comfortable & accessible

- **Reduce Motion toggle** (system-tray menu). When checked, drawing
  skips bobbing, limb swings, confetti, and ambient pupil / mouth
  animation. The attention border and notification sounds stay —
  per the roadmap's accessibility goal ("border + sound only, no
  bobbing/confetti"). Persists in `config.json` under `reduce_motion`.
- **Volume submenu** (system-tray → **Sound** → **Volume**). Discrete
  `0% / 25% / 50% / 75% / 100%` steps multiply each pack's per-event
  base level. Picking a step previews the celebrate sound at the new
  volume. Stored as a float under `volume` in `config.json` so a
  future continuous slider can read the same file.
- **Quiet Hours submenu** (system-tray → **Sound** → **Quiet Hours**).
  `Off` plus five preset night windows (21:00–08:00, 22:00–08:00,
  23:00–07:00, 23:00–08:00, 00:00–09:00). When the local time falls
  inside the window, every notification sound is muted — animations
  still play (quiet hours are about audio comfort, not hiding the
  visual signal). Schedule wraps across midnight. Stored under
  `quiet_hours: {start, end}` (minutes-from-midnight) in
  `config.json`; omitted entirely when disabled.
- **`--status` payload** gains three fields: `reduce_motion` (bool),
  `volume` (float, 3-decimal rounded), and `quiet_hours` (either
  `null` or `{"start": "HH:MM", "end": "HH:MM"}` — the HH:MM strings
  are easier to read at a glance than minute offsets).

### Changed

- `BuddyState.__init__` accepts new keyword arguments `reduce_motion`,
  `volume`, `quiet_start`, `quiet_end`. Defaults preserve current
  behaviour (motion on, volume 1.0, quiet hours disabled). Setters
  (`set_reduce_motion`, `set_volume`, `set_quiet_hours`) clamp and
  validate the same way the constructor does.
- `BuddyState._volume_changed` is a new dirty flag (mirrors the
  `_scale_changed` pattern) — the main loop watches it and re-applies
  the per-pack volume to every cached `pygame.mixer.Sound` so the
  mixer stays single-threaded.
- `clawd_buddy.ui.sound` exposes `apply_volume(sounds_by_pack, vol)`
  and `BASE_VOLUMES`. `init_sounds()` now takes a `user_volume`
  keyword and applies it once before returning, so first-frame
  playback already respects the saved preference.
- `clawd_buddy.config` adds `load_saved_reduce_motion` /
  `save_reduce_motion_pref`, `load_saved_volume` / `save_volume_pref`,
  `load_saved_quiet_hours` / `save_quiet_hours_pref`, plus public
  `VOLUME_STEPS` and `QUIET_HOURS_PRESETS` tables used by the tray.

### Documentation

- `.ai/decisions/2026-05-25-milestone-3-comfortable-and-accessible.md`
  — design note covering the resume-thinking flag, the
  reduce-motion scope ("border + sound only"), why volume + quiet
  hours live in submenus (no native pystray slider), why quiet hours
  gate at *play* time rather than at *trigger* time, and the
  `_in_quiet_window` wraparound math.
- `README.md` — new **Comfort & accessibility** section; tray menu
  list updated; `--status` example updated with the three new
  fields.
- `.ai/feature-map.md` and `.ai/roadmap.md` — M3 entries marked
  shipped.

## [0.1.14] - 2026-05-24

### Added — Milestone 2: Buddy speaks

- **`--message "TEXT"` CLI flag** — show a small speech bubble above
  the running buddy for ~3 seconds. The bubble is **independent of the
  buddy's animation mode** — it coexists with idle, thinking, greeting,
  celebrate, and wave — so anything (scripts, CI jobs, other tools) can
  pop a short status ping without preempting an in-flight animation.
  Word-wrapped to two lines max, truncated with an ellipsis past that.
  Sending a new message replaces the current one. Pass `""` to dismiss
  any active bubble immediately.
- **`--status` CLI flag** — print the running buddy's state as JSON and
  exit. Fields: `version`, `pid`, `port`, `mode`, `queue_depth`,
  `last_session_id`, `last_action`, `last_action_ts`, `theme`,
  `sound_pack`, `topmost`, `bubble_text`. Exit code 1 if no buddy is
  listening on the port — this is now the recommended "is the buddy
  alive?" probe, replacing the older "try `--send` and check the exit
  code" hack.
- **`message` socket action** — same payload as `--message`, fire-and-
  forget, slots into the existing JSON-over-TCP protocol.
- **`status` socket action** — the first **request/response** action on
  the buddy's protocol. The server writes the JSON snapshot back on the
  same socket before closing; every other action stays fire-and-forget.
- **`request_status()` client helper** in `clawd_buddy.ipc` — the
  request/response twin of `send_signal()`. Returns the parsed dict or
  `None` if no buddy is listening.

### Changed

- `BuddyState` gains a small surface for the new features: `bubble_text`
  / `_bubble_expiry` for the speech bubble, `last_action` /
  `last_action_ts` populated by `dispatch_action`, and a `topmost`
  mirror written by the main loop so `--status` can report it without
  the IPC layer reaching into pygame / windowing code. `update()` now
  also clears expired bubbles each frame.
- `dispatch_action` now records every dispatched action on `state`
  (unknown actions are recorded as `celebrate`, matching the existing
  backward-compat fall-through). `KNOWN_ACTIONS` gains `message` and
  `status`.

### Documentation

- `.ai/decisions/2026-05-24-milestone-2-buddy-speaks.md` — full design
  rationale (bubble-as-overlay vs reactive mode, request/response
  protocol convention, truncation strategy, deferred alternatives).
- `README.md` updated: new **Speech bubble** animation section, new
  CLI reference rows for `--message` / `--status`, **Signal protocol**
  section now documents the `status` request/response.
- `.ai/feature-map.md` and `.ai/roadmap.md` — M2 entries marked
  shipped.

## [0.1.13] - 2026-05-24

### Removed

- **`FEATURES/SUGGESTIONS.md`** — pre-Clawd-Buddy planning notes for a
  separate "general-purpose dev assistant" concept that never matched
  this project's direction. Planning has lived under `.ai/roadmap.md`
  since v0.1.11; the orphaned file was just confusing. No code or
  packaged artefact is affected — `FEATURES/` was never included in the
  wheel.

## [0.1.12] - 2026-05-24

### Changed — Internal: app.py decomposed into modules

The previously-monolithic `src/clawd_buddy/app.py` (1879 lines) has been
broken into focused, independently-importable modules. **No user-visible
behaviour changes** — every CLI flag, hook, animation, theme, and sound
pack works identically. The new layout:

```text
src/clawd_buddy/
├── app.py          # main() orchestration (300 lines)
├── constants.py    # WIN_W/WIN_H/FPS/TKEY/SOCK_HOST/SOCK_PORT
├── state.py        # BuddyState state machine + mode constants
├── cli.py          # argparse setup + stdin hook reader
├── config.py       # ~/.config/clawd-buddy persistence
├── ipc.py          # socket protocol + dispatcher + send_signal client
├── ui/
│   ├── themes.py   # THEMES registry + helpers
│   ├── sound.py    # procedural PCM generators + pack registry
│   ├── drawing.py  # rounded_rect + draw_buddy
│   ├── about.py    # About dialog + shared buddy icon
│   └── tray.py     # pystray icon + right-click menu
└── platform/
    ├── __init__.py # cross-platform facade
    ├── _windows.py # Win32 ctypes impl
    └── _linux.py   # X11 / XDG impl
```

### Added — Extensive unit tests

Test count grew from 32 to 211 (179 new tests across the new modules).
Coverage now includes:

- **`tests/test_themes.py`** — registry shape, required-key invariants,
  RGB validity for every theme.
- **`tests/test_sound.py`** — PCM length / framing / envelope behaviour,
  per-pack non-empty output, celebrate ≠ wave per pack.
- **`tests/test_drawing.py`** — smoke tests for every mode + theme +
  blink combination; confetti lifecycle verified.
- **`tests/test_config.py`** — round-trip, atomic write, legacy `sound:
  bool` migration, schema rejection of unknown values.
- **`tests/test_ipc.py`** — `parse_message` and `dispatch_action`
  exhaustive coverage, end-to-end round-trip on an ephemeral port.
- **`tests/test_cli.py`** — every CLI flag, `--version` exit code,
  `read_hook_stdin` TTY / JSON / malformed handling.
- **`tests/test_platform.py`** — facade dispatch, OS-specific
  `get_bg_fill` behaviour, stub fallback for unsupported platforms.
- **`tests/test_about_and_tray.py`** — buddy icon image shape /
  non-blank, `_ABOUT_DIALOG_OPEN` reentrancy guard, tray log path.

### Documentation

- `.ai/decisions/2026-05-24-app-decomposition.md` — rationale for the
  module layout (concern grouping vs flat, `platform/` shadowing
  consideration, conditional impl import).
- `README.md` Architecture section now references the new module
  layout instead of "everything is in app.py".

## [0.1.11] - 2026-05-24

### Added — Milestone 1: Full session arc

- **Greeting animation** on the first prompt of a new Claude Code session.
  Soft cyan border, smaller happy arc eyes, a friendly hello with the
  right arm, ~1.8s. De-duplicated by Claude Code's `session_id` (passed
  via the hook's stdin JSON), with a 30-minute idle fallback when no id
  is available.
- **Thinking animation** while the assistant is responding — between
  `UserPromptSubmit` and the next `Stop`. Soft purple border with a
  gentler pulse, pupils that sweep upward, and three pulsing dots above
  the head. Holds indefinitely with a 10-minute safety cap.
- **`--prompt-start`** CLI flag — the single wiring point users add for
  the new `UserPromptSubmit` hook. Encapsulates the greet-if-new-session
  behavior together with starting the thinking animation. Reads
  `session_id` from piped JSON on stdin when run as a Claude Code hook
  command.
- **`--session-id ID`** CLI flag — composable override for
  `--prompt-start`'s session id (useful for scripting and tests).
- **Queued reactions** — incoming signals during an active animation are
  now queued (FIFO, capped at three) instead of being silently dropped.
  Previously a `PermissionRequest` arriving mid-celebrate was lost.
- **Unit-test suite** (`tests/test_buddy_state.py`, 32 tests) covering
  the state machine, queue semantics, preemption rules, session-greeting
  dedup, and the thinking safety cap. `pyproject.toml` gains a
  `[tool.pytest.ini_options]` block with `pythonpath = ["src"]` so
  `pytest` works without an editable install. New `pytest` dev
  dependency under `[project.optional-dependencies]`.

### Changed

- `BuddyState` is now a small state machine with explicit ambient
  (`idle`, `thinking`) vs. reactive (`celebrating`, `waving`,
  `greeting`) modes. Transitions go through a single `_request()`
  dispatcher that handles preemption (celebrate/wave/greet preempt
  thinking) and queueing (reactive-during-reactive is queued, not
  dropped). The public `trigger()` / `wave()` API is unchanged — they
  are now thin wrappers around `_request()`.
- `BuddyState.__init__` accepts an optional `clock` callable for
  deterministic time in tests.
- Socket protocol gains four new actions: `prompt_start`, `greet`,
  `thinking_start`, `thinking_end`. The existing `celebrate`, `wave`,
  `raise`, and `quit` actions are unchanged.

### Documentation

- `README.md` updated: new hook wiring section (`UserPromptSubmit`),
  new Animations entries for *Greet* and *Thinking*, updated signal
  protocol diagram, CLI reference, and queue note.
- `.ai/decisions/2026-05-24-milestone-1-session-arc.md` — full design
  rationale for the milestone (mode taxonomy, queue cap, session-greet
  heuristic, deferred audio decision).
- `.ai/feature-map.md` — feature ↔ milestone ↔ code ↔ tests ↔ decision
  map kept in sync with this release.
- `.ai/brainstorming/2026-05-24-1706-brainstorm.md` — source of M1's
  three feature decisions.

## [0.1.10] - 2026-05-24

### Added

- **`--version` CLI flag** — `clawd-buddy --version` prints the package
  version (e.g. `clawd-buddy 0.1.9`) and exits. Powered by argparse's
  built-in version action.
- **Tray version label + About dialog** — a disabled `Clawd Buddy vX.Y.Z`
  label sits above a clickable **About** entry, which opens a small
  tkinter popup with version, description, author, license, and a
  clickable repo link.
- **`__version__` on the package** — `from clawd_buddy import __version__`
  exposes the version string, sourced from `importlib.metadata` so
  `pyproject.toml` stays the single source of truth (with a `0.0.0+source`
  fallback for raw source-tree runs).
- **`.bumpversion.toml`** at the repo root — `bump-my-version` config that
  bumps `pyproject.toml`'s `version` field. Configured with
  `commit = false`, `tag = false`, `allow_dirty = true` so the tool
  edits files only; commits, tags, and merges stay in your hands. See
  the updated **Releasing** section of `CONTRIBUTING.md` for the new flow.

## [0.1.9] - 2026-05-24

### Added

- **Notification sound packs** — pick the audio style from a new tray
  **Sound** submenu. Four packs ship out of the box, plus an **Off** entry:
  - `Fanfare` — motivational achievement: ascending C-major arpeggio that
    lands on a full triad chord (celebrate) + warm two-note doorbell call
    (wave).
  - `Chime` — peaceful bell tones (fundamental + harmonics with
    exponential decay).
  - `Retro` — 8-bit square-wave coin-pickup flourish.
  - `Minimal` — single short soft pip.
- **Click-to-preview**: picking a pack from the submenu plays the
  celebrate sound immediately so you can audition options without waiting
  for the next event.
- **Pulsing attention border** around the buddy body during attention
  states: bright **green** while celebrating, warm **yellow** while
  waving. Colors are fixed across all 8 themes so the meaning stays
  consistent.

### Changed

- **Config key.** Sound preference now lives under
  `config.json` ⇒ `{"sound_pack": "fanfare" | "chime" | "retro" |
  "minimal" | "off"}`. The previous `{"sound": true|false}` key is
  auto-migrated on first run (`false → "off"`, `true → "fanfare"`) and
  dropped from the file.

### Notes

- Audio init is best-effort: on headless machines or sessions with no
  audio device, the buddy logs a one-line warning and runs silently —
  the visual attention border still works.
- All pack PCM is synthesized at startup with `pygame.mixer` (raised-cosine
  envelopes, stereo int16); no audio files are bundled. Adding a new pack
  is a matter of registering two PCM-builder functions in `SOUND_PACKS`.

## [0.1.6] - 2026-04-19

### Added

- Six new color themes for a total of **8**: `dracula`, `monokai`, `nord`,
  `gruvbox`, `solarized`, and `sunset` alongside the existing `dark` and
  `light`
- Tray **Theme** submenu lists all 8 themes as radio items; the active theme
  is checked
- Per-theme Linux background (`bg_fill`) — every theme now tints the X11
  window to match, instead of only dark vs light
- **Theme is remembered between launches.** The last-selected theme is
  persisted to `%APPDATA%\clawd-buddy\config.json` on Windows and
  `$XDG_CONFIG_HOME/clawd-buddy/config.json` (fallback
  `~/.config/clawd-buddy/config.json`) on Linux. Both the tray submenu and
  an explicit `--theme` CLI flag update the saved value.

- `--quit` CLI flag and matching `quit` socket action so a running buddy can
  be stopped cleanly even when the tray icon isn't visible
- Tray thread now logs any startup crash to
  `%TEMP%\clawd-buddy-tray.log` (Windows) or `/tmp/clawd-buddy-tray.log`
  (Linux) — previously a tray exception died silently in the daemon thread
  and left the buddy visible without a menu

### Changed

- `--theme` CLI flag accepts all 8 theme names (`choices` expanded)
- Module docstring and argparse epilog document the new themes
- Runtime theme switching is now **tray-only**: pick a theme from the
  system-tray **Theme** submenu. The launch-time `--theme` flag still works.

### Removed

- Keyboard leader shortcut `Ctrl+T, <1-8>` for switching themes (never fired
  reliably because it required the buddy window to have OS keyboard focus)
- `--theme-timeout` CLI flag (no longer applicable without the leader key)

## [0.1.5] - 2026-04-18

### Added

- `--top` CLI flag to re-assert always-on-top on a running buddy
- "Bring to Front" tray menu entry (right-click tray icon)
- `raise` socket action for programmatic z-order recovery
- Automatic snap-back to taskbar position when the buddy is off-screen

### Fixed

- Windows z-order reassert reliability: NOTOPMOST → TOPMOST toggle plus
  BringWindowToTop via AttachThreadInput, so `--top` actually surfaces the
  buddy when it's sitting behind other topmost windows
- Explicit ctypes argtypes on Win32 calls (`SetWindowPos`, `ShowWindow`,
  `BringWindowToTop`, `AttachThreadInput`, etc.) — prevents silent HWND
  truncation on 64-bit Python

## [0.1.0] - 2026-04-13

### Added

- Initial release
- Animated terminal character with idle, celebrate, and wave states
- Borderless transparent window positioned on the Windows taskbar
- Click-and-drag repositioning
- TCP socket listener (port 44556) for receiving signals
- `--send` flag to trigger celebration on a running instance
- `--wave` flag to trigger wave/attention animation
- `--test` flag to start with a celebration
- `--port` flag for custom TCP port
- `--no-topmost` flag to disable always-on-top
- `--startup` flag to enable run at Windows login
- `--no-startup` flag to disable run at Windows startup
- Single-instance enforcement via lock socket
- System tray icon with context menu
- Claude Code hook support (`Stop` and `PermissionRequest` events)
- Confetti particle system during celebrations
- Floating pulsing "!" indicator during wave state
- Hidden console window when started via startup launcher
