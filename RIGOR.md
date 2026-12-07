# rigor

Scope: the ~/dots-provided desktop. Plan tracked here; app code changes
only when asked. Sound finding (2026-12-06): an 8 s tone through the
WSLg server plays clean for 8 s, so the stream path is sound; the
Chromium embed stall is upstream of the sink (browser side).

## pairs
- bar config <-> running bar: polybar/.config/polybar/config.ini,
  polybar/.config/polybar/polybar.sh
- keybind <-> command: herbstluftwm/.config/herbstluftwm/autostart,
  wm.depends, depends/.local/bin/install/ubuntu.deploy
- widget source <-> package: <pkg>/.local/share/depends/<pkg>/Makefile,
  system.depends, stow.depends
- browser stream <-> sound sink: chromium (snap), /mnt/wslg/PulseServer

## invariants
- every keybind resolves to a command that exists on a fresh deploy.
- every module a bar lists is defined, and a configured widget is on
  the bar that actually runs.
- a desktop widget is deployable from the repo; nothing is inherited
  from another machine's manual setup.
- a change to a unit, bar or keybind is read back from the live session
  before it is reported as done.

## findings
- [ ] R1 | polybar/.config/polybar/config.ini:67 | the clock (module/date)
      exists but is not on bar/single, the bar that runs | guard: none
- [ ] R2 | herbstluftwm autostart | Mod-z has no binding and dclock is
      not in dots, wm.depends or PATH: a remembered keybind that is
      silently absent | guard: none
- [ ] R3 | wm.depends <-> autostart | no check ties keybind commands to
      the required-binaries list; a bind can name an uninstalled command
      | guard: none
- [ ] R4 | chromium snap audio | Chromium opens sound through ALSA
      (`PcmOpen: default` fails, no such device) and never reaches the
      sound server: 90 s monitor saw zero streams while two sites played
      | guard: none
- [ ] R5 | host ALSA config | no ALSA default device on the host
      (libasound2-plugins absent, no asound.conf.d); snap apps cannot
      use PULSE_SERVER=/mnt/wslg directly | guard: none
- [ ] R6 | qutebrowser engine | the native fallback browser runs
      QtWebEngine 5.15 (Chromium 87): the site's script throws
      `Object.hasOwn is not a function` and the page stays blank; JS is
      enabled, the engine is too old | guard: none
- [ ] R7 | shell/.config/mimeapps.list <-> installed apps | the XDG
      defaults name firefox.desktop and google-chrome.desktop, neither
      installed here; inode/directory has no handler, so "open folder"
      and link-opening do nothing | guard: none
- [ ] R8 | filemanager-sff, desktop-environment | both require sff and
      pfs-utils/pfs-common, absent from Ubuntu 24.04 apt; both adapters
      fail on every install | guard: none

## unfinished
- chromium (snap) sound: playback stops after a fixed few seconds
  (reported as 3 s, later 9 s). Known: the snap never opens a stream on
  the WSLg sound server; it tries ALSA `default` and finds no device.
  Pending: the browser-side investigation. Return here.
- chromium (snap) GPU: GPU process disabled after crashes; renderer is
  the snap's own llvmpipe. Not reachable through session env settings.

- website pre-2020 polyfill (uncommitted in personal/website): the
  built entry imports the bare specifiers `core-js/stable` and
  `regenerator-runtime/runtime` (marked external; neither is in
  package.json) — every browser fails to resolve them, so the site
  would break for everyone.

## waived
