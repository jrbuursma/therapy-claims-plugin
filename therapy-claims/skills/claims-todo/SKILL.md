---
name: claims-todo
description: Go through the To do list one item at a time and clear it
---

Read the `therapy-claims` skill first and follow its rules throughout. `claims` below means the local tools: `node "${CLAUDE_SKILL_DIR}/../therapy-claims/scripts/claims.mjs" <command>`.

This is how a parent clears their list. You bring one item at a time; they answer with a button; you do what the answer needs; the dashboard updates by itself. Keep it quick and light: one item per message, no lectures.

## Steps

1. `claims access "<root>"` (this needs access; if it isn't on, say so and stop). Then `claims todo "<root>"`. It returns the open items, most urgent first, each with a `group`, `what`, `why`, `where`, the money `at_stake`, any `due` date, and `answers` (each with `says` and `then`).
2. Say where they stand in one line: "You have 9 items: 4 need your answer, 5 are things I can do for you. Let's take them one at a time. Say stop whenever you like."
   If the parent started by pasting "To do item N: ..." (from the dashboard's Copy for Claude button), or asked about one item, start with that item and offer to carry on with the rest afterwards.
3. For each item, in the order given:
   - Send one short message: the item in plain words (`what`), why it matters in a sentence (`why`), and the money or due date if there is one. Add "(3 of 9)".
   - Ask with buttons, using the item's `answers` exactly as their `says` reads. "Not now" and "Doesn't apply" are always among them. At most four buttons: if there are more, keep the first two, "Not now" and "Doesn't apply".
   - Do what the chosen answer's `then` says. Where it needs a detail (a date, how it was sent), ask for that one thing with buttons where you can ("About when?": This week / Last week / Earlier this month / Longer ago) and accept a rough answer; their word is enough, never ask for proof.
   - Where `then` leads to drafting, filing or sending (a claim, an appeal, a records packet, a note to a therapist), follow that command's own rules: show the draft, and nothing is filed or sent without the parent's yes. If that would take more than a few minutes, ask first: "This one takes a few minutes. Do it now, or come back to it after the quick ones?" On "after", go on and return to it at the end.
   - After each item say what changed in one line ("Done. That's off your list: 8 to go.") and go straight to the next. The dashboard has already been rebuilt; don't run anything to refresh it and don't describe it.
4. Stop when the list is empty, or when they say stop. Close with: what was cleared, what is now waiting on the insurer or a therapist, what was set aside with "Not now" and when it comes back, and "Reload the dashboard page to see it."

## Rules

- Never settle an item yourself. An item leaves the list because the parent answered it, or because what they asked you to do is done.
- Never look in the parent's email, fax or other connected apps to guess an answer.
- "Not now" hides the item for two weeks. If they want it back sooner or later, use `--days`.
- "Doesn't apply" needs their reason in a few words; record it with `--note`. If the reason shows the records are wrong (a wrong date, a visit that never happened), fix the record the way the main skill describes, so the item goes for the right reason.
- If an answer's command fails, say so plainly, leave the item on the list and go on to the next.
