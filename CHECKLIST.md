# Checklist: fs-messages

The legacy messenger program: its core and guard move into the module message; this list holds upgrade candidates only (the code that moves is not upgraded in place).

These are the open items for this repo.

- [ ] matrix-sdk is pinned =0.19.1 in the Matrix provider crate; latest is 0.20.0 (the provider needs a recent Rust, see its Cargo.toml). Upgrade when the code moves into the module
- [ ] mail-parser is pinned =1.0.1 in the mail provider crate; latest is 1.0.5
- [ ] pgp (rPGP) is 0.21 in the mail provider crate; latest is 0.22.1
- [ ] capnp and capnp-rpc are 0.27 in the server crate; latest is 0.28.x; follows the contract line, not this repo

Prepared with the help of an AI assistant (Claude).
- [ ] 21.12. AI participants in messages stay marked and never send as a person · test and rule
- [ ] 21.12. Child-safe messenger with moderator · A protected messenger for children with a moderator and possibly a local AI that watches conversations, openly announced; the contact is not openly findable
- [ ] 21.12. Connection and contact data retention class · Create a data type for connection data with a retention class; check the messaging storage for delivery and read status and the matrix SDK store; a card for the forgetting step
- [ ] 21.12. Count test attributes before and after the move · Count the 827 and 854 test attributes before and after each crate move so no test is lost silently
- [ ] 21.12. Flaky test stop_wins_reopen in the guard · test crates/fs-messages-guard/tests/stop_wins_reopen.rs:51 fails with Unavailable instead of Stopped in run 48009487808 (sleep-based timing); green on main; blocks the release gate pin; security module, so the level 3 review must decide timing versus a real race
- [ ] 21.12. Group call recording: consent per person before any recording (like a conference tool that asks at start), listen-only without consent, everyone sees that recording runs, no recording without the OK; also applies to companies toward customers; decision K1 (b): after withdrawal no recording, own track deletable until the call ends; see the conference studio cut section 4 (started)
- [ ] 21.12. Help channel that parents cannot block · The help line (and help hotline) is always reachable and parents cannot forbid or read it; a local AI may also watch for abuse by helpers
- [ ] 21.12. Help chat room per program · Each program window has its own help room (messages or chat protocol) where people and AI helpers (marked) answer, other helpers who can help with this program are visible next to help texts, and a support helpdesk can attach to it; the general helpdesk module is not only software and serves other groups too; first the standards, crates and reference programs are checked (help inventory), then it depends on messages and connections.
- [ ] 21.12. Live server tests skip on Windows with a logged reason · Live tests run in their own workflow on Linux with containers, required before first full release (V1) full review, not for landing; skipped on Windows with a logged reason; the Windows job builds all crates
- [ ] 21.12. Live-server tests before first full release (V1) · Live tests against a mail server, a chat server and GPG interop run as a separate manual or nightly workflow; they must have run green before first full release (V1)
- [ ] 21.12. Mail parser exact pin · The mail parser stays on an exact pin until its licence is checked by hand (ADR 0018)
- [ ] 21.12. Many communication channels later · Communication variety with many channels; later
- [ ] 21.12. Message split sized by crate · About 24,000 source and 26,000 test lines do not fit one order; cut by crate: contract, guard move in two parts, message model, message send, mail fetch and submit, mail signing, matrix provider, matrix store
- [ ] 21.12. Messages split: guard as own repo and contract · Guard in its own module repo with a contract crate; the decision runs in the door, never as a call the message code may skip; module holds guard data and commands
- [ ] 21.12. Messenger account secret goes to the secret id · The messenger account secret becomes a secret id; connect uses a lease (the secret reference from the messenger plan); password and secret text use the shared secret type
- [ ] 21.12. Move messenger core and guard into the message module · The legacy messenger program's core and guard move into the message module; this repo holds upgrade candidates only
- [ ] 21.12. OpenPGP crate placement · The OpenPGP crate stays inside the mail connection workspace; first check overlap with the existing signing crate; a shared library only at a second user
- [ ] 21.12. Program icons only by freedesktop name · The messages program uses only icons by freedesktop name; the packaged image file goes
- [ ] 21.12. SECURITY Messages program becomes description only · The old messages repository becomes a description only (move O5)
- [ ] 21.12. Shared thread for humans and AIs, modelled on Zed and Delta (copy the idea, not the code) · Conversation history as ActivityStreams 2, simultaneous writing with a CRDT crate; only noted so far
- [ ] 21.12. Upgrade Cap'n Proto crates · The Cap'n Proto crates are 0.27 in the server crate; latest is 0.28; follows the contract line, not this repo
- [ ] 21.12. Upgrade mail parser · The mail parser is pinned to 1.0.1 in the mail provider crate; latest is 1.0.5
- [ ] 21.12. Upgrade Matrix SDK · The Matrix SDK is pinned to 0.19.1 in the Matrix provider crate; latest is 0.20.0; upgrade when the code moves
- [ ] 21.12. Upgrade OpenPGP library · The OpenPGP library is 0.21 in the mail provider crate; latest is 0.22.1
