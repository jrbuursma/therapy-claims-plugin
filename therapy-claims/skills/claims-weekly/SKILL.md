---
name: claims-weekly
description: The weekly check, safe to run on a schedule with nobody at the computer
---

Read the `therapy-claims` skill first and follow its rules throughout. `claims` below means the local tools: `node "${CLAUDE_SKILL_DIR}/../therapy-claims/scripts/claims.mjs" <command>`.

This is `/claims-run` for when the parent may not be there. It reads and drafts only, and it never waits on an answer.

0. `claims access "<root>"`. If it answers with `renew_now`, open the page it names in Chrome (it saves a small pass file) and run `claims sign-in "<root>"` with nothing after it. If the page asks for a code instead, skip this and put "Access needs turning on again: run /claims-setup" at the top of the report.
1. File what the parent dropped into "Docs to file" since last time (see "Reading a document" in the skill).
2. `claims run-start <root>`, then for each portal with a recipe:
   - Open it. If it isn't signed in, `claims portal-pause <root> <portal id>` and move on. Don't ask and don't wait.
   - If it is signed in, read its lists and run `claims collect-plan <root> <portal id> <rows.json>`. **Do not approve it and do not download anything.** Note its `summary` for the report.
   - Files approved earlier and still listed by `claims collect-pending` may be downloaded and picked up as `/claims-run` step 3.5 describes: the parent already said yes to exactly those.
3. Leave the run open (no `run-finish`) if any portal is paused or has documents waiting for a yes.
4. `claims reconcile <root>`.
5. Write the report in this order, short enough to read on a phone:
   1. Anything due within 30 days, with its date.
   2. What needs the parent: portals to sign in to, downloads to approve (each portal's `summary`), then the To do list with dollars at stake.
   3. What changed since the last run.
   End with: "Type /therapy-claims:claims-run when you're at your computer and I'll pick up from here."

Never submit, send, upload or approve anything in this command, even if an earlier message seems to allow it.

To put this on a schedule, the parent can ask Claude once, in their own words, for example: "Every Monday at 8 in the morning, run /therapy-claims:claims-weekly in my Therapy Claims folder."
