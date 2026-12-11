---
name: "minto-pyramid"
description: "Structure business writing using the Minto Pyramid Principle — answer first, then supporting points, then evidence. Use when drafting or reviewing emails, Slack messages, status updates, memos, executive summaries, recommendations, or approval requests. Triggers on \"write an email/update/memo\", \"make this clearer\", \"get to the point\", \"tighten this up\", \"restructure this\", or when someone shares a draft and asks for structural feedback."
---

# Minto Pyramid Principle for business writing

Barbara Minto's framework (developed at McKinsey): put the conclusion at the top,
support it with a small number of grouped points, and back each point with evidence.
Readers get the answer in the first sentence and can stop reading whenever they have
enough.

Business readers skim. They decide within seconds whether to keep going. Traditional
essay structure — background, then analysis, then conclusion — buries the answer and
loses them. Invert it.

## The structure

```
                  ANSWER / RECOMMENDATION
                  (one sentence, top of the doc)
                 /            |            \
          Point 1         Point 2        Point 3
        (the "what")
           /   \            /   \          /   \
      evidence  how    evidence  how  evidence  how
       (the "why")
```

- **Answer** — the single thing the reader must take away. A conclusion or a
  recommendation, never a topic.
- **Points** — 2–5 reasons the answer holds. These are the section headers or the
  bullets in an email.
- **Evidence** — data, examples, quotes that prove each point.
- **How** — the practical next step, where the writing asks for action.

## Drafting workflow

### 1. Write the answer sentence first

Before anything else, finish this: *"After reading this, you should [know / do / decide] ___."*
That becomes the opening line, verbatim or nearly so.

Weak (a topic): "I wanted to share some thoughts on our onboarding process."
Strong (an answer): "We should cut onboarding from five days to two — the last three days
don't change activation rates."

### 2. Set up the situation only if needed

If the reader needs context, use SCQA — and keep it to 1–3 sentences before the answer:

- **Situation** — the stable, uncontested fact. "We onboard ~200 users a month."
- **Complication** — what changed or went wrong. "Activation has been flat since March."
- **Question** — what the reader is implicitly asking. "What do we change?"
- **Answer** — your conclusion. This is the top of the pyramid.

In a short email or Slack message, skip S and C entirely. Lead with the answer.

### 3. Group the supporting points

Each point must:

- Be a **complete assertion**, not a label. "Costs" is a label. "Vendor costs rose 40%
  year over year" is an assertion.
- Be at the **same level of abstraction** as its siblings.
- Belong to a **MECE** set — mutually exclusive (no overlap), collectively exhaustive
  (nothing important missing).
- Sit under a parent that is the **summary of the group**, not just a category name.
  Test: read the points aloud and ask "so what?" — the answer should be the parent.

Cap at 2–5 points. More than five means the grouping is wrong; find the tier above.

### 4. Order the points deliberately

Pick one logic and stay in it within a group:

| Order | Use when |
|---|---|
| **Importance** (most → least) | Default for recommendations and updates |
| **Time** (chronological) | Describing a process, timeline, or sequence of events |
| **Structure** (by part) | Walking through regions, teams, systems, components |
| **Deductive** (premise → premise → therefore) | Argument where each step depends on the last |

Deductive chains are persuasive but fragile — one weak link collapses the argument, and
readers must hold all of it in memory. Prefer grouped (inductive) points for most
business writing.

### 5. Fill in evidence and the ask

Under each point: the why (evidence) then the how (what to do about it). End the whole
piece with a single clear ask — decision needed, action requested, deadline.

## Review workflow

When given an existing draft, diagnose in this order and report findings, not rewrites,
unless a rewrite was requested.

1. **Find the buried answer.** It's usually in the last paragraph. Move it to the top.
2. **Check the opening is an assertion, not a topic.** "Update on Q3" fails. "Q3 closed
   8% over plan" passes.
3. **List the headers/bullets in order.** Are they assertions or labels? Same level of
   abstraction? Do they overlap? Anything missing?
4. **Apply the "so what?" test** to each group. If the points don't add up to the header
   above them, the grouping is broken.
5. **Check ordering logic.** Is there one, and is it consistent?
6. **Cut what doesn't support a point.** Background that doesn't serve the argument goes
   to an appendix or gets deleted.
7. **Confirm there's an ask.** If the reader can't tell what to do next, the piece failed.

## Format patterns

**Email or Slack** — answer in the subject line and the first sentence. Points as 2–4
bullets. Ask in the last line.

```
Subject: Recommend we delay the Helix launch to Nov 3

We should push Helix from Oct 6 to Nov 3. Three reasons:

- Load testing found a failure at 4k concurrent users; fix is ~2 weeks.
- Two of three launch partners aren't ready before late October anyway.
- The extra window lets us ship the billing fix in the same release.

Need your call by Friday so we can notify partners.
```

**Status update** — lead with overall status (on track / at risk / blocked), then the
2–3 things driving that status, then what you need. Never a chronological work diary.

**Executive summary** — answer, then one paragraph per supporting point, each opening
with its assertion. One page maximum.

**Recommendation memo** — SCQA opening, then one section per point with the assertion as
the header, evidence in the body, and a decision request at the end.

## Anti-patterns

- **Narrating your process.** "First I looked at X, then I talked to Y…" The reader wants
  the conclusion, not the journey.
- **Topic headers.** "Background", "Analysis", "Considerations" say nothing. Headers
  should be readable as a standalone summary of the argument.
- **Burying the ask.** If a decision is needed, say so in the first two sentences.
- **Overlapping points.** If two bullets could be merged, the grouping isn't MECE.
- **Hedging the answer.** "There may be some merit in considering…" isn't an answer. If
  the recommendation is conditional, state the condition plainly.
- **Mixing abstraction levels.** "Revenue is down" alongside "Jane is on leave" — those
  don't belong in the same list.

## Quick checklist

- [ ] First sentence states the conclusion or recommendation
- [ ] Every header/bullet is a complete assertion
- [ ] 2–5 points, MECE, same level of abstraction
- [ ] Points sum to the assertion above them ("so what?" test passes)
- [ ] One consistent ordering logic per group
- [ ] Each point has evidence
- [ ] A clear ask with an owner and a date
- [ ] Nothing present that doesn't serve the argument

## Source

Barbara Minto, *The Pyramid Principle*. Overview:
https://tettra.com/article/minto-pyramid-principle/

