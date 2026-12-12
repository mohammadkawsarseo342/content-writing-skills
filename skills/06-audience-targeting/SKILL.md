---
name: audience-targeting
description: Adjust content tone, reading level and examples for the actual readers of a local service business — homeowners, patients, busy parents, landlords — so the page speaks to the buyer who books, not to everyone and no one. Use when the user asks who content is for, to change tone for an audience, or says "target audience", "tone for customers", "write for homeowners" or "who is this for".
---

# Audience Targeting

## When to use it

Before drafting (to set the voice) or when a draft feels off —
too technical, too salesy, talking to the wrong person. Local
service content fails when it is written for "everyone": a MedSpa
page for first-time patients reads differently from one for
regulars; a roofing page for a homeowner with a leak reads
differently from one for a property manager. This skill names the
reader and tunes tone, examples and detail level to them. It pairs
with Skill 03 (Drafting) and Skill 04 (Improving).

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- Who actually books this service: ask the client who their best
  customers are — age range, homeowner/renter, first-timer/regular,
  price-sensitive/premium. Their answer beats any persona template
- What that reader worries about: cost surprises, safety, time,
  mess, being sold to — from real calls and reviews, not invented
- The client's existing voice: 2 pages/posts they like, 1 they
  hate, and words they never use
- Reading context: most local buyers read on a phone, quickly,
  often stressed (a leak, a pain, an event coming up)
- Anything the audience must not be promised: regulated claims,
  results that vary, prices that depend on assessment

If the client has never thought about their audience, say so and
build the profile from their real reviews and call questions
instead of inventing a persona with a fake name and stock photo.

## Exact steps

1. **Name the one primary reader.** One sentence: "A [homeowner /
   patient / parent] in [city] who needs [service] and is worried
   about [main worry]." Secondary readers can exist; the page is
   written for the primary one. Writing for two audiences at once
   usually serves neither.
2. **List what they already know and do not know.** A first-time
   Botox patient needs "what happens during the appointment"; a
   regular needs "what is new". Cut explanations the reader does
   not need, add the ones they are silently asking for.
3. **Set the tone in three words.** E.g. "calm, plain, honest" or
   "warm, expert, no-pressure". Every draft sentence gets checked
   against those three words. If the client's real voice is
   formal, do not force casual slang; if they are friendly, do
   not write like a law firm.
4. **Match reading level to the reader.** Short sentences, plain
   words, jargon explained or removed. Technical terms stay only
   when the reader uses them too — and get a plain-English gloss
   the first time ("RF (radiofrequency) skin tightening").
5. **Choose examples from their life.** A landscaping page for
   busy parents talks about weekends back and safe play areas; for
   landlords, about low maintenance and tenant-ready yards. Same
   service, different proof. Examples must be real situations the
   client actually handles — not invented case studies.
6. **Answer their top worry early.** Price worry → explain what
   affects cost and how quotes work. Safety worry → credentials,
   process, aftercare. Time worry → how long it takes and what
   happens next. Burying the worry under marketing copy loses
   the booking.
7. **Tune the call to action to their readiness.** Urgent problem
   (leak, pain): "Call now" with the real number. Researching
   reader: "See prices / read the guide / book a consultation".
   One CTA per page, matched to intent — not three competing asks.
8. **Test the draft against the profile.** Read it as that reader:
   Would they understand every sentence? Feel spoken to, not sold
   to? Find their worry answered? Mark sentences that fail and
   fix them in Skill 04. If possible, have the client read it as
   their customer would.
9. **Write the audience note.** Save as
   `work/<client>-audience.md`: primary reader sentence, worries,
   tone words, banned words, example types, CTA style. Every
   future draft (Skill 03) starts by reading this file, so voice
   stays consistent across writers.

## Output

- `work/<client>-audience.md` — primary reader, worries, tone
  words, reading level, example guidance, CTA style
- A draft checked sentence-by-sentence against that profile
- A shared voice reference so every writer (human or AI-assisted)
  sounds like the same business

## Quality bar

- The primary reader is named in one sentence, based on the
  client's real customers — not an invented persona.
- Tone is set in three words and the draft actually matches them.
- The reader's top worry is answered early, honestly.
- Jargon is explained or removed; a stressed phone reader can
  follow every sentence.
- Examples are real situations this client handles; no invented
  case studies, names, or results.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Draft tries to speak to everyone | Pick the primary reader and rewrite for them. Others can still read it; they are just not the target. |
| Tone feels salesy or pushy | Remove pressure words and fake urgency. Replace with process, proof and a plain next step. |
| Too technical for buyers | Explain or cut jargon. Keep the term only if customers search and say it themselves. |
| Client says "our customers are premium" but copy chases discounts | Align examples, proof and CTA with the premium reader; drop bargain language. |
| Every writer sounds different | The audience note was not shared. Make `work/<client>-audience.md` required reading before drafting. |
