# Changelog

## [Unreleased]

### Fixed

- `ibus-mozc-init --watch` no longer ends when the X server refuses a single connection while the
  session still runs. It now asks five times in ten seconds, and logs the error when it ends.

## [1.3.0] - 00:49 CET 30-11-2026

### Added

- `ibus-x11-build` builds `ibus-x11` with a fix for its XIM window leak. The stock server keeps a hidden
  window for every XIM program that exits without closing its input method, until it restarts; after a
  few days that is thousands of windows, and everything that walks the window tree slows down with
  them. `ibus-x11-build --patch` prints the fix.

### Changed

- `ibus-mozc-init` runs the server from `ibus-x11-build` instead of the stock one while it was built for
  the installed ibus, and logs a note when an ibus update leaves it behind.

## [1.2.5] - 20:09 CET 28-11-2026

### Fixed

- A held switch key no longer repeats after a keyboard is plugged in or re-created mid-session. The
  new keyboard kept the key remaps but repeated every key again, and `ibus-mozc-init --watch` only
  turned auto-repeat off after the remaps were lost; it now does so on every check.
- `ime-launch --unwrap-desktop` unwraps an entry again that was wrapped by hand or by an older
  version and has no system entry of the same name. It tried to write under `/usr/share`, failed
  with "Permission denied" and left the entry wrapped.

## [1.2.4] - 09:01 CET 16-11-2026

### Fixed

- `kana-switch` no longer leaves a modifier stuck down when it falls back to injecting keys. It
  pressed the modifiers it had cleared again on the XTEST keyboard, so a modifier let go meanwhile
  stayed down for good; it now follows each real keyboard's own key state, presses again only what
  is still held, and lets go of each one as soon as its real key comes up.

## [1.2.3] - 08:01 CET 16-11-2026

### Fixed

- `ime-probe --window` accepts the hex window ids `xprop` and `wmctrl` print, not only decimal ones.

## [1.2.2] - 11:51 CEST 10-11-2026

### Fixed

- Japanese no longer turns itself on after the computer was left alone. `mozc_server` drops a session
  idle for an hour and the one `ibus-mozc` recreates starts in hiragana; `kana-switch follow` now
  touches the session every ten minutes while English is on (`KANA_KEEPALIVE_S`), and repairs one
  that already expired.
- `kana-switch`, `mozc-keymap` and `ime-probe` print their usage for `--help` instead of an empty
  line.
- `install` no longer points at a `_documentation` directory the repository does not ship.

## [1.2.1] - 01:51 CEST 03-11-2026

### Added

- CI: ruff, basedpyright, shellcheck, shfmt and Prettier on every push; tagged releases are cut from
  the changelog.
- Repo tooling: `.editorconfig`, `.gitattributes`, `ruff.toml`, `pyrightconfig.json`,
  `.prettierrc.json`, Dependabot.
- README badges for CI, release and license.

### Changed

- README states Python 3.10+ is required.

### Fixed

- Lint and type-check findings across the Python and shell scripts; no behaviour change.

**Full Changelog**: https://github.com/MattFor/ibus-mozc-system/compare/v1.2.0...v1.2.1

## [1.2.0] - 23:10 CEST 05-10-2026

**Full Changelog**: https://github.com/MattFor/ibus-mozc-system/compare/v1.1.0...v1.2.0

## [1.1.0] - 02:14 CEST 08-09-2026

### Added

- Proper support for electron, flatpak apps. As well as a special case for Steam.

## [1.0.0] - 20:32 CEST 17-08-2026

Initial release.

[1.3.0]: https://github.com/MattFor/ibus-mozc-system/releases/tag/v1.3.0
[1.2.5]: https://github.com/MattFor/ibus-mozc-system/releases/tag/v1.2.5
[1.2.4]: https://github.com/MattFor/ibus-mozc-system/releases/tag/v1.2.4
[1.2.3]: https://github.com/MattFor/ibus-mozc-system/releases/tag/v1.2.3
[1.2.2]: https://github.com/MattFor/ibus-mozc-system/releases/tag/v1.2.2
[1.2.1]: https://github.com/MattFor/ibus-mozc-system/releases/tag/v1.2.1
[1.2.0]: https://github.com/MattFor/ibus-mozc-system/releases/tag/v1.2.0
[1.1.0]: https://github.com/MattFor/ibus-mozc-system/releases/tag/v1.1.0
[1.0.0]: https://github.com/MattFor/ibus-mozc-system/releases/tag/v1.0.0
