# Hive Slides skill

A Claude skill that builds Hive-branded presentation decks. Instead of designing slides from scratch, Claude picks from 35 finished layouts in the **Hive Slides Template**, copies them, and swaps in your words, so decks match the Hive look.

When Claude finishes a deck, it always asks if you want it built out in Google Slides.

## Before you start

You need all of these, or the skill can't do its job:

1. **Access to the Hive Slides Template.** Open it once to confirm you can see it: https://claude.ai/artifact/Euy8964DpFEc9tYZq56hbq. If it says you don't have access, ask Rebecca to share it with you. The logo, icons and backgrounds live inside that file.
2. **Access to the Hive Marketing Brand design system:** https://claude.ai/artifact/3pPL9Hecgyvuo9XpYqEuuN. Same rule: ask Rebecca if you can't open it.
3. **A Claude account with Skills and code execution turned on.** On Team and Enterprise plans, an admin may need to allow it.

## Install on Claude (claude.ai, desktop app and mobile)

Claude needs the skill as a ZIP that contains a folder named `hive-slides`, with `SKILL.md` inside it. A ZIP with `SKILL.md` loose at the top level won't be recognized.

1. Download `SKILL.md` from this repo (open the file, then use the download button).
2. Create a folder named exactly `hive-slides` and put `SKILL.md` inside it.
3. Zip the **folder**, not just its contents.
   - **Mac:** right-click the `hive-slides` folder, then **Compress "hive-slides"**.
   - **Windows:** right-click the `hive-slides` folder, then **Send to**, then **Compressed (zipped) folder**.
4. In Claude, go to **Settings**, then **Capabilities**, then **Skills**, and choose **Upload skill**. Pick the ZIP.
5. Make sure the **hive-slides** skill is switched on.

## Install on your computer (Claude Code)

If you use Claude Code in a terminal, copy the skill into your personal skills folder so it works in every project:

```bash
git clone https://github.com/rebeccayip-dev/hive-slides.git
mkdir -p ~/.claude/skills/hive-slides
cp hive-slides/SKILL.md ~/.claude/skills/hive-slides/SKILL.md
```

Restart Claude Code, or start a new session. You can also run it directly with `/hive-slides`.

## How to use it

Ask Claude for a deck in plain words, for example:

> Make a Hive deck for a customer kickoff with United. Cover, agenda, three feature slides, a stats slide and a closing slide.

Claude will:

1. Outline the story, one idea per slide.
2. Pick a layout for each slide and copy it from the template.
3. Fill in your words and check a few slides for fit.
4. Share the deck, then ask if you want it in Google Slides.

Tips:
- Give real numbers. Where you don't have one, Claude leaves a visible `[N]` placeholder instead of inventing a figure.
- Ask for changes in words ("shorten the headline on slide 4"). Don't ask Claude to change fonts, colors or positions; those come from the template.

## Updating

When `SKILL.md` changes in this repo, install it again the same way: upload a fresh ZIP on Claude, or re-copy the file for Claude Code.

## Troubleshooting

- **Upload fails or the skill doesn't show up:** check the ZIP contains the `hive-slides` folder at its top level, and that the folder name matches the `name` in `SKILL.md`.
- **Claude says it can't open the template:** the template hasn't been shared with you. Ask Rebecca.
- **Logo or icons are missing:** same cause. The images are stored inside the template.
- **Slides look off after moving to Google Slides:** Google Slides can swap fonts and drops SVG images. Claude converts the logo to PNG, but check the headings.

## Files

- `SKILL.md`: the skill itself (layout catalog, look rules, voice, Google Slides handoff).
