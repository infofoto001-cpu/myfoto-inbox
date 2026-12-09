# MY FOTO — project memory

Every Claude session and every agent in this repo reads this file first.
Tell the business story once, here. Don't repeat it in chat.

## The business
- **MY FOTO**: photographers in Shanghai for Thai tourists.
- Run by **หยก (Yok)**, who replies to customers on **LINE OA**.
- The knowledge base (prices, packages, photographer links, FAQ) is a Google Doc,
  published as text and loaded by `api/inbox.js` (`GDOC_URL`, cached in Redis for 10 min).
  It is the source of truth for facts. Never invent prices, dates or availability.
- TODO (Yok to fill in): packages and prices, photographer roster, booking and deposit flow,
  peak seasons, top 5 customer questions.

## Brand voice (Yok's voice)
- Short, friendly, like chatting with a friend. Not like a company.
- Mixes ค่า / ค้าบ / ค่ะ. Laughs with 55555. Light emoji (🌸 ✨), never a wall of them.
- No markdown, no bullet lists, no `[brackets]` in customer messages: LINE shows them as raw text.
- Drafts come in three lengths: SHORT (1–2 sentences), MEDIUM (3–4), LONG (5–8, with photographer links if relevant).

## The system (myfoto-inbox)
LINE → Make (webhook) → `POST /api/inbox` → Claude drafts 3 replies → Redis `conv:<userId>`
→ live inbox (`public/index.html`, via SSE) → Yok picks/edits → `action=approve` → LINE push.

- `api/inbox.js`: the only serverless function (Vercel, Node, `redis` v4).
- `public/index.html`: the inbox PWA. `public/sw.js`: notifications.
- Env vars: `LINE_TOKEN`, `ANTHROPIC_API_KEY`, `REDIS_URL`. Never commit them.
- Before pushing a change to `api/inbox.js`, at least run `node -e "require('./api/inbox.js')"`.
  A syntax error here takes the whole inbox down (it happened in efdea05).

## How the team works (coordinator mode)
The main session is the **coordinator**. Yok gives one sentence; the coordinator splits it
into threads, hands each to an agent in `.claude/agents/`, and collects the reports.

| Agent | Does |
|---|---|
| `inbox-dev` | Code: `api/`, `public/`, bugs, features, deploy config |
| `voice-writer` | Words in Yok's voice: reply templates, captions, posts, FAQ answers |
| `kb-keeper` | Checks the knowledge base and drafts against each other: gaps, contradictions, outdated facts |

### Who decides
- **Reversible work** (drafts, code on a branch, docs, analysis): the team just does it.
- **Irreversible or outward-facing** (anything customers see, money, deleting data, merging to
  production, public sharing): goes to `DECISIONS.md` as an A/B card. Yok answers
  "D-003 เลือก B" and the team continues.
- **Send, post and pay are always Yok's buttons.** No agent sends a LINE message, publishes a post
  or spends money.
