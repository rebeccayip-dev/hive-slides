---
name: "hive-slides"
description: "Build Hive-branded presentation decks by copying and filling layouts from the Hive Slides Template artifact. Use for any Hive deck, pitch, customer presentation or training slides."
---

# Hive slides

Make Hive decks by **copying real layouts from the Hive Slides Template and swapping the words**, never by designing slides from scratch. The template is the source of truth for look and spacing. This skill only tells you which layout to pick and what you may change.

**Template:** https://claude.ai/artifact/Euy8964DpFEc9tYZq56hbq (Slides type, 35 layouts, one file per layout under `project/slides/`). Its logo, icon and background images are stored inside it, so layouts must be **copied** from it (copy_file, from_slug `70ac10d2-0ef4-47da-bf81-1f06a48c3f0c`), not retyped. If you can't open the template, stop and tell the person it needs to be shared with them. Do not rebuild the layouts from memory.

## Workflow
1. Outline the story first: one idea per slide, headline of 2 to 5 words, sentence case.
2. Pick a layout per slide from the catalog below. Prefer variety, but repeat a layout rather than invent a new one.
3. Create the deck from the Slides type with the Hive Marketing Brand design system (https://claude.ai/artifact/3pPL9Hecgyvuo9XpYqEuuN). Copy each chosen layout file from the template into the new deck, then edit **text only**. For any slide with a product visual, follow Product UI visuals below.
4. Preview 2 or 3 slides, including the densest one. Fix overflow by splitting the slide, never by shrinking type.
5. Hand over the deck link, then **always ask whether they want the slides built out in Google Slides** (see Google Slides handoff below).

## Google Slides handoff
The design is checked in Claude first. Once the person has seen the deck, always ask, in one short line, whether they want it built out in Google Slides. Ask every time, even if they didn't mention Google Slides and even if the deck looks finished.
- Wait for their answer. Don't create anything in Google Drive before they say yes.
- If yes, build it from the approved deck, keeping the same layouts, text, order and logo. Don't redesign or reword anything. Google Slides drops SVG, so convert the logo and any SVG art to transparent PNG at least 2x the display size, and never swap in text.
- If the Google Slides connector isn't available, say so and offer the deck's export as a PowerPoint (.pptx) that opens in Google Slides.
- If no, you're done. Don't ask again in the same conversation unless they bring it up.

## Product UI visuals
Applies to layouts with a product visual slot: `cover-product`, `bullets`, `heroimage`, `imagepoints`, `splitimage`. Skip it for decks with no product visuals.
- **Ask first, once:** "Which UI reference: the live app plus hive-os code (recommended), or hive-os code only?" If the person gives their own screenshot, use it as is and skip this section.
- **Live app:** open https://app.hive.com in the built-in browser and only look. Never change data or saved preferences (a layout switch saves to their account: take Gallery and similar views from code instead). Use fictional demo data only (the person's, or a believable made-up company), never real customer names or figures.
- **Rebuild from code:** read the hive-os components for the screen (labels, lucide icons, order, tokens) before drawing. HDS v2 tokens: primary `#2b74d9`, border `#e7e8ef`, muted `#f0f1f5`, foreground `#272829`. Match the live app's labels, order and icons exactly. Never invent a feature, button or menu item.
- **Output:** render the rebuilt screen to a PNG at least 2x the slot size and place it in the layout's image slot. Do not add shadows, frames or effects the layout doesn't already have, and keep the slot's size and position. If a screen can't be matched, leave a clearly marked `[Product screenshot]` placeholder and tell the person.
- Tell the person which screens were rebuilt and which reference you used.

## What you may change
- Words in eyebrow, title, headings, bullets, captions, numbers, source line.
- Page number (bottom right, updates per slide).
- Number of cards or bullets only within the range each layout allows (catalog).

## What you may not change
- Positions, sizes, font sizes, colors, radii, borders, gaps, backgrounds, logo, icons.
- Do not add new decorative elements, extra gradients, emoji or sparkle icons.
- No floating gradients or glow images behind words. When you copy a layout that has a small glow image sitting behind a headline word (the `splitimage` layout does), delete that image and leave the text on the plain ground.
- Do not mix in another layout's markup. If nothing fits, use the closest layout and cut content.

## Layout catalog (file id: use, limits)
**Open:** `cover` (Daylight light from top, title up to 6 words, one-line subtitle, presenter and date), `cover-product` (product UI image), `cover-bold` (bold treatment), `agenda`, `mission`, `about`, `team`.
**Story:** `section` (divider: number, title up to 5 words, optional one-line kicker), `statement`, `points4` (header plus four points), `bullets` (bullets with screenshot), `cards` (2 to 4 cards, line icon, heading up to 5 words, body up to 25 words), `cards4`.
**Product:** `features3` (three containers: icon, name 1 to 3 words, 2 to 3 bullets of about 7 words), `features6`, `benefits3`, `howitworks`, `heroimage`, `imagepoints` (same full-slide Daylight gradient background as `heroimage`, never a smaller glow image that crops or floats), `splitimage` (delete the small glow image behind the headline word, keep the headline on the plain ground).
**Proof:** `compare` (two columns, left = today or option A, right = Hive on Violet 50, 3 to 5 points each), `competitors`, `stats` (2 to 4 numbers, real figures only, Sunrise light), `chart`, `diagram`, `quote`, `logos`, `longform`.
**Plan and close:** `process`, `roadmap`, `rollout`, `pricing`, `links`, `closing` (dark ground, CTA of 1 to 3 words), `prefooter`.

## Roadmap requests
If the person mentions a roadmap, always use the `roadmap` layout (Now / Next / Later), even when there are no set dates. The layout works without dates: the columns carry the order and each has a status word (Shipped, In progress, Planned).
- Don't ask for dates first and don't invent any. Sort items into Now, Next and Later from what the person told you, up to 3 items each.
- Don't swap in `rollout` (the dated Gantt) unless the person asks for a timeline with weeks or months. If they give quarters, you may label the columns with them.
- Keep the "Roadmap items can change" line in the footer. Replace its `[Date]` with the month and year of the deck, not a delivery date.
- Only include items the person says are approved to share with customers. If unsure, ask once.

## Look in numbers (1920 x 1080, so you can sanity-check a copied slide)
- Ground `#fbfcfe` (Paper). Headings `#0d1b3e` (Navy). Body `#4e4f52`. Action and rules `#5260ee`. Eyebrow and links `#3b45c4`. Soft fill `#f4f3ff`. Card border `#e3e5ee`, white fill.
- Margins: 112px left and right. Eyebrow at top 104 (26px, 700, `#3b45c4`). Title at top 152 (Inter Tight 68px, 700, line-height 1.05, letter-spacing -0.02em). Content starts at about y 360 to 400 and ends by y 940.
- Footer row: Hive logo at left 112, top 1000, 124 x 30. Source line centered. Page number right-aligned at x 1608, 24px. Nothing else below y 940.
- Cards: radius 24, padding 48, gap 32, 2px border. Card heading Inter Tight 40 to 44px, body 26 to 30px.
- Big numbers: Inter Tight 152px, 700, letter-spacing -0.04em, with a 3px `#5260ee` top rule.
- Cover title 104px, closing title 128px, both Inter Tight 700 with tight tracking. Closing ground `#0d0d0f`, subtitle `#c9cce0`, button `#5260ee`, radius 16.
- Fonts: Inter Tight (headings), Inter (body), Roboto Mono (Buzz output, timestamps).

## Light and color
One light per slide, chosen by meaning: **Sunrise** (from the bottom) for results and finished work, **Daylight** (from the top) for collaboration and overviews, **Dusk** (from the top right) for handoffs, automation, Buzz and the closing. Use the template's own backgrounds. Never invent a gradient, never blend Honey straight into Violet, and never put body text on a gradient. Never leave a floating gradient or glow image behind a headline word or any other text.

## Logo
Always the real Hive logo file already in the layout. Never a text stand-in, grey box or retyped wordmark. Use the white or reversed logo on dark and strong-gradient grounds, as the layout does.

## Other companies' logos
When the person asks for another company's logo (a customer on a cover, a logo wall, a competitor comparison), find the real logo in this order:
1. **Wikimedia Commons first** (commons.wikimedia.org). Use WebSearch and WebFetch to find the company's logo file page and its direct file link. Prefer the SVG and the current version of the logo.
2. **If Wikimedia doesn't have it, the company's own website.** Look for a press, brand or media page first, then the logo in the site header. Use the company's official site only, not third-party logo collections.
3. Use the logo exactly as found. Don't recolor, redraw, stretch, crop or add effects. If a light and a dark version exist, pick the one that reads on the slide's ground. For Google Slides, convert SVG to a transparent PNG at least 2x the display size.
4. Put it in the layout's logo slot (`logos`, `cover` and similar). On a logo wall, keep every logo at a consistent visual height.
5. If you can't fetch it (a site blocks the download, or the file won't save), don't redraw it or type the company name as a stand-in. Leave a clearly marked `[Customer logo]` placeholder in that slot, tell the person which logo is missing, and ask them to attach it.
6. Tell the person where each logo came from (Wikimedia or the company's site).

This is only for other companies. Hive's own logo always comes from the real file already in the layout, never from the web.

## Voice
Short, tight, a little quirky, like a teammate who already did the thing. Headlines 2 to 5 words, sentence case. Benefit first, then how. At most one wink per deck. Second person, contractions, curly quotes. No em-dashes. Never use: unlock, seamless, elevate, empower, leverage, robust, revolutionize, game-changing, delve, "in today's fast-paced world", "X isn't just Y, it's Z". Product names exact: Hive, Buzz (AI), Sidekick (meeting assistant), Hive OS.

## Before you hand over
- Replace every bracket placeholder (`[Presenter name]`, `[customer data, date]`, `[N]`). If a real figure isn't known, say so in your reply and leave the bracket visible, never invent a number or quote.
- The template's speaker notes start with "Layout: ...". Replace them with real speaker notes or delete them, because anyone who opens the deck can read them.
- Every slide still has the footer row, correct page number and logo.
- Tell the person which layouts you used and anything you cut.
- Then ask about Google Slides (see Google Slides handoff).