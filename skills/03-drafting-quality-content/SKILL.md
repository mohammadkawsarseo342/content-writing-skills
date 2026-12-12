---
name: drafting-quality-content
description: Draft a service page, location page or blog post from an approved outline using the client's real facts — AI writes the first draft, the human adds experience and checks every claim before anything is published. Use when the user asks to write a draft, write a page or post, or says "draft this", "write the content", "first draft" or "write it up".
---

# Drafting Quality Content

## When to use it

After Skill 02 (Content Outlining) produced an approved outline
with the client's real facts filled in. This skill turns that
outline into a readable first draft fast. Be clear about the deal:
AI is the helper, not the writer. Claude drafts from the client's
facts; a human adds real experience, checks every claim, and owns
the final words. AI alone does not rank — helpful, original
content does.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- The approved outline (Skill 02) with `[NEEDS]` gaps filled by
  the client, or explicitly agreed to publish without them
- The client's real facts: services, process, prices (only if
  published), areas served, hours, phone — from `business.json`
  and the outline, nowhere else
- One or two examples of the client's existing voice, if they have
  pages they like (Skill 06 covers tone in depth)
- Real photos to reference, if the page will use them — never
  describe a photo that does not exist
- Words the client bans or requires: claims they cannot make,
  terms their industry regulates, exact offer wording

If the outline still has unfilled `[NEEDS]` gaps, draft around
them with visible markers. Do not let the draft quietly invent a
price, a timeframe, or a result.

## Exact steps

1. **Paste the facts before asking for words.** Give Claude the
   outline, the relevant `business.json` fields, and one clear
   instruction: "Use only these facts. If something is missing,
   write [NEEDS] instead of inventing it." Facts first, prose
   second — reversing the order is how invented details sneak in.
2. **Draft section by section, not all at once.** One H2 at a
   time, in outline order. Short sections stay on-topic; a single
   "write 1,500 words" prompt drifts, repeats itself, and pads.
3. **Answer first, explain second.** Each section opens with the
   direct answer to its heading question in 1–2 sentences, then
   the detail. Readers and Google both reward the page that
   answers fast and honestly.
4. **Write like the business talks.** Plain words, short
   sentences, second person ("you"). Ban the filler phrases:
   "in today's fast-paced world", "look no further", "unlock",
   "delve", "game-changer". If a sentence could sit on any
   competitor's site unchanged, rewrite it with a real detail.
5. **Add the human layer.** This is the step that makes content
   original: the client's real process detail, a real local
   reference (the neighbourhood, the weather, the local rule), a
   real "what we see every week" observation, a real photo
   caption. Ask the client for one such detail per section if you
   do not have it.
6. **Keep claims provable.** Every number, price, timeframe and
   result must trace to `business.json`, the outline, or a named
   source. Delete "leading", "best", "#1" unless the client can
   prove it. Testimonials only if they are real and the client
   has permission to publish them.
7. **Write the call to action plainly.** One next step: call this
   number, book here, request a quote. Use the real phone number
   from `business.json`. No fake urgency ("only 2 spots left!")
   unless it is true and the client confirmed it today.
8. **Read it aloud (or have Claude read it back).** Mark every
   sentence that sounds like a brochure instead of a person.
   Those get rewritten in Skill 04 (Improving & Rewriting) — do
   not polish and fact-check in the same pass.
9. **Save the draft with its sources.** Save as
   `work/<client>-<topic>-draft.md`, with a short source note at
   the top: which facts came from the client, which `[NEEDS]`
   remain. The editor (Skill 07) needs to know what to verify.

## Output

- `work/<client>-<topic>-draft.md` — full draft in outline order,
  direct answers first, real facts only, `[NEEDS]` markers where
  facts are still missing
- A source note listing where each claim came from
- A draft ready for Skill 04 (improve) and Skill 07 (edit), not
  ready to publish as-is

## Quality bar

- Every claim traces to `business.json`, the approved outline, or
  a named source — nothing invented, nothing "typical".
- Each section answers its heading question in the first two
  sentences.
- At least one real, client-specific detail per section that a
  competitor could not copy-paste.
- No filler phrases, no keyword stuffing, no fake urgency.
- A human has read it and added or confirmed the experience
  layer before it goes near the website.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Draft sounds generic, could be any business | The facts were not pasted in, or the human layer is missing. Add real process, local detail and photos; cut interchangeable sentences. |
| Draft invents a price or timeframe | The `[NEEDS]` rule was not enforced. Delete the invention, mark the gap, ask the client. Re-draft that section with facts pasted. |
| Draft is twice the planned length | Padding crept in. Cut repeated points and throat-clearing intros; keep the direct answers. |
| Every paragraph starts the same way | Draft section by section with varied openings: answer, example, process step, customer question. |
| Client says "this does not sound like us" | Get two pages they like and one they hate, note the differences, and re-draft in that voice (Skill 06). |
