# IBus Mozc System guide

Applications and their input routes: [applications.md](applications.md).

## Parts

| File                  | Purpose                                                         |
|-----------------------|-----------------------------------------------------------------|
| `kana-switch`         | The kana switch, and the follower that tracks the global state  |
| `kana-toggle`         | `kana-switch toggle` - Right Ctrl                               |
| `kana-width`          | `kana-switch width` - Insert                                    |
| `ibus-mozc-init`      | Brings the IBus/Mozc stack up and supervises it for the session |
| `ibus-health`         | Read-only diagnosis of whether the stack works                  |
| `ime-probe`           | Read-only diagnosis of one application, or of every open window |
| `ime-launch`          | Runs a program on the IM route it actually works with           |
| `ibus-candidate-tidy` | Parks the empty candidate box IBus leaves on screen             |
| `mozc-keymap`         | Reads/writes Mozc's custom keymap without the GUI               |
| `ibus-x11-build`      | Builds `ibus-x11` with a fix for its XIM window leak (optional) |
| `mozc/keymap.tsv`     | The Mozc keymap the kana switching depends on                   |
| `Xmodmap`             | Installed as `~/.Xmodmap`                                       |
| `install`             | Installs all of the above for the current user                  |
| `launchers/`          | XFCE autostart entries                                          |

## Requirements

Linux, X11 (not Wayland), XFCE for the shortcuts, IBus, Mozc with the IBus engine (`mozc-jp`), and a layout `xmodmap`
can modify.

```text
ibus  ibus-daemon  ibus-x11  xdotool  xmodmap  xset  pgrep  pkill
flock  timeout  setsid  nohup  Python 3.10+  libX11.so.6  libc.so.6
gdbus                       (session bus check)
dbus-monitor  ss            (ime-probe)
libXtst.so.6 (optional; falls back to xdotool)
```

```sh
ibus list-engine | grep mozc     # must list mozc-jp
```

## Set-up in detail

Writes to `~/.local/bin`, `~/.Xmodmap`, `~/.config/autostart/`, `~/.config/mozc/config1.db` (with `--keymap`), and the
XFCE shortcuts (with `--shortcuts`). Everything overwritten is backed up as `<file>.bak-<timestamp>`.

```sh
export GTK_IM_MODULE=ibus QT_IM_MODULE=ibus XMODIFIERS=@im=ibus
export SDL_IM_MODULE=ibus CLUTTER_IM_MODULE=ibus
```

### Keyboard mapping

```text
keycode 105 = Katakana          Right Ctrl -> XFCE grab -> kana-toggle
keycode 118 = Hiragana          Insert     -> XFCE grab -> kana-width
keycode 103 = Eisu_toggle       half-width katakana carrier
keycode 135 = Zenkaku_Hankaku   Menu       -> English/Japanese, inside Mozc
clear control / add control = Control_L
```

```sh
xmodmap ~/.Xmodmap && kana-switch norepeat
```

`ibus-mozc-init`, the `Japanese keys` autostart entry and `install` all do this automatically, and the watcher
re-applies `~/.Xmodmap` whenever it finds it dropped - a keyboard plugged in or woken from suspend re-asserts the XKB
layout.

### XFCE shortcuts

Settings -> Keyboard -> Application Shortcuts:

| Command       | Key (shown as the keysym) |
|---------------|---------------------------|
| `kana-toggle` | Right Ctrl (`Katakana`)   |
| `kana-width`  | Insert (`Hiragana`)       |

Apply `~/.Xmodmap` before recording them. `./install --shortcuts` writes both with `xfconf-query`.

### Autostart

```sh
cp launchers/*.desktop ~/.config/autostart/
```

## Check the keys

| Do this                                         | Expect                |
|-------------------------------------------------|-----------------------|
| type `ka`, Right Ctrl, type `ki`                | かキ                  |
| from katakana: type `ka`, Right Ctrl, type `ki` | カき                  |
| katakana: Insert, type `ka`                     | ｶ                     |
| hiragana: Insert, type `ka`                     | ｶ                     |
| ｶﾀｶﾅ, Right Ctrl, Right Ctrl, type `ka`         | ｶ (width remembrance) |
| Japanese off: Right Ctrl, type `ka`             | カ                    |
| Japanese off: `Ctrl+/`, type `ka`               | ka (state unchanged)  |
| Japanese on, switch window, type `ka`           | Japanese there too    |

Every one is a single press. A press switches immediately; holding a key still switches exactly once.

## Commands

```sh
ibus-mozc-init [--watch]          # run once / supervise the session
ibus-health [--quiet]             # full report / exit code only

ibus-health --xim                 # the XIM checks only (the watcher's deep probe)

ime-probe                         # does the focused window reach IBus?
ime-probe --window ID             # ...that one instead
ime-probe --watch [SECS]          # watch real typing, and inject nothing
ime-probe --list                  # every process holding an IBus connection
ime-probe --audit                 # every window on the desktop, and its route

ime-launch PROGRAM [ARGS...]      # run it on the route it works with
ime-launch --route xim PROGRAM    # force XIM
ime-launch --detect PROGRAM       # print the route, change nothing
ime-launch --wrap-desktop NAME    # route NAME.desktop through ime-launch
ime-launch --unwrap-desktop NAME  # undo that
ime-launch --wrap-all [--dry-run] # every entry that needs it, Flatpak or not

kana-switch toggle|width|hiragana|katakana|half-katakana
kana-switch status                # the global input state, and how far to trust it
kana-switch follow                # the state follower (the watcher runs it)
kana-switch keys                  # keycodes, modifiers, auto-repeat state
kana-switch norepeat              # disable auto-repeat on the shortcut keys and Menu
kana-switch --verbose toggle      # narrate one press

mozc-keymap show|diff FILE|apply FILE [--restart]|reload

ibus-x11-build [--force]          # build the fixed XIM server for the installed ibus
ibus-x11-build --patch            # print the fix
```

## Files

```text
~/.xprofile                              session IM environment (no daemon start)
~/.local/share/flatpak/overrides/global  IM environment for flatpak applications
~/.local/share/applications/*.desktop    entries wrapped with --wrap-desktop
~/.local/share/flatpak/overrides/<app>   per-app route for a Chromium-shaped flatpak
~/.local/state/ibus-mozc-init.log        startup, repair and health events
~/.local/state/ibus-x11.log              XIM server output
~/.local/libexec/ibus-x11[.version]      ibus-x11-build's XIM server, and the ibus it was built for
~/.local/state/ibus-daemon.log           fallback daemon start
$XDG_RUNTIME_DIR/ibus-mozc-init.lock
$XDG_RUNTIME_DIR/mozc-kana-state[.lock|.follow.lock]
~/.config/mozc/config1.db.bak-*          mozc-keymap backups
```

## Troubleshooting

**Japanese does not work in one particular application**, and everything else is fine.

```sh
ime-probe            # with the caret already in a text field in that window
ime-probe --watch    # ...then type, if injecting is not convincing
```

It counts whether the keys reach IBus at all. `0 ProcessKeyEvent calls` from a window whose text field really was
focused means the application is dropping them before the IM layer. `ime-launch` it. Anything above zero means the
routing is fine and the question is a Mozc mode or keymap one, so go to `kana-switch status` and `mozc-keymap diff`.

Note that no toolkit offers keys to an input method while the caret is outside a text box, so probing a window's
sidebar or channel list reports zero on a perfectly healthy program. This is a false-positive!

Japanese turns itself on after a break. `mozc_server` deletes a session nothing touched for an hour, typing English
never touches it, and the session `ibus-mozc` then creates starts in hiragana. The follower touches the session every
ten minutes while English is on (`KANA_KEEPALIVE_S=600`), so `kana-switch status` must say `follower: running`. A
katakana mode left idle for an hour still falls back to hiragana.

Engine wrong. `ibus engine` should say `mozc-jp`; run `ibus-mozc-init`. If it keeps being cleared, leave
`ibus-mozc-init --watch` running.

`ibus-x11` missing. Run `ibus-mozc-init`. If it dies again see `~/.local/state/ibus-x11.log` - that file exists
because `ibus-daemon` starts the XIM server with both descriptors on `/dev/null`. Set `IBUS_X11_BIN` if it lives
somewhere unusual.

The desktop slows down after days of uptime. Stock `ibus-x11` keeps a hidden 1x1 window for every XIM client that
exited without `XCloseIM()`, until it restarts: count them with `xwininfo -root -children | grep -c '1x1+0+0'`.
`ibus-x11-build` builds a fixed server; `ibus-mozc-init` uses it from the next login while it matches the installed
ibus, and logs a note when an ibus update makes it stale. Run `ibus-x11-build` again after that update.

`XOpenIM()` fails while `ibus-daemon` runs. `ibus-health`; look at `XIM selection` and `XOpenIM()`. A stale
`@server=ibus` advertisement makes `ps` look fine while every XIM client fails. The watcher's deep probe covers it.

Kana key works only sometimes. `kana-switch keys`. If keycode 105 is missing from the `Katakana` line, or listed
under modifiers, `~/.Xmodmap` was dropped - `xmodmap ~/.Xmodmap && kana-switch norepeat`. If it says `AUTO-REPEAT ON`,
run `kana-switch norepeat`. Then check `mozc-keymap diff mozc/keymap.tsv`. On a slow machine raise the settle time:
`KANA_SETTLE_MS=120`.

Toggles backwards. `kana-switch status`. `follower: NOT running` means the state only records what was asked for;
the watcher restarts the follower within 15 s. `confidence: assumed` means the stored mode was discarded, which is
correct after Mozc restarts; press again, every press is absolute.

Insert does nothing. `kana-switch --verbose width` narrates the press; `PropertyActivate ... ok` means Mozc was
asked. If it falls back to keys, check `kana-switch keys` lists a keycode for `Eisu_toggle`; if not, `~/.Xmodmap` is
not applied. Then `mozc-keymap diff mozc/keymap.tsv`.

Empty candidate box, or one that keeps re-appearing. `pgrep -af 'ibus-candidate[-]tidy'`, then
`ibus-candidate-tidy --verbose` and watch it. Threshold is 60 px; override with `IBUS_TIDY_HEIGHT_MAX`. If a
real candidate list gets parked, that threshold is too high for the font size. Disable entirely with
`touch ~/.config/ibus-candidate-tidy.disabled`.

## Removal

```sh
rm -f ~/.local/bin/{kana-switch,kana-toggle,kana-width,ibus-mozc-init,ibus-health,ibus-candidate-tidy,mozc-keymap,ime-launch,ime-probe}
rm -f ~/.config/autostart/ibus-mozc.desktop "$HOME/.config/autostart/Japanese keys.desktop"
rm -f ~/.Xmodmap
pkill -f 'ibus-mozc-init [-]-watch'
pkill -f 'ibus-candidate[-]tidy'
pkill -f 'kana-switch [f]ollow'
```

Unwrap routed entries first (`ime-launch --unwrap-desktop NAME` for each file in `~/.local/share/applications` whose
`Exec` runs `ime-launch`).

Restore Mozc's previous keymap from the newest `~/.config/mozc/config1.db.bak-*`, then `mozc-keymap reload` (or
`pkill -x mozc_server`). Remove the XFCE shortcuts by hand.
