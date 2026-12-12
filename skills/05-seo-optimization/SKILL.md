---
name: seo-optimization
description: Optimise a finished draft for search without ruining it for readers — one clear topic per page, natural keyword use, helpful headings, title and meta description, internal links and local signals, with no keyword stuffing and no ranking promises. Use when the user asks to SEO a page, add keywords, optimise content, or says "SEO this", "add keywords", "optimise for Google" or "on-page SEO".
---

# SEO Optimization

## When to use it

After a draft exists and reads well for humans (Skills 03/04),
before publishing. SEO here means making the page easy for Google
to understand and easy for a buyer to act on — not stuffing
keywords until the text sounds robotic. Optimisation cannot save a
page with nothing original to say; if the draft is generic, fix
that first (Skill 04). No optimisation guarantees ranking, and
this skill never promises it.

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need:

- The finished draft and its one primary question/topic (Skill 02)
- The target service + city the page is about, from `business.json`
  service areas — only places the business actually serves
- The real keyword phrasing customers use, from Skill 01 research
  or the client's Search Console queries. If no keyword data
  exists, say "not available" and use the customer's own wording
  — do not invent search volumes or difficulty scores
- The list of existing pages to link to/from, with real URLs
- The current title tag and meta description, if the page exists

## Exact steps

1. **Confirm one page, one topic.** The page targets one service
   (or one question) in one area. If it tries to rank for three
   services in five cities, split it or narrow it — a page about
   everything ranks for nothing.
2. **Write the title tag for humans first.** Service + city +
   business name, in natural words, roughly 50–60 characters:
   "Roof Repair in Peoria, AZ | [Business]". No keyword lists, no
   ALL CAPS, no claim the page cannot prove.
3. **Write the meta description as an honest summary.** 140–160
   characters: what the page answers, the area served, one real
   reason to click (real process, real availability). No fake
   offers, no prices unless the client publishes them and they
   are current.
4. **Check the H1 matches the page's job.** One H1, stating the
   service/question plainly. H2s are the supporting customer
   questions from the outline. Headings describe content; they
   are not keyword containers.
5. **Use the keyword phrase naturally, then stop.** The primary
   phrase (service + city) belongs in the title, H1, first
   paragraph, and wherever it reads naturally after that. Read
   the page aloud: if a sentence sounds forced, rewrite it for
   the human. Keyword density targets are a myth — clarity wins.
6. **Add local signals that are true.** City and neighbourhood
   names where the work actually happens, the real address/phone
   if the client publishes them, service-area list matching
   `business.json`. Never claim areas the business does not serve
   to chase searches — that creates calls they cannot take and
   reviews they do not want.
7. **Link internally with descriptive anchors.** Link to the
   related service page, location page, and one helpful post,
   using anchor text that says what the reader gets ("see our
   roof repair process"), not "click here" and not exact-match
   keyword anchors repeated everywhere. Check every URL is real.
8. **Name images honestly.** File names and alt text describe the
   actual photo ("crew-replacing-shingles-peoria.jpg", alt: "Crew
   replacing damaged shingles on a Peoria home"). No keyword
   lists in alt text, no describing stock photos as the client's
   own work.
9. **Check for duplication.** Search the site for the same topic.
   If another page already targets it, merge or differentiate —
   two pages chasing the same query split their strength. Near-
   identical location pages with only the city swapped are thin
   duplication; each needs real local detail or should not exist.
10. **Record what you changed.** Save notes in
    `work/<client>-<page>-seo.md`: title, meta, heading check,
    links added, and anything marked "not checked". Honest notes
    make the next optimisation faster.

## Output

- The optimised draft: title tag, meta description, one H1,
  question-led H2s, natural keyword use, true local signals
- Internal links added with descriptive anchors, all URLs verified
- `work/<client>-<page>-seo.md` — change notes, with unverified
  items marked "not checked"

## Quality bar

- One page, one topic, one service area — stated and kept.
- Title and meta read like honest summaries a human would click.
- Keyword phrase appears naturally; reading aloud sounds like a
  person, not a robot.
- Every city named is in `business.json` service areas.
- No duplicate page on the site targets the same query.
- Image file names and alt text describe the real photo, with no
  keyword lists.
- No ranking promise made to the client — optimisation is
  eligibility and clarity, not a guarantee.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Text reads stuffed and robotic | Remove forced keyword repeats. Keep the phrase where it is natural; use plain synonyms elsewhere. |
| Page targets a city the client does not serve | Remove it. Optimise for real service areas only, or the client gets leads they cannot take. |
| Two pages compete for the same query | Merge into the stronger page, redirect the weaker, and update internal links. |
| Title tag is a keyword list | Rewrite as service + city + business name. Humans click sentences, not lists. |
| Client asks "will this rank #1?" | Answer honestly: nobody can promise that. This makes the page clear, useful and eligible; results get tracked in Search Console. |
