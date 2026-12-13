# Recognized highlighting implementation 2fc57d6

`main-highlighter.zsh` comes unchanged from zsh-users/zsh-syntax-highlighting commit `2fc57d63067c18b1100ecdbf684fa5baf49459d1`, verified against the upstream Git blob `061e2a48989cfa0d10e1a949b876e1ebfe5c2930`. It is a comparison input, never sourced by Wsh. The commit's `zsh-syntax-highlighting.zsh` is identical to the pinned copy in the parent directory, so the catalog entry uses that file. The parent component's `COPYING.md` applies.

This was Wsh's pinned version before `0c549153c86faeac6078497c9c34a4abb11da001`. It marks every reserved word after an assignment as an error; Wsh's native main highlighter follows the pinned version and marks only the words that start a command, so `x=1 typeset y` and `{ x=1 }` are shown as valid after the handoff.

| File | SHA-256 |
|---|---|
| `main-highlighter.zsh` | `d63bf09783100d426d0eb068872ea42b87d9609c49deb0d063daaa173223e7fd` |
