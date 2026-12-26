# Application support

Every application reaches IBus by one of these routes. The carrier is injected with XTEST at the server level. It
arrives as an ordinary key press whichever route the focused window uses.

| Route                          | Applications                                          | Status           |
|--------------------------------|-------------------------------------------------------|------------------|
| GTK3 `im-ibus.so`              | GTK3, Firefox, VTE terminals                          | works            |
| Qt `libibusplatform…plugin.so` | Qt5, Qt6                                              | works            |
| XIM via `ibus-x11`             | SDL games, Steam overlay, Java/Swing, Wine, legacy Qt | works            |
| XIM via `ime-launch`           | Electron/Chromium (Discord, VS Code, …)               | works            |
| XIM via a wrapped entry        | Steam's client UI (CEF in its own container)          | works            |
| Portal + env override          | flatpak applications                                  | works            |
| GTK4 `libim-ibus.so`           | GTK4 (zenity, GNOME apps)                             | works, see below |

`ibus-health` reports the stack. `ime-probe` reports one application against it.

```text
$ ibus-health
[ ok ] global engine    : mozc-jp
[ ok ] ibus-x11 (XIM)    : running
[ ok ] session bus name : org.freedesktop.IBus owned by :1.11
[ ok ] XIM selection    : owned by window 0xc00003
[ ok ] XOpenIM()        : succeeded (0x55d0f4a13ae0)
[info] input state      : katakana (reported by Mozc; kana katakana, katakana full-width)
[ ok ] state follower   : kana-switch follow is running

[ ok ] GTK_IM_MODULE   : ibus
[ ok ] QT_IM_MODULE    : ibus
[ ok ] XMODIFIERS      : @im=ibus
[ ok ] SDL_IM_MODULE   : ibus
[ ok ] GTK3 apps       : /usr/lib64/gtk-3.0/3.0.0/immodules/im-ibus.so
[ ok ] GTK4 apps       : /usr/lib64/gtk-4.0/4.0.0/immodules/libim-ibus.so
[ ok ] Qt5 apps        : /usr/lib64/qt5/plugins/platforminputcontexts/libibusplatforminputcontextplugin.so
[ ok ] Qt6 apps        : /usr/lib64/qt6/plugins/platforminputcontexts/libibusplatforminputcontextplugin.so
[ ok ] Electron apps   : /usr/lib64/gtk-3.0/3.0.0/immodules/im-xim.so
                         via ime-launch; Electron opens an IBus context and
                         never sends it a key, so it is routed to XIM instead.

healthy
```

`ime-probe --audit` lists every open window:

```text
       win      pid  class                  route
[ ok ]   1    32166  discord                im-xim.so (Chromium on the XIM route)
[ ok ]   1    26870  steam                  im-xim.so (Chromium on the XIM route)
[ ok ]   1    32424  waterfox               native IBus module + own bus connection
[ ?  ]   2     1530  Xfce4-panel            GTK_IM_MODULE=ibus; no module loaded yet
```

## Electron does not talk to IBus

With `GTK_IM_MODULE=ibus`, an Electron application **does** load
`im-ibus.so`, **does** open an IBus input context, and **does** report focus and cursor position into it. It never
calls `ProcessKeyEvent`. Measured on Discord (Electron 42.9.0) with the quick switcher open and its text field focused:

```text
GTK_IM_MODULE=ibus    0 ProcessKeyEvent calls   nothing types
GTK_IM_MODULE=xim    40 ProcessKeyEvent calls   works
```

Every check passes - `ibus-health` green, engine `mozc-jp`, context alive and taking focus and Japanese still
never happens. There is nothing to repair at the IBus end; the application is dropping the keys before the IM layer
is able to register them. Switching to XIM, however, where `ibus-x11` handles the keys instead:

```sh
ime-launch discord          # picks xim for Electron trees, ibus for everything else
ime-launch --detect PROG    # print the route it would pick, change nothing
```

`ime-launch` sets this per process, so the rest of the session keeps the native IBus module and its on-the-spot
preedit.

P.S Do not set `GTK_IM_MODULE=xim` globally to "fix" this as it downgrades every actual GTK3 program.

## Steam's UI has no module to load

Electron loads `im-ibus.so` and ignores it; Steam's client UI never gets
one. Since the sniper container became mandatory, `steamwebhelper` (CEF) runs inside pressure-vessel, and the GTK3 in
there ships no ibus immodule at all:

```text
$ ls /proc/$(pgrep -x steamwebhelper | head -1)/root/usr/lib/*/gtk-3.0/*/immodules/
im-am-et.so  im-broadway.so  im-cedilla.so  im-cyrillic-translit.so  im-inuktitut.so
im-ipa.so    im-multipress.so  im-thai.so   im-ti-er.so  im-ti-et.so  im-viqr.so
im-wayland.so  im-waylandgtk.so  im-xim.so
```

The session's `GTK_IM_MODULE=ibus` **is** however inherited into the container, it reads correctly in
`/proc/<steamwebhelper>/environ`. It just names nothing there and GTK falls back to `GtkIMContextSimple` without a
word. The immodules cache in the container lists `"xim"` and `"wayland"`, no `"ibus"`, and the process holds no IBus
connection by any route: its only sockets are the two D-Bus buses, at-spi, the X11 socket and Steam's own shared
memory.

`im-xim.so` **is** in there, and XIM reaches `ibus-x11` over the X11 socket the container already has.

```text
$ SteamLinuxRuntime_sniper/run-in-sniper -- ldd .../immodules/im-xim.so
libgtk-3.so.0 => /lib/x86_64-linux-gnu/libgtk-3.so.0                     the container's GTK
libX11.so.6   => /usr/lib/pressure-vessel/overrides/lib/.../libX11.so.6  the session's Xlib
                                                                         no unresolved deps
$ ... XMODIFIERS=@im=ibus python3 -c '<XOpenIM>'
locale     : en_US.UTF-8
XMODIFIERS : @im=ibus
XOpenIM()  : 0x3115fa90       ibus-x11, opened from inside the container
```

So it is the same route as Electron, set the same way but it has to be set on the process that starts the
container, which is the Steam client itself, which is started from a desktop entry:

```sh
ime-launch --wrap-desktop steam     # ~/.local/share/applications/steam.desktop
ime-launch --unwrap-desktop steam   # put it back
```

Games launched from Steam inherit `GTK_IM_MODULE=xim` from the client. They reach IBus over
XIM already, through SDL or Wine, and neither reads that variable.

## Custom launcher parameters

| Parameter                           | Does                                                                   |
|-------------------------------------|------------------------------------------------------------------------|
| `ime-launch PROG [ARGS...]`         | runs PROG on the route it needs, and nothing else on it                |
| `ime-launch --route xim\|ibus PROG` | forces one, for a program the detection gets wrong                     |
| `ime-launch --detect PROG`          | prints `route<TAB>resolved-path`, starts nothing                       |
| `ime-launch --wrap-desktop NAME`    | routes `NAME.desktop` - a copy in `~/.local/share/applications`        |
| `ime-launch --unwrap-desktop NAME`  | removes that copy (or the prefix, for an entry the app owns)           |
| `ime-launch --wrap-all`             | every installed entry that needs it, plus the Chromium-shaped flatpaks |
| `--dry-run`                         | with either wrap mode: list what would change, change nothing          |
| `./install --wrappers`              | `--wrap-all` as an install step; `--all` includes it                   |

## GTK4 hangs on one D-Bus name

GTK4 input is decided entirely by whether `org.freedesktop.IBus` has an owner on the session bus.

ibus's GTK4 module gates `filter_keypress` behind `_daemon_is_running`, and the only thing that ever sets it is a
`g_bus_watch_name()` on that name on the session bus:

```c
if (!_daemon_is_running)
    return gtk_im_context_filter_keypress (ibusimcontext->slave, event);
```

## flatpak

A flatpak gets neither the session's IM environment nor a route to IBus. One global override covers every app:

```sh
flatpak override --user \
    --talk-name=org.freedesktop.portal.IBus \
    --env=GTK_IM_MODULE=ibus --env=QT_IM_MODULE=ibus \
    --env=XMODIFIERS=@im=ibus --env=SDL_IM_MODULE=ibus
```

`ibus-portal` is what carries IBus into the sandbox; `XMODIFIERS` additionally lets anything that speaks XIM reach
`ibus-x11` over the X11 socket the app already has. Electron shipped as a flatpak needs
`--env=GTK_IM_MODULE=xim` on that app specifically, for the reason above `ime-launch --wrap-all` finds those by
their markers and writes it:

```sh
flatpak override --user --env=GTK_IM_MODULE=xim <app>   # what it writes
flatpak override --user --reset <app>                   # what undoes it
```

## Fullscreen and games

| Case                                      | Typing Japanese | Right Ctrl (XFCE global grab) |
|-------------------------------------------|-----------------|-------------------------------|
| fullscreen, no keyboard grab              | works           | fires                         |
| fullscreen + exclusive seat keyboard grab | works           | fires                         |

## The leftover candidate box

When a conversion ends, `ibus-ui-gtk3` shrinks its candidate window to just the two page arrows and leaves it mapped,
on screen, until the hide arrives up to a second and a half later. Measured transitions of that window while
typing one word:

```text
3.55s  mapped  on-screen  111x144     real candidate list
3.58s  mapped  on-screen  150x144     still real
4.47s  mapped  on-screen   98x44      <- leftover, empty but for the arrows
5.88s  unmapped                       IBus finally hides it
```

`ibus-candidate-tidy` moves that leftover off screen.

```sh
ibus-candidate-tidy --verbose        # narrate every park and restore
IBUS_TIDY_HEIGHT_MAX=60              # taller than this is a real list
IBUS_TIDY_SWEEP=2.0                  # safety sweep; IBUS_TIDY_POLL still read
touch ~/.config/ibus-candidate-tidy.disabled   # turn it off
```
