# 10 Claude Skills for Better Content Writing

Use Claude to write, improve and scale high-quality content
faster and more effectively.

Save a skill once. Use it again for every client site — MedSpa,
roofing, landscaping, or any local service business.

AI is the helper, not the writer. These skills use Claude for
research, outlines and first drafts — then a human adds real
experience, real prices and real local knowledge, and checks
every claim. AI alone does not rank; helpful, original content
does.

This repo is the 10 skills from the Facebook post
"10 Claude Skills for Better Content Writing".

## The 10 skills

| # | Skill | What it does |
| --- | --- | --- |
| 1 | `topic-research` | Get relevant ideas, angles and outlines quickly |
| 2 | `content-outlining` | Create a clear, logical structure before writing |
| 3 | `drafting-quality-content` | Generate well-written, relevant drafts in minutes |
| 4 | `improving-rewriting` | Make content clearer, stronger and more engaging |
| 5 | `seo-optimization` | Add target keywords naturally, follow on-page best practices |
| 6 | `audience-targeting` | Adjust tone and style for your ideal readers |
| 7 | `editing-proofreading` | Fix grammar, tone and readability issues |
| 8 | `writing-variations` | Create headlines, meta descriptions and multiple versions |
| 9 | `repurposing-content` | Turn one piece into blogs, social posts and more |
| 10 | `content-strategy-support` | Content topics, clusters and a publishing plan |

## How to use

New here? Read `examples/medspa-service-page-example.md`
once to see the full workflow before starting.

### 1. Copy the business info template

For each client, copy `templates/business.json` to
`work/<client>-business.json` and fill it in from the client's
website — name, address, phone, services, cities served.
Never invent these. Every skill reads that file first.

### 2. Install the skills

**Claude Code / Muse:**
```bash
cp -r skills/* ~/.claude/skills/
# or, for this project only:
cp -r skills/* .claude/skills/
```

**Muse (custom skills):**
Copy a skill folder into your custom-skills folder and use it
the same way as any other skill.

### 3. Use them in order for a new piece of content

1. Content Strategy Support (10) — which cluster, which topic, when?
2. Topic Research (01) — what do real customers actually ask?
3. Audience Targeting (06) — who is this for, what tone?
4. Content Outlining (02) — structure and real facts before writing
5. Drafting Quality Content (03) — AI drafts, human adds experience
6. Improving & Rewriting (04) — clearer, stronger, no filler
7. SEO Optimization (05) — keywords naturally, links, title and meta
8. Writing Variations (08) — headline and meta options to choose from
9. Editing & Proofreading (07) — fact-check, grammar, final pass
10. Repurposing Content (09) — one piece becomes posts, email, FAQ

## Rules every skill follows

- **Real data only.** No invented prices, rankings, search volume,
  traffic numbers, reviews or results. If it is not verified,
  it says "not checked" / "not available".
- **No ranking promises.** Good content is eligibility, not a
  guarantee of ranking. Track and report honestly.
- **No fake claims.** Never invent a result, a client, a review,
  a testimonial or a before/after number.
- **A human edits every draft.** AI researches, outlines and
  drafts; a person adds real experience and checks every claim
  before anything is published.
- **Business facts come from the client.** Name, city, services,
  prices and hours are copied from `business.json`, never
  invented. Never ask for a password in chat.

## Repo layout

```text
content-writing-skills/
  README.md
  LICENSE
  examples/
    medspa-service-page-example.md   Full worked example
  templates/
    business.json          Fill in once per client
    business-example.json  Sample, filled in — copy the format
    content-brief.md       Brief template for one piece
    headline-formulas.md   Headlines for local services
    meta-title-description.md   Title and meta formulas
    social-caption.md      Caption structures, fill in blanks
  skills/
    01-topic-research/SKILL.md
    02-content-outlining/SKILL.md
    03-drafting-quality-content/SKILL.md
    04-improving-rewriting/SKILL.md
    05-seo-optimization/SKILL.md
    06-audience-targeting/SKILL.md
    07-editing-proofreading/SKILL.md
    08-writing-variations/SKILL.md
    09-repurposing-content/SKILL.md
    10-content-strategy-support/SKILL.md
```

## FAQ

**Will AI-written content rank on Google?**
AI alone, no. Pages drafted by AI and published unchecked
tend to be generic, and generic does not compete. What
can compete is helpful, original content: AI for research,
outlines and first drafts, then a human adds real
experience, real facts and careful editing. That is the
workflow these skills teach. No one can guarantee a
ranking, and you should not trust anyone who does.

**Do I need Claude Code?**
No. Claude Code is one option. You can also paste a skill
into a Claude.ai Project, or copy a skill folder into
Muse custom skills — see the install options above.
The skills are plain text instructions; they work
wherever Claude can read them.

**Can I use these for clients?**
Yes. The pack is MIT licensed, so you can use it for your
own business or for client work, and adapt it as you like.
See `LICENSE`.

**What if I don't know the business facts?**
Leave the field empty in `business.json`, mark the gap
`[NEEDS]` in the brief, and ask the client. Never invent
a price, an hour, a service or a city to fill a gap — one
invented fact on a live page costs more trust than a
missing paragraph. `templates/business-example.json`
shows how a filled file looks.

**How long does one piece of content take?**
It depends on the research and the editing, not the
drafting. Claude can draft a page in minutes; collecting
real facts, adding the human layer and fact-checking
every claim is the slow part, and it is also the part
that makes the content worth publishing. These skills
speed up the drafting. They do not speed up honesty, and
they are not meant to.

## Licence

MIT — see `LICENSE`. Use it for your clients, share it, improve it.
