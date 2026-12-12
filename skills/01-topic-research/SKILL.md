---
name: topic-research
description: Research content topics, angles and questions for a local service business before writing — from the client's real services, real customer questions and competitor pages — so every piece answers something a real buyer asked. Use when the user asks for content ideas, blog topics, what to write about, or says "topic research", "content ideas", "what should I write" or "blog topics".
---

# Topic Research

## When to use it

Before writing anything new for a client: a blog post, a service
page, a location page, a social series. Good research means the
piece answers a real question from a real buyer, in the city the
business actually serves. Skipping this step is how you end up with
generic AI filler that nobody reads and Google ignores. The output
of this skill feeds Skill 02 (Content Outlining).

## Inputs needed — do not guess

Read `templates/business.json` for this client first. You need,
verified from the client or their own accounts — never invented:

- Services list with the real service names and service areas
  (cities/neighbourhoods actually served)
- The questions customers actually ask: front-desk notes, call
  logs, WhatsApp/Facebook messages, Google Business Profile Q&A,
  review text — ask the client for these, do not invent them
- Existing pages on the site (so you do not research a topic that
  already has a page — that is a refresh job, not a new piece)
- 3–5 competitor pages ranking for the same service + city, to see
  what they cover and what they miss
- Any keyword data the client already has (Search Console queries,
  a keyword tool export). If none exists, say "not available" —
  do not invent search volumes

If the client cannot share real customer questions, say so in the
research file and work from services + competitor gaps only.

## Exact steps

1. **List the money services.** From `business.json`, pick the
   services the client wants more of. Every topic must connect to
   one of them. A topic with no service behind it is a hobby post,
   not client content.
2. **Collect real questions.** Paste the client's real customer
   questions into Claude and ask it to group them by service and
   by intent: price/cost, how it works, how long it takes, is it
   safe, comparisons, "near me" / location questions. Keep the
   customer's exact wording — that wording becomes headings later.
3. **Check what already exists.** List the client's current pages.
   Mark each question: already answered (link to that page),
   partly answered (refresh candidate), or not answered (new topic
   candidate). Never plan a second page for the same question —
   duplicate pages compete with each other.
4. **Scan competitors honestly.** Open the top competitor pages for
   the service + city. Note: what questions they answer, what they
   skip, whether they show real prices, real photos, real local
   detail. Do not copy their text or their claims. The gaps they
   leave are your angles.
5. **Generate angles, not just titles.** For each unanswered
   question, ask Claude for 3 angles: the practical angle (cost,
   time, process), the local angle (this city, this weather, these
   rules), and the experience angle (what the client's team sees
   every week). The client picks the angle only they can write —
   that is what makes the piece original.
6. **Score each topic.** Rate every candidate on three things:
   buyer intent (will a reader plausibly book?), uniqueness (can
   this client say something competitors cannot?), and effort
   (does the client have the facts/photos to support it?). Drop
   topics that score low on intent, however easy they are.
7. **Check for invented data.** Read the topic list back. Delete
   any topic built on a statistic, price, or claim nobody verified.
   If a topic needs a number, write "needs client number" next to
   it — the number comes from the client or a named source, or the
   topic does not run.
8. **Write the research file.** Save as
   `work/<client>-topic-research.md`: the grouped real questions,
   the already-answered map, competitor gaps, and the scored topic
   list with the chosen angle for each. Mark anything unverified
   as "not checked".
9. **Hand over the shortlist.** Give the client the top 5–10 topics
   with one line each on why. The client confirms which ones run —
   they know their customers better than any tool.

## Output

- `work/<client>-topic-research.md` — grouped real questions,
  existing-page map, competitor gaps, scored topic list with
  chosen angles
- A shortlist of 5–10 topics, each tied to a service in
  `business.json` and a real customer question
- A "needs from client" list: facts, prices, photos or quotes the
  chosen topics depend on

## Quality bar

- Every topic traces to a real customer question or a named
  competitor gap — not to a keyword tool guess.
- No topic duplicates a page the client already has.
- No search volume, ranking, or traffic number appears unless it
  came from the client's own account export, dated.
- Each chosen angle is something this client can say from real
  experience.
- No ranking promise — research improves the odds, it does not
  guarantee position.

## Failure fixes

| Symptom | Fix |
| --- | --- |
| Topic list is generic ("10 tips for…") | Go back to real customer questions. If none exist, ask the client what callers asked this week and use that. |
| Every topic needs a statistic you do not have | Drop the statistic angle. Use the client's own process, prices and experience instead. |
| Competitor pages all look the same | That is the opportunity: write the piece with real local detail, real photos and the questions they skipped. |
| Client wants a topic for a service they do not offer | Stop. Content must match `business.json`. Either the service is real and gets added to the file, or the topic does not run. |
| Keyword data is missing | Say "not available" and research from questions + Search Console queries the client can export for free. |
