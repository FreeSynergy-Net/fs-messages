# Checklist fs-messages

The program is a description over `fs-module-messages` (rule 4: no code here). Open items of THIS repo only; cards that change the module live in its CHECKLIST.

- [ ] The legacy crates (core, guard, mail, Matrix) were removed in the head that adds this description; the carry state of each part is in the triage paper of the messages track (rules to the module, guard to `fs-operator-guard`, transports to connection packages); nothing else is kept.
- [ ] Generated files are missing: `fs-blueprint` writes the contract id, the workflows (the legacy `.github/workflows` were deleted with the code: the old ones built crates; copies of another program would carry its content hash) (`check`, `release`, `windows`), `packaging/*.desktop`, the metainfo and the layout file from `scaffold.toml`; run the tool of the pinned revision, never write them by hand.
- [ ] The block catalog has no chat block: the thread is a `list` (the widget `message_composer` of fs-components exists but has no block contract). Card: a `thread` block with a composer, then the send field in the window instead of the menu command.
- [ ] Declare the three computed forms in the form catalog: `conversations@1.0.0`, `thread@1.0.0`, `search@1.0.0` (module side: head `unreviewed/c4-messages-search-c570dcc2` of the module repo).
- [ ] The scope words `{selected-conversation}` and `{search-text}` are unproven in the forms language (the capture and code programs use `all`, `project`, `messages:{selected-run}`); check against the real parser.
- [ ] Sample data: a fixed source `messages.sample` for `--sample-data` (a few conversations, no real people).
- [ ] The empty-view reasons by cause (module not connected, no people yet) as in the capture program.
- [ ] Icon: `mail-message-new` is a standard icon name; an own icon does not exist yet.
- [ ] Tag and release notes saying Obsolete for the old line; the old repo is deleted by the user's deletion script later, nothing is deleted by us.
- [ ] The module repo is `fs-module-message` today; `scaffold.toml` and the forms name the module `messages` (contract 0.1.x) and follow the repo rename to `fs-module-messages` in the module wave (owner of the module rename).
- [ ] Menu words: add a person and remove a person are in the menu. Rename (an update of the title) and trash of a conversation are served by the host words of the module sheet already: add their menu entries. Only `message.send-many` has no menu entry (it needs a form for a list of recipients).
- [ ] The search page: needs a host word for the typed text (card at the owner of the host words, C11); the module form `search@1.0.0` is ready.
- [ ] Move the summary, description and help texts of `scaffold.toml` from the inline en/de tables into text keys of `texts/*.mf2` when the blueprint schema allows keys there (all programs use the inline tables today).
- [ ] The contract id in `scaffold.toml` was drawn by hand (random 64 bit, top bit set); the generated files were written by `fs-blueprint new` against a local copy of the catalog that carries the module. Replace the id the tool way when the module is in the real catalog. Bring back the help topic `search` with the search page.
- [ ] The blueprint check (Windows job, `--drift`) stays red on `module-unknown` and `version-unknown` until the tool catalog (`crates/fs-blueprint/catalog/fs.toml`) holds `[[module]] name = "messages", kind = "standard", repo = "https://github.com/FreeSynergy-Net/fs-module-messages"` and the module has a tag 0.2.0 (the module repo is renamed in the wave; its first tag is the wave's last step). The capability is `messenger` because `messages` is no key of fs-kernel-interfaces yet (card there: key `messages`, then switch).
