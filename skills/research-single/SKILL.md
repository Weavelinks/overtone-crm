---
name: research-single
description: Deep-dive ONE Overtone candidate from PUBLIC sources and produce (a) a short "who they are" dossier and (b) a tailored "how to approach" angle + a personalized opening line for the Instagram DM. Ethics-first — public/opt-in info only, relevance-for-warmth not surveillance. Writes the dossier + approach back onto the person in the CRM so the outreach is genuinely personal. Use whenever the operator says "research <name/handle>", "do a deep dive on <person>", "how should I approach <person>", "prep the next person for outreach", or any intent to enrich one candidate before reaching out.
---

# Research Single — per-person deep dive (Overtone)

Takes one person already in the CRM (name + @handle + city + the source/fit signal) and produces a
**short, respectful, public-only** read on who they are and **how to open** with them — so the
Overtone DM lands as a real, relevant note instead of a template. Output is written back to the
person as a **dossier** + **approach** (+ a personalized opener).

## ════════════════════════════════════════════════════
## ETHICS — this is a person, and it's dating. Warmth, not surveillance.
## - PUBLIC / OPT-IN ONLY. Their public Instagram, public creative/work profile, the public
##   community or event they came from. Nothing locked, nothing private, no data brokers.
## - Surface-level + relevant. The goal is ONE genuine point of connection, not a file on them.
##   If you wouldn't be comfortable referencing it openly in a first message, don't record it.
## - NEVER infer or record sensitive attributes (health, religion, politics, sexuality beyond
##   what they publicly state, income, location precision beyond city/neighborhood).
## - NEVER fabricate. If public info is thin, say so and fall back to the clean base template.
## - If signals suggest they're NOT single/open, or a cold approach would be inappropriate
##   (public figure, clearly partnered, etc.): FLAG for removal — do not write an opener.
## - Respect that they never asked to be researched. Keep it light, kind, and minimal.
## ════════════════════════════════════════════════════

## Input — two modes
**Mode A — a person already in the CRM:** their `name`, `@handle`, `city`, `source`, `note`.
**Mode B — a person you're handed directly** (not yet in the CRM): the operator gives you just a
name and/or `@handle` (± city) — e.g. *"research @maya.r"* or *"research single: Sarah, @sarah.climbs,
Brooklyn"*. In this mode you **create the person first** (CRM entry, stage `found`, source from
context or "Instagram"), then run the deep dive and write the dossier + approach back onto that new
entry. One command in → a researched, ready-to-approach person in the CRM.

## The deep dive (public levels — stop the moment it goes private)
- **L1 — Public Instagram:** bio, what they actually post about, interests, tone/vibe; any public
  signal of being single / open to dating (e.g. "single," dating-event tags, the singles community
  they're in). If the account is private → record "private profile, low info" and stop.
- **L2 — The source/community:** the run club / mixer / supper club / referral context they came
  from — what that says about what they value (active, social, intentional, creative…).
- **L3 — Light public web:** a public portfolio, creative work, or professional profile **only if
  public** — enough to know what they do and care about. One or two sources, not a dossier.
- **L4 — Connection fit:** where their world genuinely overlaps with Overtone's promise (real,
  intentional connection) and with a warm, specific opener.

Use WebSearch + WebFetch. Keep it to ~4–8 lookups. Don't dig past what's clearly public.

## Output — write back to the person
1. **Dossier** (3–5 lines, all public + citable): who they are — interests, vibe, what they seem
   to care about, the community they're part of. Plain, kind, factual.
2. **Approach** (the angle): the single most genuine point of connection to lead with, and *why*
   it fits Overtone's intentional tone. Note the best channel/timing if relevant.
3. **Opener** (1 line): a warm, specific first line tailored to them that the Overtone template can
   open with — e.g. *"Hey Maya — your supper-club dinners look like exactly the kind of intentional
   table we're building Overtone around…"*. True to them, never a pitch, never invasive.
4. **Flags** (if any): "private profile / low info", "looks partnered → reconsider", "public figure
   → don't cold-DM", "no public signal of single → keep base template only".

## How to save it
- **Web app** (overtone-crm.web.app): open the person → **Research** → paste the Dossier + Approach
  (+ opener). They show on the card and feed the Message drawer.
- **Programmatic** (if wired to a backend): a `record_research` op `{prospect_id, dossier, approach,
  opener, flags}` mirroring the host-CRM research write path.

## Hand-off
The **overtone-ig-outreach** skill reads the `approach` + `opener` and personalizes the DM with them
— so research → tailored outreach is one continuous, respectful flow. If you flagged the person as
not-a-fit, route them to `Passed` instead of writing an opener.
