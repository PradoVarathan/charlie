---
name: review
description: Run a Charlie voice-driven code review — a chunk-by-chunk walkthrough
  of the current changes with spoken explanations and approve/flag/question
  verdicts, then act on the resulting report. Use when the user wants to review
  changes with Charlie, do a voice code review, or truly understand a diff
  before committing.
argument-hint: "[base-ref]"
disable-model-invocation: true
allowed-tools: Bash(git status *) Bash(git diff *) Bash(npx charlie-review *) Read
---

Charlie is an interactive voice TUI. It cannot run through the Bash tool — it
needs a real terminal (raw-mode keys) and a microphone. Your job is to prepare
the review, hand the command to the user, and then act on the report Charlie
writes.

1. **Scope the review.** The base-ref argument is "$0" — if that is empty, the
   review covers uncommitted changes; otherwise it is against that git ref.
   Run `git diff --stat` (against the ref if one was given) to confirm there
   is something to review. If there is nothing to review, say so, suggest
   re-running with a base ref (e.g. `/charlie:review main`), and stop.

2. **Check Charlie is available** with `npx -y charlie-review help`. If that
   fails, tell the user to run `npm install -g charlie-review` (Node ≥ 18) and
   stop.

3. **Hand off.** Give the user this command to run in a separate terminal
   window (not inside this session), substituting the base ref if one was
   given:

   ```
   npx charlie-review review [--base $0] --speak --listen
   ```

   Briefly explain: Charlie will walk them through the diff chunk by chunk,
   explain each aloud, and they respond by voice or keys (a approve, f flag,
   q question, r repeat, t run tests, s skip, x quit). Voice needs `sox` +
   `whisper-cli` (`npx charlie-review doctor` explains); keyboard always
   works — drop `--speak --listen` for a silent review. Ask them to return
   here when the session ends.

4. **Act on the report.** When the user says they're done, Read
   `CHARLIE_REVIEW.md` in the repo root. Summarize the verdicts (approved /
   flagged / skipped), then go through every flagged chunk and open question:
   for each one, propose a concrete fix or answer, and offer to implement the
   fixes now. This is the point of the workflow — flags become fixes in the
   same session.

Note: Claude Code's built-in `/code-review` hunts for bugs automatically;
Charlie is the complement — it makes sure the *human* understands the change.
Suggest both when the diff is large or risky.
