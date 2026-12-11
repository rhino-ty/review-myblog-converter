# Changelog

All notable changes to this skill are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-11

### Changed

- The tone that shipped as `ref/myblog-tone.md` was one person's voice (the repository author's). It is replaced by `ref/default-tone.md`, a neutral default tone with the same sections, so the skill no longer converts everyone's notes into the author's voice
- Your own tone now lives outside the skill: `~/.config/review-myblog-converter/config.json` (or `$REVIEW_MYBLOG_HOME/config.json`) points `voice` at your tone file and, optionally, `samples` at posts you wrote. Reinstalling or updating the skill no longer overwrites it. Missing sections fall back to the default tone
- `examples/kcd2-conversion-example.md` is rewritten in the default tone, from the same polymedia-review-skill note
- The default post structure ends with a short "덧붙임" (afterword) instead of `+` / `++` postscripts; a tone file can still ask for `+` postscripts, and the `\+` escape note stays
- Title option B is described without naming another blogger

### Removed

- The "this file is an example, ask the user to rewrite it" notice and the prompt it caused before every conversion when the file was left unchanged

### Migration

- If you had rewritten `ref/myblog-tone.md` in place, move that file somewhere outside the skill and point `voice` at it

## [1.1.0] - 2026-12-07

### Changed

- `ref/myblog-tone.md` now owns every tone rule. SKILL.md no longer repeats the author's rules (em dash, italics, "결" limit, mild profanity, `+` postscripts), so a rewritten tone file takes effect; where the tone file differs from the default title, structure or ending, the tone file wins
- Step 3 maps the sections polymedia-review-skill notes have today (한 줄 요약, 총평, the per-medium analysis sections) and names both score scales (games 5D out of 5, other media 4D out of 10). "함께 X" handling is kept for older notes
- The trigger description requires a note or memo to convert; blog posts written from scratch, including tech posts, are out of scope
- The Naver section of the tone file says the editor does not parse markdown (copy from a rendered preview)

### Added

- SKILL.md points to `examples/kcd2-conversion-example.md`, which nothing referenced before
- An output section: U+200B spacer lines (markdown collapses repeated blank lines), Naver pasting, the `\+` escape
- A rule against inventing facts the note does not contain
- Step 3 maps the optional `## 재평가 (YYYY-MM-DD)` section that polymedia-review-skill 1.1.0 appends to re-rated notes

### Removed

- The "1/3~2/5 of the note" length ratio; the shipped example is about 80% of its source note
- The model-choice, tone-guide pointer and trigger-list sections of SKILL.md (README keeps the model advice)
- Reusing the Obsidian `sticker:` emoji, which the tone file's emoji rule forbids

### Fixed

- Body italics in the KCD2 example, which broke the example's own tone rule

## [1.0.0] - 2026-12-07

First versioned release. Development from 2026-04-28 to 2026-06-05 (five-step conversion
workflow, tone guide, platform tuning, input note-system generalization) was unversioned;
see `git log` for that history.

### Added

- `.claude-plugin/plugin.json`, so the skill installs as a Claude Code plugin from the `rhino-ty/skills` marketplace.

- README "내 톤으로 바꾸기 (Make it yours)" section: where the installed tone file lives for `-g` and project installs, a prompt to rebuild it from 2-3 of your own posts, and a warning that reinstalling may overwrite it
- Header note in `ref/myblog-tone.md` marking it as the author's example tone; the agent asks once before converting while the note is still there
- `metadata.version` in the SKILL.md frontmatter

### Changed

- Model recommendation now names a tier ("the most capable model you have, e.g. Claude Opus") instead of pinned versions, with "Last verified: 2026-12"
- README install section lists both `-g` (all projects) and project-scope commands
- LICENSE copyright holder is now "Taeyeon Yoon (rhino-ty)"

[1.1.0]: https://github.com/rhino-ty/review-myblog-converter/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/rhino-ty/review-myblog-converter/compare/8483b2c...v1.0.0
