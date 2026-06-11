# Overtone — Community CRM (a gift)

A complete, **agent-run CRM** for **Overtone** — the invite-only, complimentary matchmaking
service for intentional dating (NYC beta, from a founder of Hinge). Built to **find single people
who'd be a fit** and **reach out on Instagram** with a warm, personal note — and to make sure
nobody falls through the cracks.

## 🔗 Live app
**https://overtone-crm.web.app**

On first open it asks you to **connect a database** (so it syncs across all your devices + team),
or you can tap **"Try it now in local mode"** to use it instantly on one device.

---

## 🔑 Make it yours in 4 minutes (connect your own database)
This is the whole handoff — once you do this, the data is **yours**, private, synced everywhere.

1. Go to **console.firebase.google.com** → **Add project** (free).
2. In the project: **Build → Firestore Database → Create** (Production mode is fine).
3. **Build → Authentication → Get started → Google → Enable.**
4. **Project settings (⚙) → Your apps → Web app (</>)** → register → copy the `firebaseConfig` block.
5. Open the app → **Connect database** → paste the config → **Connect** → **Sign in with Google**. Done.
6. Lock it to you: Firestore → **Rules** → paste the rules in `firestore.rules.txt` → Publish.

Now every device you sign into shows the same CRM. To add a teammate, just have them sign in with
their Google account and add their email to the rule.

### Handing it to someone else later
There's nothing to migrate — they open the app, choose **Connect database**, paste **their own**
Firebase config, sign in. Their data is completely separate. (Settings ⚙ → "Switch / connect a
different database" resets it.)

---

## What it does
- **People pipeline** — `Found → Reached out → Replied → Interested → Onboarded` (or `Passed`); change a stage inline.
- **Research per person** — a **Research** button on every row opens a deep-dive (dossier + how-to-approach); the 💡 reasoning shows on the card and feeds the DM. Add a person → **"Save & research →"** to research someone the moment you add them.
- **Add / import** — add one, or paste a list (`Name, @handle, City`).
- **The Overtone note, one tap** — open a person → message auto-personalized with their name + source → **Copy & open IG** drops you in their DM → **Mark reached out** stamps it.
- **Editable template** — top bar → "Message template" (it's the working version — make it final).
- **Nothing gets lost** — search, filter by stage/source/city, **Needs follow-up** (messaged 3+ days ago, no reply), live stats, **Export CSV**.
- **Synced** when connected to your database; **private** (your Firebase project, your rules).

## The three agent skills (`skills/`) — run with Claude Code
- **`find-singles`** — sources real, intentional-dating-fit NYC singles from public profiles / communities / referrals (ethics-first; never scrapes closed apps), captures @handle + city + a real fit signal, adds them to the CRM.
- **`research-single`** — hand it a person (a name/@handle, or one already in the CRM) and it does a public-only deep dive → a short **dossier** (who they are) + a tailored **approach** and opening line. Writes both onto the person so the outreach is genuinely personal (the card shows the 💡 reasoning; the Message view opens with the approach).
- **`overtone-ig-outreach`** — writes the personalized DM in Justine/Community's voice, hands it over copy-ready with the IG link, advances the stage, handles replies + opt-outs.

## Files
```
README.md                     this guide
LIVE-LINK.txt                 the URL
firestore.rules.txt           paste into Firestore → Rules
app/index.html                the whole CRM (also runs offline by double-clicking)
skills/find-singles/SKILL.md
skills/research-single/SKILL.md
skills/overtone-ig-outreach/SKILL.md
```

## The message (base template — editable in-app)
```
Hey {First},

Saw you on {Source} — and if it's working for you in NYC, ignore this note ✨ But if you're
open to something with more actual connection, we're building a new complimentary matchmaking
service called Overtone, built for intentional dating.

It's invite-only, currently in beta in NYC, from the founder of Hinge. I thought you'd be a
dynamic fit for what we're building.

If you're interested, I'd love to share the TestFlight link. You can also learn more about us
at Overto.ne/about

Have a beautiful day {First}

with gratitude,
Justine
Community | Overtone
```

Made with care. Have a beautiful day ✨
