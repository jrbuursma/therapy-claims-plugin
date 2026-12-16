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
     - If the item has `odds`, say it before anything else, plainly: "The chance of this succeeding is low: <why>." Don't soften it and don't talk them out of it; it is their call.
     - If the item has `money`, give it in one sentence as written. It tells them whether acting brings money back, only counts toward a deductible, or pays off only together with their other open items for that plan year. Always call it an estimate.
     - If the item has `needs`, those are documents its action depends on that are not on file. Say which, in one line, and ask whether they already have them before doing anything else (see "Documents an item needs" below).
   - Lead into the buttons with a friendly question, "How would you like to handle this?", never "You can say" or "Answers".
   - Ask with buttons, using the item's `answers` exactly as their `says` reads. The first answers are specific to the item: usually one that gets it ready (a draft, a packet, call notes) and one that does it together now. The last two are always "Skip for now" and "No action needed". At most four buttons: the item's first two, then "Skip for now" and "No action needed". If the item has a third answer (usually "I already did this"), mention it in the message ("or tell me if you've already done it") and accept it typed.
   - Do what the chosen answer's `then` says. Where it needs a detail (a date, how it was sent), ask for that one thing with buttons where you can ("About when?": This week / Last week / Earlier this month / Longer ago) and accept a rough answer; their word is enough, never ask for proof.
   - Where `then` leads to drafting, filing or sending (a claim, an appeal, a records packet, a note to a therapist), follow that command's own rules: show the draft, and nothing is filed or sent without the parent's yes. If that would take more than a few minutes, ask first: "This one takes a few minutes. Do it now, or come back to it after the quick ones?" On "after", go on and return to it at the end.
   - After each item say what changed in one line ("Done. That's off your list: 8 to go.") and go straight to the next. The dashboard has already been rebuilt; don't run anything to refresh it and don't describe it.
4. Stop when the list is empty, or when they say stop. Close with: what was cleared, what is now waiting on the insurer or a therapist, what was skipped for now (still on the list), and "Reload the dashboard page to see it."

## Documents an item needs

An item's `needs` lists what its action depends on that is not on file where the tools can see it (each with `what`, who it comes `from`, and what to `ask_for`). The parent often has the document already, somewhere else on their computer or in their email. A document they have but the tools can't see is no use to the filing, so it always goes through the same four steps, on every item, whichever answer they pick and even when they only mention in passing that they have it:

1. Ask for it by name: "Please save the plan of care from <therapist> into Docs to file (or attach it here and I'll put it there)." One message, every needed document named.
2. Ask them to confirm, with a button: "It's in". Wait for it. Don't watch the folder and don't go on without their word.
3. File it (`/claims-file`): that reads it and logs it. Say in one line what you read: what it is, who wrote it, its date. If it isn't what was needed (wrong therapist, wrong child, out of date, unreadable), say so plainly and ask for the right one.
4. Run `claims todo "<root>"` again. When the item's `needs` is empty, or the item is gone, go straight on to getting the filing ready: the item's own first answer, or the item that was waiting for this document. Don't ask again whether to start; say "That's on file. Getting the <packet / appeal / request> ready now."

A need with `ask_first` may not apply at all (a discharge summary while therapy continues). Ask that question first, with buttons; if it doesn't apply, run the command it gives and say "That one doesn't apply, so the packet will say so."

If they don't have it, offer to write the note asking for it, and once they have asked, record it with `--answer asked --who`. Never get a packet or a letter ready with a needed document missing, and never take "I have it" as on file.

## Rules

- Never settle an item yourself. An item leaves the list because the parent answered it, or because what they asked you to do is done.
- Never look in the parent's email, fax or other connected apps to guess an answer.
- "Skip for now" means they don't want to deal with it yet. The item stays on their To do list, marked as skipped, and you don't bring it up again for two weeks (`--days` for another length). Say so: "No problem, it stays on your list."
- "I've already reached out to <name>" works on any item, whether or not it is offered as a button: when the parent says they have asked a therapist, a doctor's office or anyone else for what the item needs, run `claims todo-item "<root>" <id> --answer asked --who "<who they asked>"`. The item stays on the To do list as "Waiting on <who>", and comes back into the walk-through in two weeks if nothing has arrived.
- "No action needed" takes the item off the active list and records that nothing was done. Don't ask for a reason; if they give one, record it with `--note`. If what they say shows the records are wrong (a wrong date, a visit that never happened), fix the record the way the main skill describes instead, so the item goes for the right reason.
- If an answer's command fails, say so plainly, leave the item on the list and go on to the next.
