# Changelog

Version = tag.

## Unreleased

- Changed (fsf wave; AI-assisted by Claude Sonnet 5.5): the frontend file takes the header fsf/1 (format, name, extends, title, style; no schema, kind, id or exec key; the engine default applies). The body is unchanged.

- Changed (AI-assisted by Claude Sonnet 5.5): the manifest pin `[ci] release` names the tool commit bc5eb9e8 (its catalog has the module `messages` 0.2.0, the older pin had not: the Windows check said module-unknown); the callers and the generated packaging files are regenerated with it.
- Added (AI-assisted by Claude Sonnet 5.5): menu entries for rename and trash of a conversation (host words) and a Drafts menu (write, change, send, throw away) over a third source, the drafts of the reader, shown on a page of their own (view Drafts); the draft entries act on the selected draft, `draft.create` on the selected conversation.
- Added (AI-assisted by Claude Sonnet 5.5): the program description of `messages`: blueprint, forms (conversations and the thread of the chosen one), texts in English and German, the three workflows (check, release, windows) pinned to the tool main of the day.
- Removed (breaking, Obsolete; AI-assisted by Claude Sonnet 5.5): the legacy code of this repo, all four crates and their tests, the scripts and the Cargo files. Where each part is today: 1. the message rules and the store model went into the module repo `fs-module-message` (crates `fs-messages`, `fs-messages-rules`, `fs-messages-natives`; the old store crate there still waits for the mail and Matrix conversions); 2. the guard (`fs-messages-guard`) exists in `fs-operator-guard` (main 2b2f955a), every file has its twin there; 3. NOT moved yet: the mail crate (IMAP, SMTP, JMAP, MIME, OpenPGP, Autocrypt) and the Matrix crate (with its journal store adapter): they stay only in the git history of the commit before this one (815fa1d) until the connection packages carry them; 4. demo examples and test-server scripts are dropped (the test-server scripts go to the tool lane or the connection repos when they are needed).
