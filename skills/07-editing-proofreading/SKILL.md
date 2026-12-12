---
name: editing-proofreading
description: Edit and proofread content before publishing — fix grammar, tone and readability, verify every fact, price, name and number against the client's real data, and catch the errors AI drafts hide. Use when the user asks to proofread, edit, check or polish text, or says "proofread this", "check this draft", "fix the grammar" or "final check before publishing".
---

# Editing & Proofreading

## When to use it

The last pass before anything is published, every time — including
drafts that "look fine". AI drafts hide a specific class of error:
fluent sentences containing invented prices, wrong city names,
confident claims nobody verified. Editing catches the language
problems; proofreading catches the surface errors; the fact-check
catches the expensive ones. Never publish straight from Skill 03
without this pass.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- The draft, with its source note (Skill 03) listing where claims
  came from and any `[NEEDS]` markers still open
- `business.json` as the fact source: name spelling, address,
  phone, hours, services, areas, prices
- The audience note (`work/<client>-audience.md`, Skill 06) for
  tone words and banned words
- The client's style choices: US/UK spelling, date format, how
  prices are written, capitalisation of service names
- Anything that must stay word-for-word: legal lines, offer
  terms, disclaimers

## Exact steps

1. **Fact-check first, grammar last.** Go through the draft and
   highlight every verifiable claim: prices, timeframes, city
   names, service names, phone, hours, credentials, statistics.
   Check each against `business.json` or its named source.
   Anything unverifiable gets deleted, softened to a true
   statement, or marked "not checked" for the client — never
   left in because it "sounds right".
2. **Hunt the AI tells.** Delete or rewrite: filler openers ("In
   today's fast-paced world"), hype words ("unlock", "delve",
   "game-changer", "look no further"), empty superlatives
   ("best", "leading", "#1") with no proof, and sentences that
   could sit unchanged on any competitor's site.
3. **Check tone against the audience note.** Read as the primary
   reader (Skill 06). Flag sentences that are too salesy, too
   technical, or too casual for the three tone words. Fix by
   rewriting the sentence, not by swapping one adjective.
4. **Fix readability.** Break sentences over ~25 words. One idea
   per paragraph; short paragraphs for phone readers. Headings
   every few paragraphs so the page scans. Lists where the text
   is secretly a list ("we offer A, B, C and D" becomes bullets).
5. **Check structure promises.** Every heading's section must
   deliver what the heading promises. The opening must answer
   the main question. The CTA must be one clear next step with
   the correct phone number or link — click-test links, dial-
   check the number against `business.json` digit by digit.
6. **Proofread the surface.** Spelling (one variant throughout),
   grammar, punctuation, capitalisation of names and services,
   consistent price/date formats, no double spaces, no leftover
   `[NEEDS]`, `[TODO]`, or placeholder text. Read backwards
   paragraph by paragraph to catch what skimming misses.
7. **Check names and numbers character by character.** Business
   name, city names, staff names, phone, address, prices, dates.
   These are the errors clients notice and customers act on.
   Copy them from `business.json`, never from memory.
8. **Confirm claims compliance.** Regulated services (medical,
   financial, legal) have rules about results language. "Results
   vary" where required, no guaranteed outcomes, no before/after
   claims without real, permitted evidence. If unsure, flag it
   for the client instead of guessing.
9. **Check accessibility basics.** Heading order makes sense
   (H1, then H2s, no skipped levels for looks), images have honest
   alt text, link text says where it goes ("book a consultation",
   not "click here"), and no meaning is carried by colour or
   formatting alone. These help real readers and search engines
   at the same time.
10. **Return a clean copy plus a change list.** Save as
   `work/<client>-<page>-final.md`: the edited text ready to
   publish, and a short list of what changed and anything still
   marked "not checked" for the client to confirm. The client
   approves the final; the editor does not publish silently.

## Output

- `work/<client>-<page>-final.md` — edited, proofread, fact-
  checked text ready for client approval
- A change list: facts corrected, claims softened, errors fixed
- Any remaining "not checked" items named plainly, never buried

## Quality bar

- Every price, number, name, city and claim verified against
  `business.json` or a named source — or removed/marked.
- No AI filler phrases, no unproven superlatives, no fake urgency.
- Tone matches the audience note's three words throughout.
- Phone number and links checked character by character.
- Zero placeholders (`[NEEDS]`, `[TODO]`) remain in the final.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Draft reads fine but a price is wrong | Fact-check was skipped or done from memory. Verify every number against `business.json` and the client. |
| Editing keeps changing meaning | Edit in passes: facts, then tone, then surface. Do not rewrite sentences you only meant to punctuate. |
| Client spots their name/city misspelled | Names get character-by-character checks against `business.json`, copied, never typed from memory. |
| Tone drifts between sections | Different writers or AI sessions. Re-check each section against the audience note's tone words. |
| "Not checked" items keep shipping | The change list is not being read. Put unresolved items at the top and get explicit client sign-off. |
