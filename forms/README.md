# fs-messages: forms description of the frontend

A program is a blueprint plus forms descriptions (ADR 0096). These are **descriptions**, never a frontend crate.

| File | Frontend id (named in `scaffold.toml`) | Blocks | Forms |
|---|---|---|---|
| `messages.toml` | `messages` | `list` (conversations, thread, search result), `empty-state` | `conversations`, `thread`, `search` of the module messages |

The module does not serve these forms to the host yet. Pictures made with `--sample-data` show generated test records, never real messages.
