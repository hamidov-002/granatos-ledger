# GranatOS Ledger checkpoints

This repository is the public, outside record of the GranatOS Ledger at https://granatos.de/ledger.

Every Seed GranatOS awards is written to the Ledger, one entry after another, and entries are never changed or
removed. Once a day GranatOS publishes here a short signed text, the **checkpoint**: "the Ledger has N entries, and
this is the fingerprint (root) of all of them". The commit history keeps every day's checkpoint, so nobody, GranatOS
included, can quietly rewrite an old entry: the Ledger would no longer match the checkpoints kept here.

- `checkpoint`: the latest checkpoint.
- `checkpoints/<date>.txt`: the checkpoint of each day (UTC).

## Check it yourself

You need Node.js 20 or newer and one file, `verify-ledger.mjs`, from the GranatOS source (`scripts/verify-ledger.mjs`).

```
node verify-ledger.mjs --url https://granatos.de --key '<verifier key below>' --previous checkpoints/<a date>.txt
```

It downloads every entry, rebuilds the root itself, checks the signature, and checks that today's Ledger still
starts with exactly the entries of that day. It prints PASS or FAIL. To check one entry only, add `--entry L-051`.

## Verifier key

Take the key from here, not from the server you are checking.

| Key | Used from | Used until |
| --- | --- | --- |
| `granatos.de/ledger+f73c8145+AUo3juYbqZduafqQIbwh/ulr7sbbYib7tybpzaXzdCBi` | `2026-12-07` | in use |

If the key ever changes, the old one stays in this table with its dates, so old checkpoints can still be checked.

## Format

The checkpoint is a C2SP `tlog-checkpoint`, signed as a C2SP `signed-note` with Ed25519. The tree is RFC 9162
(Certificate Transparency v2). Tools that read Go's signed notes read these checkpoints. The exact bytes are described
in the GranatOS note `docs/notes/ledger-proof.md`.
