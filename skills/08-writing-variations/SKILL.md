---
name: writing-variations
description: Create headline, title, meta description and copy variations from one approved piece — options the client can choose from or test, all saying only what the page actually proves. Use when the user asks for headline options, title ideas, meta descriptions, alternatives, or says "give me variations", "headline options", "title ideas" or "different versions".
---

# Writing Variations

## When to use it

When one piece of content needs options: headline choices for a
post, title tags and meta descriptions for a page, opening lines,
CTA wording, or shorter/longer versions of the same message.
Variations are for choosing and testing — not for publishing five
near-identical pages. Every variation must say only what the
underlying page proves; a clever headline that overpromises is a
complaint waiting to happen.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- The approved piece the variations come from (draft or published
  page), so every option matches its real content
- Where each variation will run: page title, blog headline,
  social post, ad, email subject — length and tone differ by place
- The audience note (`work/<client>-audience.md`, Skill 06): tone
  words, banned words, the reader's main worry
- Any real numbers allowed in headlines: real prices, real
  timeframes, real counts — only if verified in `business.json`
  or by the client
- Character limits for the slot (title tag ~50–60, meta ~140–160,
  social hooks short) — check the actual platform, do not guess

## Exact steps

1. **Extract the provable core.** Write the one true promise of
   the piece in a plain sentence: what it answers, for whom,
   where. Every variation is a different door into that same
   promise — none may promise more than the page delivers.
2. **Generate by angle, not by synonym.** Ask Claude for options
   in distinct families: the direct answer ("How much does X cost
   in [city]?"), the worry ("Worried about X? Here is how it
   works"), the process ("What happens during your first X
   visit"), the local angle ("X for [neighbourhood] homes"), the
   plain statement ("X in [city], explained by the team that does
   it"). Five angles beat twenty rewordings of one.
3. **Write headlines a buyer would click honestly.** Specific
   beats clever. Numbers only when real ("3 things" only if the
   piece lists 3 things). No clickbait gaps the page does not
   close, no "you won't believe", no fake scarcity or deadlines.
4. **Write title tags and meta descriptions as a pair.** Title:
   service/question + city + business. Meta: honest summary +
   one real reason to click. Check lengths; front-load the words
   that matter in case of truncation. Each page gets its own
   pair — never reuse the same meta across pages.
5. **Vary length deliberately.** Produce a short, medium and long
   version of key lines (headline, intro sentence, CTA) so the
   client can fit different slots without rewriting under
   pressure. Label each with its character count.
6. **Check every variation against the facts.** Read each option
   and ask: does the page prove this? Is the city served, the
   price current, the timeframe real? Delete options that drift
   beyond the evidence, however catchy they are.
7. **Check tone against the audience note.** Options that sound
   hypey, desperate, or off-brand get cut. The client should be
   choosing between good options, not rescuing bad ones.
8. **Present a shortlist, not a dump.** Deliver 5–8 options
   grouped by angle, each with a one-line note on when to use it.
   Recommend one and say why. Save as
   `work/<client>-<piece>-variations.md` so unused options are
   kept for future posts (Skill 09).
9. **Record what was chosen and why.** When the client picks,
   note it in the file. Over time this builds a picture of the
   voice that works for this audience — real evidence, not taste
   arguments.
10. **Test honestly, one variable at a time.** If variations are
    tested (two social hooks, two email subjects), change only
    the headline, keep everything else identical, and compare
    real numbers from the platform — clicks, calls, replies.
    Small local audiences give noisy data; say so instead of
    declaring a winner from three clicks.

## Output

- `work/<client>-<piece>-variations.md` — 5–8 headline/title/meta
  options grouped by angle, with character counts and use notes
- One recommended option with the reason
- Unused options saved for repurposing (Skill 09), not published
  as duplicate pages

## Quality bar

- Every variation promises only what the page actually proves.
- Options differ by angle, not just by swapped synonyms.
- Numbers, prices and timeframes in headlines are verified real.
- Title/meta lengths fit their slots; no two pages share a meta.
- Tone matches the audience note; no clickbait, no fake urgency.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| All options sound the same | Generate by angle families (direct, worry, process, local, plain) instead of asking for "more headlines". |
| Catchiest option overpromises | Cut it. A headline the page cannot cash in costs trust and bookings. |
| Client cannot choose from 20 options | Shortlist to 5–8, recommend one, explain why. Choice overload is not a service. |
| Variations published as separate pages | Stop — that is duplicate content. Variations are options for one slot, or raw material for Skill 09. |
| Meta descriptions identical across pages | Write each pair from that page's own content. Duplicated metas waste the click. |
