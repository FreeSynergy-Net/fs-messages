# Checklist fs-messages

The program is a description over `fs-module-messages` (rule 4: no code here). Open items of THIS repo only; cards that change the module live in its CHECKLIST.

- [ ] The legacy crates (core, guard, mail, Matrix) were removed in the head that adds this description; the carry state of each part is in the triage paper of the messages track (rules to the module, guard to `fs-operator-guard`, transports to connection packages); nothing else is kept.
- [ ] The block catalog has no chat block: the thread is a `list` (the widget `message_composer` of fs-components exists but has no block contract). Card: a `thread` block with a composer, then the send field in the window instead of the menu command.
- [ ] Declare the three computed forms in the form catalog: `conversations@1.0.0`, `thread@1.0.0`, `search@1.0.0` (module side: the search head of the module repository).
- [ ] The scope words `{selected-conversation}` and `{search-text}` are unproven in the forms language (the capture and code programs use `all`, `project`, `messages:{selected-run}`); check against the real parser.
- [ ] Sample data: a fixed source `messages.sample` for `--sample-data` (a few conversations, no real people).
- [ ] The empty-view reasons by cause (module not connected, no people yet) as in the capture program.
- [ ] Icon: `mail-message-new` is a standard icon name; an own icon does not exist yet.
- [ ] Tag and release notes saying Obsolete for the old line; the old repo is deleted by the user's deletion script later, nothing is deleted by us.
- [ ] The module repo is `fs-module-messages`; `program.toml` and the forms name the module `messages` (contract 0.1.x).
- [ ] Menu words: add a person, remove a person, rename and trash of a conversation (host words `conversation.update`, `conversation.delete`) and the four draft words are in the menu. Only `message.send-many` has no entry (it needs a form for a list of recipients). The drafts list reads the module form `drafts@1.0.0` (a page source the service must register); a person edits or sends a draft by naming its `seen` revision, which the row carries: the window must fill it from the row, never ask the person for it.
- [ ] The search page: needs a host word for the typed text (card at the owner of the host words); the module form `search@1.0.0` is ready.
- [ ] Check result (`fs-starter --check-system --description .`, installed starter, own XDG dirs): the description READS (no `program-unreadable`); the only reds of the run belong to other installed modules (`drawing`: command-capability-unknown, `task`: down), the `messages` module itself is not installed there, so its commands and forms are not probed. The tabs frame with static names (`from = places`) has no run object yet, so the drafts are their own page `drafts` (view menu), not a tab; the draft entries act on the selected draft (`on = "selected"`) and `draft.create` on the selected conversation of source 1.

## Landing conditions (29.12.2026)
1. [ ] The description lands only when all of these hold: (a) the module repository `fs-module-messages` carries tag 0.2.0 on the new registry line (done: tag 0.2.0 exists); (b) the module is known to the tool catalog (done: catalog line `messages` 0.2.0 on tool main); (c) a successor security row for the program head (open). The generated files and the blueprint check are gone; the program file is `program.toml`.
- [ ] 31.12. Packaging/release: no release workflow and no windows gate now (the generated ones read the removed scaffold or ran the retired blueprint check): a release workflow comes with `fs-ci package` (the spec check wants program.toml as a plain file with the package's name and version); no tag before it exists. The legal-path gate for Windows comes with the data mode of the shared check.
