# SUBMISSION FORM — copy/paste pack

Every field on the DoraHacks **Create a new Build** page, ready to paste.

---

## Logo

Upload **[../brand/logo-512.png](../brand/logo-512.png)** (512×512 PNG, also available at 1024).

## Name of your Build

```
Prelude
```

## Brief description of this Build

```
The brief before your next meeting, on Even Realities G2: who you are meeting, the last thread, the doc, and the commitment you owe — one glance, one tap to act, and a provider-confirmed receipt you can look up.
```

## Tags

Pick these (in priority order):

```
Smart Glasses · Wearables · AI · AI Agents · Large Language Models · Conversational AI · Productivity
```

## Links

| Field | Value |
|---|---|
| **GitHub Repo** | `https://github.com/gopanihitansh5-collab/prelude` |
| **Video** | upload `docs/demo.mp4` (2:29, 1920×1080) — or YouTube/Vimeo if the form wants a link |
| **Website** | `https://prelude-green.vercel.app` |
| **X / LinkedIn** | optional — leave empty unless you post about it |

**Track:** 04 · AI Assistants & Work

---

# Build description (paste into the markdown editor)

## The problem

You have a meeting in nine minutes. Somewhere in your phone is one thing you promised. Also: their last
message, the doc, the agenda, and the name of the person who is not the one you expected.

Getting ready costs five context switches — unlock, calendar, thread, doc, your notes — and *then* you have to
act, which is another four screens. Forty to sixty seconds of phone-handling in a corridor, in front of the
person you are about to meet.

## What Prelude does

One card on Even G2, three text bands at 576×288:

```
PRELUDE · 9m
Ada Lovelace · CTO — Pricing v3 final call
OPEN: revised enterprise pricing by Wed · doc Pricing v3
tap act · swipe next · double exit
```

Who, how long, the last thing they said, the doc — and **the commitment you owe**, detected from the thread
("I'll send the revised pricing by Wednesday"), not a summary of what was said.

Tap → act. Swipe → next meeting. Double-tap → exit. One tap sends a reply, adds a prep note, or opens the
agenda — no dictation, no keyboard, no phone.

## Read *and* write, proved

The write is real and accounted for. The action goes to a Next.js backend, the provider is called, and the
lens returns a **receipt carrying the exact string that was delivered and the provider's own reference**. That
same record is persisted, addressable by id, and listed on an audit page — so "it was sent" is something you
can look up tomorrow rather than a toast you have to believe.

Two properties are enforced in code, not claimed in a slide:

- **A retry never sends twice.** The idempotency key is computed once, stored, and looked up before any provider
  call, so a repeated request returns the first receipt instead of duplicating the message.
- **Ambiguity is a state, not a retry.** If a provider may have acted but the response was lost, the action
  enters `reconciling` and cannot return to `executing`. A lost response never becomes a duplicate message.

## How it works

```
EVEN G2 (576×288)          BACKEND (Next.js)                 PROVIDERS
┌──────────────────┐      ┌───────────────────────┐        ┌─────────────┐
│ 3 text containers│ ◀──▶ │ /api/act  /api/briefs │ ◀────▶ │ Notion (r+w)│
│ gestures · voice │      │ /api/actions/[id]     │        │ Resend      │
│ SDK bridge       │      │ action lifecycle      │        │ Exa         │
└──────────────────┘      │ Postgres action store │        │ LLM         │
                          └───────────────────────┘        └─────────────┘
```

Four layers with one dependency rule: **the pure domain core imports nothing outward.** An LLM may *propose* an
action; only a 9-state lifecycle may authorise one. Voice has a mandatory REVIEW step — `transcribing →
confirmed` is an illegal transition, so a misheard transcript can never send a message.

Architecture figure: [prelude/docs/architecture.svg](docs/architecture.svg) ·
Details: [prelude/ARCHITECTURE.md](ARCHITECTURE.md)

## Key features

| Feature | What you can do |
|---|---|
| Pre-meeting card | Glance the next meeting: attendees, countdown, title, last thread, doc, agenda, channel |
| **Commitment awareness** | See what you *owe* — `OPEN:` / overdue — and a follow-up radar across every meeting |
| One-tap write | Reply, prep note, join, or open the agenda from the lens; presets instead of long dictation |
| **Verbatim receipt** | The exact delivered string plus the provider's reference, persisted and addressable |
| Idempotent retry | A repeated send returns the same receipt — never a duplicate message |
| Ambiguity handling | `reconciling` state for "the provider may have acted and the response was lost" |
| Voice with review | Dictate, correct, confirm — the machine cannot skip the confirm |
| Memory | Ask "have we discussed pricing before?" → answer with source and timestamp |
| 576×288 browser mirror | Judge the app with no glasses and no simulator: `/lens` |
| Zero-setup demo | No keys → fixtures, and the UI says `demo` rather than pretending |

## Tools, APIs, frameworks

| Layer | Used |
|---|---|
| Glasses app | Even Hub SDK **0.0.16**, TypeScript, static WebView bundle, `.ehpk` packaged via `evenhub-cli` 0.2.0 |
| Backend | Next.js **16.4.6** (App Router, route handlers), React 19, deployed on Vercel |
| Core | Pure TypeScript — brief, commitments, memory, action lifecycle, layout, panel (no SDK, no DOM, no fetch) |
| Integrations | **Notion** (read meetings, write prep notes) · **Resend** (email delivery with idempotency key) · **Exa** (one citable line when a thread is empty) · any OpenAI-compatible LLM (may only propose) |
| Storage | **Neon Postgres** action store, with an in-memory fallback |
| Verification | 275 tests in 20 files, a 5-stage gate, CDP layout checks, packaged-bundle e2e |

## Hackathon requirements

- **Track 04 · AI Assistants & Work** — core integration is **Notion** (read the meeting, write the prep note),
  with an LLM via OpenRouter-compatible endpoint; Resend and Exa are additional tools on top, which the rules allow.
- **Read and write** — both are real, and the write is returned as a provider-confirmed receipt.
- **Demo mode is honest** — with no token the app runs on fixtures and the header says `demo`; the deployment
  runs in demo mode, so nothing in the video depends on a credential.
- **No secrets in the repository** — `.env.example` carries empty placeholders only; real values stay untracked.
  The repo is public and every integration degrades to fixtures without a key.
- **Pre-existing work disclosed** in the README (`## What existed before this build`): official SDK and CLI,
  open-source libraries, third-party APIs, and a public hardware write-up. Everything else was written during
  the build week.
- **Demo video** — 2:29, real UI recorded from the deployed app, narrated, captioned.
- **Packaged build** — `com.prelude.brief` 0.1.1 (SDK 0.0.16), available as a private beta on Even Hub.

## Links

| | |
|---|---|
| Repository | https://github.com/gopanihitansh5-collab/prelude |
| Live app | https://prelude-green.vercel.app |
| Lens mirror (576×288) | https://prelude-green.vercel.app/lens |
| Demo video | `docs/demo.mp4` in the repository |
| Verification report | [docs/VERIFICATION.md](docs/VERIFICATION.md) |

## What we would build next

Enforce the shared key instead of demo mode; add the Google Calendar adapter; add a post-send undo as a
compensating action (the `reconciling` vocabulary already exists for it); and run the five-minute locked-phone
test on physical G2 hardware.
