# FreeSynergy Messages – data package

fs-messages is a **data package**: it holds no program code. The module `messages` (repo `fs-module-messages`) owns the conversations, the messages, the read marks and the rule who sees what. The program is the description of how to show them.

- `program.toml` – the program file (format fsp/1, hand-written): the program, the module ranges it needs and its frontend; the frontend file under `forms/` carries the header fsf/1.
- `forms/` – the frontend as a forms description: the conversations and the thread of the chosen one; see the header of `forms/messages.toml`.
- `texts/` – the words (English, German), `catalog/settings.toml` – the program declares no settings.

## What replaced what

The earlier program repo `fs-messages` held code (four crates: core, guard, mail, Matrix). That line is obsolete and not kept usable: the rules went into the module `messages`, the guard into `fs-operator-guard`, the mail and Matrix transports into connection packages. This package replaces it and says so in its release notes.

## State

0.0.1 is a description only: **no working window with real data yet**. With `--sample-data` the host can show generated test records. With real data it cannot until the module service is served to the host.

## Licence and rules

Apache-2.0 OR MIT (see `LICENSE-APACHE`, `LICENSE-MIT`). AI participation: this package was prepared with the help of an AI assistant (Claude).
