# IBus Mozc System

[![CI](https://github.com/MattFor/ibus-mozc-system/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/ibus-mozc-system/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/MattFor/ibus-mozc-system)](https://github.com/MattFor/ibus-mozc-system/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![|](https://img.shields.io/badge/-6e7681?style=flat)
[![Discord](https://img.shields.io/badge/Discord-5865F2?logo=discord&logoColor=white)](https://discord.gg/T2yNra8A9x)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/mattfor)

Scripts and X11/XFCE configuration for Japanese input with IBus and Mozc on a keyboard with no dedicated Japanese keys.

![Typing in an editor: the Menu key turns Japanese on, Space changes にほんご to 日本語, Right Ctrl switches to カタカナ, Insert to half-width ｶﾀｶﾅ, and Right Ctrl back to ひらがな](docs/images/showcase.gif)

A Japanese keyboard has keys for this. Here two keys of any keyboard do the job: Right Ctrl switches between hiragana and
katakana, Insert between full and half width. One press each, in the middle of a word too.

## Features

- One press works from any state: in a word, in a conversion, or with Japanese input off.
- Japanese in the programs that usually refuse it: Discord, VS Code, Steam, Wine games and Flatpak apps.
- A supervisor for the session. It starts IBus and Mozc, watches them, and repairs what breaks.
- `ibus-health` and `ime-probe` find the layer that drops the keys. They change nothing.
- The empty candidate box that IBus leaves on the screen goes away.

It does not replace IBus or Mozc. It fills the gaps between them, X11 and XFCE.

## Install

```sh
git clone https://github.com/MattFor/ibus-mozc-system.git
cd ibus-mozc-system
./install --dry-run --all   # show each change first
./install --all             # scripts, key map, autostart, Mozc keymap, XFCE shortcuts, app routes
```

Then add these lines to `~/.xprofile` and log in again:

```sh
export GTK_IM_MODULE=ibus QT_IM_MODULE=ibus XMODIFIERS=@im=ibus
export SDL_IM_MODULE=ibus CLUTTER_IM_MODULE=ibus
```

It needs Linux with X11 (not Wayland), IBus with the Mozc engine `mozc-jp`, `xdotool`, `xmodmap` and Python 3.10 or newer.
The shortcuts are for XFCE. The installer keeps a copy of each file that it replaces.

## Usage

| Key        | Action                             |
|------------|------------------------------------|
| Menu       | English or Japanese                |
| Right Ctrl | Hiragana or katakana               |
| Insert     | Full-width or half-width katakana  |
| Space      | Kana to kanji, as always with Mozc |

```sh
ibus-health                  # is the whole stack all right?
ime-probe                    # do the keys of the focused window reach IBus?
ime-launch discord           # start a program on the route that works for it
kana-switch status           # the input state now
```

- [Guide](docs/guide.md): each part, key map, shortcuts, commands, files, troubleshooting, removal.
- [Applications](docs/applications.md): input routes for Electron, Steam, GTK4, Flatpak and games, with the measurements.

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).
