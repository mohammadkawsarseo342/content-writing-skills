# Worked Example: A MedSpa Service Page, Start to Finish

> **EXAMPLE — read this first.** Example Glow Med Spa is a
> fictional business. Every name, price, hour and detail in
> this file is made up to show the workflow. This is not a
> real client, and no rankings, traffic or results are
> claimed for this page. In real work, every fact comes
> from the client's own `business.json` and the client's
> own words — never from an example like this one.

This file walks one piece of content through the skills:
a Botox service page. Each step names the skill used, so
you can copy the order on your next client page.

Facts come from `templates/business-example.json`. Open it
alongside this file — every fact below traces back to it,
except the "client-confirmed details", which in real work
you ask the client for. Here they are invented for the
example business only, and marked as such.

## Step 0 — The brief

Filled in with `templates/content-brief.md` before any
writing happened.

| Field | Value |
| --- | --- |
| Topic | Botox service page, `/services/botox` |
| Audience | Adults in Springfield considering Botox for the first time; nervous about looking "frozen" and about cost |
| Search intent | Ready to book, but comparing clinics and prices first |
| Target keyword | Botox Springfield |
| Related terms | Botox cost, how long does Botox last, Botox near me, Botox vs fillers |
| Call to action | Call (555) 014-2200 to book a consultation |
| Target length | 600–900 words |

Facts copied from `business-example.json` — the only facts
the draft may use:

- Example Glow Med Spa, 123 Main Street, Suite 200,
  Springfield, IL 62701
- Phone (555) 014-2200
- Hours: Mon–Fri 9 AM–6 PM, Sat 9 AM–2 PM, Sun closed
- Botox: from $12 per unit; consultation required before
  first treatment; treats forehead lines, frown lines,
  crow's feet
- Areas served: Springfield, Chatham, Rochester, Sherman

Client-confirmed details (invented here for the example;
in real work, ask the client and write down the answers):

- First consultation takes about 20 minutes; the treatment
  itself about 10–15 minutes
- Many clients come on a lunch break and go back to work
- Free parking behind the building; Saturday hours exist
  for people who work weekdays

Must-not-claim list:

- No "best", "#1" or "top rated" — nothing proves it
- No guaranteed results, no "look 10 years younger"
- No discounts or offers — none are running
- No patient counts, no testimonials (none with permission)

## Step 1 — Topic research notes (Skill 01)

Questions the front desk hears every week (in real work,
collect this list from the client — it is gold):

- How much does it cost? How many units will I need?
- Will my face look frozen?
- How long does it last? When will I see it working?
- Does it hurt? Is there downtime?
- Botox or fillers — which one do I need?

Search volume for "Botox Springfield": **not checked** in
this example. In real work, check Search Console or a
keyword tool and record the number with its date — or
write "not checked". Never invent a volume.

Angle chosen: a calm first-timer page. Answer cost, frozen
face fear, and timeline in plain words. Competitors can
copy the service list; they cannot copy this clinic's
consultation process, Saturday hours and parking detail.

## Step 2 — Outline (Skill 02)

```text
H1  Botox in Springfield, IL
    Intro: direct answer + consultation first + phone
H2  What Botox treats
    Forehead lines, frown lines, crow's feet (from file)
H2  What to expect at your first visit
    20-min consultation, medical history, 10–15 min
    treatment, lunch-break detail, Saturday hours
H2  How much does Botox cost in Springfield?
    From $12/unit, units vary, exact quote at consultation
H2  How long does Botox last?
    Onset and duration, honest ranges, varies by person
H2  Who should wait or skip Botox
    General information, consultation decides
H2  Botox FAQs
    Does it hurt? Downtime? Botox vs fillers (link)
CTA Address, hours, phone
```

Every heading answers a real question from Step 1. Facts
are slotted in before drafting, so the draft has nothing
to invent.

## Step 3 — AI draft excerpt (Skill 03)

Claude drafted section by section from the outline and
facts. Here is the intro it produced — kept exactly as
drafted, because the flaws are the lesson:

```text
In today's fast-paced world, look no further than
Example Glow Med Spa, Springfield's #1 rated Botox clinic!
Our Botox Springfield experts have helped over 10,000
happy clients unlock their youthful glow with Botox
injections in Springfield IL. This game-changer treatment
delivers guaranteed results in 24 hours — and this week
only, Botox is just $8 per unit! Book now, spots are
filling fast!
```

Fast? Yes. Publishable? No. This is why a human edits
every draft.

## Step 4 — Human edit notes (Skill 04)

| Draft line | Problem | Fix |
| --- | --- | --- |
| "In today's fast-paced world, look no further" | Filler. Could sit on any competitor's site. | Cut. Open with the direct answer instead. |
| "Springfield's #1 rated Botox clinic" | Unproven superlative. Nothing in the facts file supports it. | Delete. Earn trust with process detail instead. |
| "over 10,000 happy clients" | Invented number. | Delete. No patient counts without proof. |
| "guaranteed results in 24 hours" | False medical claim. Botox takes days to start working and results vary. | Replace with honest onset: a few days to start, full effect around two weeks. |
| "Botox Springfield… Botox injections in Springfield IL" | Keyword stuffing. Reads as spam. | Keyword once in title, H1 and intro, naturally. |
| "just $8 per unit, this week only" | Invented price and offer. The file says from $12/unit, no offers running. | Use the real price from `business.json`, or no price. Never both wrong. |
| "spots are filling fast" | Fake urgency. | Delete. Real next step: call to book a consultation. |
| (missing) | No real detail a competitor could not copy. | Add client-confirmed details: 20-minute consultation, lunch-break visits, Saturday hours, parking. |

The pattern: AI supplied speed and structure. The human
supplied truth. That division of labour is the whole
method.

## Step 5 — SEO pass (Skill 05)

- **Title tag:** `Botox in Springfield, IL | Example Glow Med Spa`
  (47 characters — service and city first, brand last)
- **Meta description:** `Botox at Example Glow Med Spa in
  Springfield, from $12 per unit. Consultation required
  before your first treatment. Call (555) 014-2200.`
  (about 150 characters — what, where, price, next step)
- **H1:** one only, matches the title's promise.
- **Keyword placement:** title, H1, first paragraph, one
  H2 ("How much does Botox cost in Springfield?"). That is
  enough. Related terms live in FAQ headings.
- **Internal links:** "Botox vs fillers" FAQ links to
  `/services/dermal-fillers`; intro links to the booking
  page; the Signature Facial page links back here.
  Anchor text is natural phrases, not the exact keyword
  repeated.
- **Image alt text:** describe the real photo if one is
  used ("Treatment room at Example Glow Med Spa,
  Springfield"). Never describe a photo that does not
  exist, and never use a patient photo without permission.

## Step 6 — Final page copy

Ready to publish after the client approves it. This is
the edited version of the Step 3 draft, not a rewrite
from scratch.

```text
Title tag: Botox in Springfield, IL | Example Glow Med Spa
Meta description: Botox at Example Glow Med Spa in
Springfield, from $12 per unit. Consultation required
before your first treatment. Call (555) 014-2200.

# Botox in Springfield, IL

Thinking about Botox but worried about looking frozen?
At Example Glow Med Spa in Springfield, your first visit
starts with a consultation, not a syringe. We talk through
what bothers you, check your medical history, and agree on
a plan before any treatment. Call (555) 014-2200 to book.

## What Botox treats

Botox relaxes the muscles behind expression lines, so the
skin above them looks smoother. At our Springfield clinic
we commonly treat forehead lines, frown lines between the
brows, and crow's feet at the corners of the eyes. The
goal is a rested look — you should still look like you,
just less tired.

## What to expect at your first visit

Your consultation takes about 20 minutes. We ask about
your medical history and medications, look at how your
face moves, and explain how many units your treatment
would need and what it would cost. If you decide to go
ahead, the treatment itself takes about 10–15 minutes.
Many of our clients come in on a lunch break and go
straight back to work. We are open Saturdays until 2 PM
if weekdays are difficult, and there is free parking
behind the building at 123 Main Street.

## How much does Botox cost in Springfield?

Botox at Example Glow Med Spa starts from $12 per unit.
How many units you need depends on the area treated and
how strong the muscle is, which is why we quote your
exact price at the consultation, before you commit to
anything. If the number is more than you expected, you
can simply not proceed — the consultation is there so
you can decide with real numbers, not guesses.

## How long does Botox last?

Most people start to notice softening within a few days,
with the full effect around two weeks. Results typically
last about 3–4 months, then gradually wear off as the
muscle regains movement. How long yours lasts depends on
the area, the dose and your own metabolism — your
provider will give you a realistic expectation at your
consultation. No one can honestly guarantee a result or
a timeline, and you should be careful with any clinic
that does.

## Who should wait or skip Botox

Botox is not for everyone. It is generally not
recommended if you are pregnant or breastfeeding, and
certain neuromuscular conditions and allergies can rule
it out. This page is general information, not medical
advice — your consultation is where we check whether
Botox is right and safe for you.

## Botox FAQs

Does it hurt?
Most clients describe quick pinches that last seconds.
Tell your provider if you are nervous; going slowly is
always an option.

Is there downtime?
Most people return to normal activities the same day.
We will give you simple aftercare instructions before
you leave, including what to avoid for the first day.

Botox or fillers — which do I need?
Botox relaxes muscles that cause expression lines.
Fillers add volume where it has been lost, such as lips
and cheeks. Some people benefit from one, some from
both. See our dermal fillers page, or ask at your
consultation and we will explain which fits your goal.

## Book your consultation

Example Glow Med Spa
123 Main Street, Suite 200, Springfield, IL 62701
Open Mon–Fri 9 AM–6 PM, Sat 9 AM–2 PM
Call (555) 014-2200 to book your consultation.
```

## Step 7 — Final checklist (Skill 07)

- [x] Every fact traces to `business-example.json` or a
      client-confirmed detail noted in Step 0
- [x] No "best", "#1", patient counts, testimonials or
      guaranteed results anywhere on the page
- [x] Price matches the facts file ($12/unit) and no
      offer is claimed
- [x] Phone, address and hours copied from the file, not
      typed from memory
- [x] Title and meta within display length, unique to
      this page
- [x] Internal links point to real pages with natural
      anchor text
- [x] Read aloud — sounds like a person, not a brochure
- [ ] Client has read and approved the final copy
      (in real work, publishing waits for this tick)

## What made this page original

Not the service list — any clinic can list Botox. The
original parts are the consultation-first process, the
lunch-break and Saturday-hours details, the parking note,
the honest price explanation, and the refusal to promise
what Botox cannot guarantee. AI drafted it in minutes;
the human layer is what makes it worth reading, and what
gives it a fair chance to compete in search. No ranking
is promised here or anywhere in this pack — helpful,
original content is eligibility, not a guarantee.
