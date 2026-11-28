# make-fun-desk-spec-jq-20261127
[![make.fun · desk-spec-jq-20261127](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/Ktktkte/make-fun-desk-spec-jq-20261127/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/Ktktkte/make-fun-desk-spec-jq-20261127/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-jq-20261127)

Entry for the make.fun desk round **desk-spec-jq-20261127** — "jq in JavaScript desk round: Saturday 28 November 2026".

This entry carries no work: it is a single `DESK.json` naming the `spec-jq` campaign. The work itself — building leaves of a jq clone in plain JavaScript (ES modules, Node.js, no dependencies) to the house design — happens on the campaign's desk, where each leaf is checked on hidden cases against the jq 1.8.2 binary. Points come from leaves credited to the account during the 72-hour round; the $200 pot is shared over 50 places.

## Run it

This entry has nothing to run — it is one file, `DESK.json`:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

The campaign work is joined with the kit CLI:

```
makefun desk join --campaign spec-jq
makefun desk next --campaign spec-jq
```

Bounty: https://make.fun/bounty/desk-spec-jq-20261127

## Round

- Campaign: `spec-jq` — a clone of jq, the command-line JSON processor, in plain JavaScript.
- Round: opens Saturday 28 November 2026, entries close Wednesday 2 December 2026 02:00 WIB, followed by a 6-hour final.
- First landing is leaf group G01 (public API, lexer, parser and basics); every other leaf builds on it.
- A credit means the leaf was checked on the house's hidden cases against the outputs computed from the jq 1.8.2 binary and passed the code quality gate.

