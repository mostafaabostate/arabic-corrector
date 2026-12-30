# arabic-corrector

A Claude skill that checks and corrects Modern Standard Arabic (Fusha): scripts, research, articles and captions.

It covers spelling, grammar (i'rab), morphology, tashkeel, punctuation and style. You get the corrected text, a short list of changes with the reason for each, and any doubtful points listed separately. Quoted ayat and hadith are never edited, only flagged.

## Install

- **Claude Code:** put `SKILL.md` in `~/.claude/skills/arabic-corrector/`.
- **Claude app:** add a zip of a folder named `arabic-corrector` that holds `SKILL.md`, where the app's settings let you upload a skill.

## Use

Send Claude an Arabic text and ask it to check or correct it.

## Optional tools

If they are installed, the skill compares its corrections with CAMeL Tools, CATT, LanguageTool and Farasa. It also works without them. Each has its own licence, and Farasa is for research use only. `SKILL.md` has the details.
