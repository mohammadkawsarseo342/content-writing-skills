---
name: improving-rewriting
description: Improve or rewrite existing content so it is clearer, stronger and more engaging — cut filler, sharpen answers, add the client's real detail, and fix pages that read like generic AI text without inventing new claims. Use when the user asks to improve, rewrite, refresh or fix a page or post, or says "make this better", "rewrite this", "this sounds like AI" or "improve this content".
---

# Improving & Rewriting

## When to use it

When a page already exists but underperforms: it reads generic,
buries the answer, repeats itself, or was clearly AI-generated and
never human-edited. Also use it as the second pass on a fresh
draft from Skill 03. Improving is not rewording for its own sake —
every change should make the page clearer, more useful, or more
true. If the page answers the wrong question entirely, go back to
Skill 01/02 instead of polishing the wrong piece.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- The current text, copied exactly (URL + date pulled), so changes
  can be compared and undone
- Why it is being improved: not ranking, not converting, sounds
  generic, facts outdated, client complaint — the fix differs
- The client's current real facts: prices, services, areas, hours
  may have changed since the page was written — confirm, do not
  assume the old page is right
- Any performance data the client can share (Search Console
  queries for the URL). If none, say "not available" and improve
  on usefulness alone — do not invent traffic numbers
- Sections that must not change: legal wording, offer terms,
  anything the client already approved word-for-word

## Exact steps

1. **Diagnose before rewriting.** Read the page as a buyer. Mark:
   where the answer is buried, filler sentences, repeated points,
   claims with no proof, outdated facts, missing local detail.
   Write the diagnosis in 5 bullets maximum. No diagnosis, no
   rewrite — random rewording wastes the client's money.
2. **Check the facts against `business.json`.** Every price,
   service, area, hour and phone number on the page must match
   current reality. Flag mismatches for the client to confirm.
   An improved page with a wrong phone number is worse than the
   old one.
3. **Fix the opening first.** The first two sentences must answer
   the page's main question directly. Cut throat-clearing intros
   ("Welcome to…", "In today's world…"). If the reader has to
   scroll to learn what the page offers, the rewrite has failed.
4. **Cut filler, keep meaning.** Delete sentences that add no
   information. Merge repeated points into one strong statement.
   Shorten long sentences. Aim to say the same true things in
   fewer, clearer words — then use the saved space for real
   detail, not more adjectives.
5. **Add what only this client can say.** Real process detail, a
   real local reference, a real example from their work, a real
   photo with an honest caption. This is the difference between
   "rewritten" and "improved": original detail a competitor
   cannot copy.
6. **Strengthen headings into questions.** Where a heading is a
   label ("Our Services"), consider the customer's question
   ("What does X include?"). Keep the heading order logical; do
   not reshuffle structure just to look busy.
7. **Soften or prove every claim.** "Best", "leading", "#1",
   "guaranteed results" — either the client proves it, or it
   becomes a plain true statement ("licensed and insured since
   [year]" only if verified). Never upgrade a claim during a
   rewrite.
8. **Keep what already works.** If a section is clear and true,
   leave it. Rewriting everything risks breaking rankings,
   approved wording, and the client's trust. Change with a reason,
   note the reason.
9. **Protect the URL and existing links.** A rewrite does not
   change the page URL unless there is a strong reason and a
   redirect plan — changing URLs casually breaks links, shares
   and rankings the page already earned. Keep heading anchors
   stable where other pages link to them.
10. **Deliver a change summary.** Save the rewrite as
   `work/<client>-<page>-rewrite.md` with a short list: what
   changed and why, what facts the client must confirm, what was
   deliberately left alone. The client approves before anything
   is published.

## Output

- `work/<client>-<page>-rewrite.md` — improved text, clearer
  opening, filler cut, real detail added, claims provable
- A 5-bullet diagnosis of what was wrong
- A change summary with facts for the client to confirm

## Quality bar

- The main question is answered in the first two sentences.
- Every fact matches current `business.json` or is flagged for
  client confirmation.
- No claim got stronger during the rewrite; unprovable claims
  were softened or removed.
- At least one real, client-specific detail added that was not
  there before.
- Nothing the client approved word-for-word was changed silently.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Rewrite is just synonyms swapped | You skipped the diagnosis. Go back: buried answer, filler, missing detail — fix those, not vocabulary. |
| Page got longer, not better | Cut first, add second. If length grew, the added words must be real detail, not adjectives. |
| Client rejects the new tone | Compare against pages they like (Skill 06). Match their voice; do not argue for yours. |
| Old page had wrong facts you repeated | Facts check (step 2) was skipped. Verify against `business.json` and the client before any rewrite ships. |
| Rankings dropped after publishing | Compare old vs new: did you remove the section that answered the ranking query? Restore it, improved, and re-check in Search Console. |
