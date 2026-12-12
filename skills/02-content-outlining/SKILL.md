---
name: content-outlining
description: Turn a researched topic into a clear, logical outline before writing — one page, one topic, headings that answer real customer questions in the order a buyer asks them, with the client's real facts slotted in. Use when the user asks for an outline, structure, headings, or says "outline this", "content structure", "heading plan" or "how should this page be organised".
---

# Content Outlining

## When to use it

After Skill 01 (Topic Research) picks a topic and angle, before any
drafting. An outline is where a piece is won or lost: it decides
what the page answers, in what order, and which real facts it
needs. Drafting without one produces the rambling, repetitive text
readers recognise as AI filler. The outline feeds Skill 03
(Drafting Quality Content).

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- The chosen topic, angle, and the real customer question it
  answers (from Skill 01's research file)
- The target page type: service page, location page, blog post,
  FAQ page — each has a different structure
- The client's real facts for this topic: process steps, prices or
  price ranges (only if the client publishes them), time it takes,
  areas served, guarantees — from the client, never invented
- The existing pages this piece should link to and from
- Any must-include wording: legal disclaimers, licence numbers,
  offer terms — copied exactly from the client

If a fact the outline needs is missing, leave a clearly marked
gap — `[NEEDS: real price range from client]` — instead of letting
Claude fill it with a plausible invention.

## Exact steps

1. **State the one job of the page.** Write one sentence: "This
   page answers [question] for [buyer] in [city] and moves them to
   [call / book / request quote]." If you cannot write that
   sentence, the topic is not ready — go back to Skill 01.
2. **Pick the primary question and 3–6 supporting questions.** The
   primary question becomes the H1/title direction. Supporting
   questions become H2 headings, worded the way customers actually
   ask ("How much does X cost in [city]?", "How long does X
   take?"), not keyword-stuffed labels.
3. **Order by buyer logic, not by keyword list.** A buyer asks:
   what is it → is it right for me → how does it work → what does
   it cost → how long → why this business → what next. Put the
   direct answer early; do not bury price or process at the bottom
   to force scrolling.
4. **Slot the real facts under each heading.** Under every H2,
   list the specific client facts that belong there: the process
   step, the real price or "price depends on…", the service area,
   the photo to use. Headings with no real fact under them get cut
   or merged — they are where filler breeds.
5. **Mark every gap honestly.** Anywhere a fact, number, quote or
   photo is missing, write `[NEEDS: …]`. The outline is not
   approved until the client fills the gaps or agrees to publish
   without them. Never let the drafter guess them later.
6. **Plan internal links.** Note which existing pages this piece
   links to (the service page, the location page, a related post)
   and which pages should link back. One page, one topic: if a
   heading really belongs to another page, link to it instead of
   repeating it here.
7. **Set length by the question, not a word-count target.** A
   simple question needs a short page; a costly decision needs
   depth. Write the expected range (e.g. 600–900 words) and why.
   Padding to hit a number is how duplicate, thin content happens.
8. **Write the outline file.** Save as
   `work/<client>-<topic>-outline.md`: the one-job sentence, H1
   direction, H2/H3 tree with facts and `[NEEDS]` gaps under each,
   internal link plan, and the call to action.
9. **Plan the FAQ block, if the page earns one.** If real
   customer questions remain after the main sections, outline a
   short FAQ using their exact wording, each answer 2–3 sentences
   of verified fact. Do not invent questions to fill the block,
   and do not repeat a question the body already answered.
10. **Get the outline approved before drafting.** Send it to the
   client. Fixing structure now costs minutes; fixing a full draft
   costs hours. The client also fills the `[NEEDS]` gaps at this
   stage, while the questions are concrete.

## Output

- `work/<client>-<topic>-outline.md` — one-job sentence, heading
  tree with real facts and marked gaps, internal link plan, CTA
- A `[NEEDS]` list the client can answer in one reply
- An approved structure Skill 03 can draft against without
  inventing anything

## Quality bar

- One page, one topic, one primary question — stated in one
  sentence at the top of the outline.
- Every H2 is a question a real customer asked, in their wording.
- Every heading has at least one real client fact under it, or a
  marked `[NEEDS]` gap.
- No heading exists only to hold a keyword.
- Internal links are planned to real existing pages, checked
  against the site, not imagined.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Outline has 12+ H2s | The topic is really two pages. Split it, or cut to the questions this buyer actually asks. |
| Headings sound like ads ("Best X in Town!") | Rewrite as the customer's question. Claims need proof; questions need answers. |
| Client will not fill the `[NEEDS]` gaps | Publish without those facts and say so plainly on the page ("call for current pricing"). Never invent them. |
| Outline copies a competitor's structure | Rebuild from this client's real questions and process. Same headings as everyone else = same page as everyone else. |
| Draft keeps drifting off-outline | The outline was too vague. Add the fact list under each heading and re-approve before drafting again. |
