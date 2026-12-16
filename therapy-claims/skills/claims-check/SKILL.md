---
name: claims-check
description: The quiet daily check - looks for emails from your portals saying something new is ready, and only speaks up when there is
---

Read the `therapy-claims` skill first and follow its rules throughout. `claims` below means the local tools: `node "${CLAUDE_SKILL_DIR}/../therapy-claims/scripts/claims.mjs" <command>`.

This check is meant to run every day with nobody watching. It reads a few email headers and nothing else. It never signs in anywhere, never opens a portal, never downloads, never sends, and **when there is nothing new it says nothing**.

1. `claims notices "<root>"`. It answers with the confirmed `mailbox`, and for each portal the `senders` it writes from and the date to `search_after`.
   - If `ready` is false, email notices haven't been set up. Say one line, once: "The daily email check isn't set up yet. Type /claims-setup and I'll do it with you." Then stop.
2. Check this session has a mail connector (tools for searching the parent's mail) and that it is the `mailbox` on file. If there is no mail connector, or it is a different account, say one line ("I can't see the mailbox <address> from here, so I couldn't check for portal emails. Connect it under Customize, Connectors.") and stop. Never check a different mailbox instead.
3. For each portal that has `senders`: search the mailbox for messages **from those senders only**, dated after `search_after`. Read only each match's sender, date and subject line. Don't open the messages, don't read their bodies or attachments, don't follow links in them, and never look at any other mail.
   - Write what you found as a list of `{ "date": "YYYY-MM-DD", "subject": "..." }` to a temporary file (`[]` when there is nothing) and run `claims notices-found "<root>" <portal id> <file>`. Do this for every portal checked, even with nothing found: it records how far the mailbox has been checked. Delete the file.
4. Each answer has `say`: one line for the parent, or null.
   - **Every `say` is null: end without writing anything to the parent.** No "nothing new", no summary, no list of what you checked. If the app insists on some reply, make it exactly: "No new portal emails."
   - **Otherwise** send one short message with each `say` on its own line, and nothing else. The parent signs in and runs `/claims-run` when they are ready; this check never does that for them.

When the parent does sign in after a notice, `/claims-run` reads every list that portal holds (notices, letters, superbills, invoices, statements), not only the kind the email mentioned, and asks about everything new in one question.

A notice email is a hint that something is ready, not a record. Never file, reconcile or change anything in the tracker from what an email says; the document itself is collected from the portal later.

To put this on a schedule, the parent can ask Claude once, in their own words, for example: "Every morning at 7, run /therapy-claims:claims-check in my Therapy Claims folder."
