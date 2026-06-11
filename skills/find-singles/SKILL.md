---
name: find-singles
description: Find real, intentional-dating-fit single people for Overtone's invite-only NYC beta and add them to the CRM. Person-first, ethics-first discovery — public profiles, interest communities, and referrals only; capture name + Instagram handle + city + a real "why a fit" signal, then add them to the Overtone Community CRM. Use whenever the operator says "find singles", "find people for Overtone", "scout NYC singles", "find N invites", "who should we invite this week", or any intent to source new candidates for outreach.
---

# Find Singles — Overtone discovery

Overtone is an invite-only, complimentary matchmaking service for **intentional dating**, in
**beta in NYC**, from a founder of Hinge. This skill finds people who'd be a genuine fit and adds
them to the CRM as `found`, ready for the **overtone-ig-outreach** skill.

## ════════════════════════════════════════════════════
## ETHICS FIRST — this is a dating product. Reputation IS the product.
##
## DO: source from PUBLIC profiles and self-selected communities where people have
##     opted into being seen — public Instagram accounts, interest groups, run clubs,
##     supper clubs, alumni/founder communities, and warm referrals.
## DO: treat every person as a person. One thoughtful, relevant note > a hundred blasts.
## DON'T: scrape closed/dating apps (Raya, Hinge, etc.) — it breaks their terms and trust.
##        If the operator already knows someone is "on Raya," that's fine context to note,
##        but discovery itself comes from public/again-opted-in surfaces.
## DON'T: collect anything beyond what's needed (name, public handle, city, a fit signal).
##        No private data, no addresses, no phone numbers.
## DON'T: invent handles or facts. Every person added must be real and verifiable.
## ════════════════════════════════════════════════════

## Who is a fit
- Single, in or near **NYC** (the beta market), appears **open to intentional/serious dating**.
- Has a **reachable public surface** — a real, active public Instagram handle (the outreach channel).
- "Intentional" signal: thoughtful bio, real interests/communities, not a brand/business account,
  not obviously partnered. Quality over volume.

## Where to look (rotate ethical sources)
- **NYC interest communities** with public members: run clubs, climbing gyms, supper-club/dinner
  series, book clubs, founder/alumni groups, wellness studios, creative meetups.
- **Public Instagram** of people active in those communities (event tags, club member features).
- **Referrals**: when the operator names a person or a friend-of-friend, add them with source
  "Referral" or "Mutual friend" (highest-quality lane).
- Public "NYC singles" community events / mixers attendee shoutouts.

Use WebSearch + WebFetch to discover; confirm the person is real and the handle is active before adding.

## What to capture (per person)
- `name` — first name (or full if public)
- `handle` — public Instagram @handle (the DM channel)
- `city` — NYC / borough
- `source` — Instagram | Referral | Event | Mutual friend (NOT a closed dating app)
- `note` — the **real fit signal**: what made them a fit (interests, community, mutuals, vibe).
  This is what makes the later DM personal and honest.

## How to add them
For each person, add to the CRM at stage `found`. Two ways depending on setup:
- **Web app** (overtone-crm.web.app): "＋ Add person" or "Import handles" (paste
  `Name, @handle, City` lines). Fastest for the operator.
- **Programmatic** (if wired to a backend): call the `create_prospect` operation with
  `{source, external_id: handle, identifiers:{instagram_url}, display_name, note}`.

## Output / report
After a run, report a tight list: `Name — @handle — city — why a fit (one line)` and how many
were added vs skipped (already in CRM / not a fit / couldn't verify). Never pad the list with
unverified people — an empty slot is better than a fabricated one.

## Hand-off
Everyone you add lands at `found`. The **overtone-ig-outreach** skill takes it from there:
it writes the personalized Overtone note and moves them to `reached_out`.
