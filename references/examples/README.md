# Example Scripts

Production scripts with client names and phone numbers replaced. They predate parts of the guide and may contain errors —
they show shape and phrasing, not rules. When the guide and an example disagree,
the guide wins. The house rules at the top of `SKILL.md` always win.

| # | Script | Type | Shows |
| --- | --- | --- | --- |
| 01 | [Debt Consolidation](01-debt-consolidation.md) | Outbound qualification → live transfer | Four-way pickup classification, mid-flow arithmetic on answers, hidden questions, custom-output questions (enum, ISO 8601), bilingual transfer routing, webhook before `end_call`, digits-to-words TTS rule |

## Adding an example

1. Add `NN-short-slug.md` in this directory.
2. Open with a one-paragraph note on shape and notable techniques, and a warning
   if the script predates current conventions.
3. Include every layer that exists for it: Voice Prompt, Intro, Questions, callback
   Intro, after-hours Intro.
4. Add a row above.

Keep the whole script, warts included, but replace client names, phone numbers,
webhook ids, and any other identifying detail before committing. The errors are useful — they show what
actually ships and what to watch for in review.
