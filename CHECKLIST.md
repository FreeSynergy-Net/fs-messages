# Checklist: fs-messages

The legacy messenger program: its core and guard move into the module message; this list holds upgrade candidates only (the code that moves is not upgraded in place).

These are the open items for this repo.

- [ ] matrix-sdk is pinned =0.19.1 in the Matrix provider crate; latest is 0.20.0 (the provider needs a recent Rust, see its Cargo.toml). Upgrade when the code moves into the module
- [ ] mail-parser is pinned =1.0.1 in the mail provider crate; latest is 1.0.5
- [ ] pgp (rPGP) is 0.21 in the mail provider crate; latest is 0.22.1
- [ ] capnp and capnp-rpc are 0.27 in the server crate; latest is 0.28.x; follows the contract line, not this repo

Prepared with the help of an AI assistant (Claude).
- [ ] 22.12. Android and iOS: the desktop window of fs-messages-simple must be a cargo feature `desktop-shell` (default on) that follows the feature of the same name in fs-kernel-components (fs-components-app, local branch c8/android-shell, rides in the daily components release); mobile builds use `--no-default-features` and the entry shell of the platform (`blinc_platform_android`, `blinc_platform_ios`); or a `not-for` row in the platform data if the crate is a desktop-only program. Root cause: Blinc `windowed` pulls winit/android-activity without a backend (REPORT-platform-check-2026-12-22.md, card A-1)
