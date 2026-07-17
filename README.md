# Charlie — Claude Code plugin

[Charlie](https://pradovarathan.github.io/charlie-site/) is a voice-driven code
review companion: it walks you through your diff chunk by chunk, explains each
chunk aloud, and records approve/flag/question verdicts to `CHARLIE_REVIEW.md`.

This plugin adds `/charlie:review` to Claude Code: it preps a Charlie review of
your current changes, hands you the command to run, then reads the review
report back and fixes every flagged chunk with you.

## Install

In Claude Code:

```
/plugin marketplace add PradoVarathan/charlie
/plugin install charlie@charlie
```

The CLI itself runs via `npx charlie-review` (Node ≥ 18). Voice input/output is
optional and fully local — `npx charlie-review doctor` lists what to install.

## Use

```
/charlie:review           # review uncommitted changes
/charlie:review main      # review the diff against main
```

## License

Free to use; copying, modification, and redistribution are not permitted.
See [LICENSE](LICENSE).
