# Checklist: fs-messages

The legacy messenger program: its core and guard move into the module message; this list holds upgrade candidates only (the code that moves is not upgraded in place).

These are the open items for this repo.

- [ ] matrix-sdk is pinned =0.19.1 in the Matrix provider crate; latest is 0.20.0 (the provider needs a recent Rust, see its Cargo.toml). Upgrade when the code moves into the module
- [ ] mail-parser is pinned =1.0.1 in the mail provider crate; latest is 1.0.5
- [ ] pgp (rPGP) is 0.21 in the mail provider crate; latest is 0.22.1
- [ ] capnp and capnp-rpc are 0.27 in the server crate; latest is 0.28.x; follows the contract line, not this repo

Prepared with the help of an AI assistant (Claude).
- [ ] 21.12. Forgetting: signature check and evidence in the messenger · check message signatures without storing them, add a step to secure evidence, and forget old session keys together with messages
- [ ] 21.12. Move the guard with its tests unchanged first · move the guard code and its 284 fail-closed tests on old pins, then adapt to the contract; no guard test deleted; changed assertions listed by name
