# Decision queue

Cards for things the team won't do alone. Reply with e.g. **"D-001 เลือก A"**.
Done cards move to the bottom with the date and the choice.

---

## D-001 · Lock the inbox (urgent) 🔴
**Problem:** `/api/inbox` has no login. Anyone with the URL can:
read every customer conversation (`?action=getInbox`), send LINE messages as MY FOTO
(`action=approve`), and post fake customer messages into the inbox.

| | A · Secret key + PIN | B · Vercel password protection |
|---|---|---|
| How | Make sends a secret header; the inbox asks for a PIN once per phone | Turn on Vercel's built-in password for the whole site |
| Good | Free, team can build it now on a branch | Almost no code |
| Bad | Must update the Make scenario with the new header (Yok's step) | Paid Vercel plan feature; the Make webhook needs a bypass token |

**Recommendation:** A.

## D-002 · AI model for reply drafts
Drafts currently use `claude-haiku-4-5`. Newer models write better Thai but cost differently.

| | A · Keep Haiku 4.5 | B · Haiku 5.5 |
|---|---|---|
| Good | Known cost, fast, already working | Newer and better at tone and following the format |
| Bad | Older model | Check the price per message first; drafts may read differently |

**Recommendation:** B on a test branch for a week, compare drafts, then decide.

## D-003 · Knowledge base is a public Google Doc
The Doc is published to the web, so anyone with the link can read it. Fine for prices and
FAQ; not fine if it holds photographer phone numbers, internal costs or notes.

| | A · Keep it public, keep it customer-safe | B · Move it into Redis/the repo |
|---|---|---|
| Good | Yok edits in Google Docs as today | Private |
| Bad | Must never contain private info | Editing becomes less easy |

**Recommendation:** A, and `kb-keeper` checks it for private info.

---

## Done
- 2026-12-09 · Fixed by the team (reversible): `api/inbox.js` had a syntax error from commit
  efdea05 that took the whole inbox down. Conversation history now reaches the AI draft as intended.
