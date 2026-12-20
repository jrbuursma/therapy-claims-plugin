---
name: claims-discover
description: Work out a portal nobody has a recipe for yet, with the parent watching
---

Read the `therapy-claims` skill first and follow its rules throughout. `claims` below means the local tools: `node "${CLAUDE_SKILL_DIR}/../therapy-claims/scripts/claims.mjs" <command>`.

Use this when `claims portal-recipe <root> <portal id>` answers `origin: "none"`, or when the To do list says "Check what I found in the … portal". It works the same for a therapist's portal and an insurer's.

You only look. During discovery you never fill in a form, never submit, never change a setting, and never open anything about payments, bank details or direct deposit.

1. Tell the parent what is about to happen: "This portal is new to me. Please sign in, then I'll look around to find where your documents are. I won't change anything." Open the portal's address and wait for them to say they're in. Note where the portal sent you while signed out (the sign-in page's address, without anything after a `?`).

2. Look around, read only. From the first page, open each menu and tab that could hold billing documents, statements, claims, EOBs, letters or messages. Portals hide lists behind sections that expand, "View all" links, and filters set to a short period or the wrong person: open them, and widen filters to the longest period and to the child. Click nothing named pay, submit, send, delete, edit, enroll or authorize.

3. For each list of documents, write down:
   - `navigate`: the names of the controls you clicked to get there, in order.
   - `heading`: the list's own title or tab name. `section` and `show_all` if one page holds several lists.
   - `columns`: the column headings, left to right.
   - `row_labels`: the document-name text of each row, exactly as shown. If rows have no name, leave it empty and give `identifier_column` (the column with each row's number) or, when there is no number at all, `description_column`.
   - `date_example`: one date exactly as written.
   - How a row is saved: `download_action` is `click` (a control in the row downloads), `open_then_click` (the row opens the document on the page, then a control downloads; also give `close_label`), or `open_then_save` (the row opens a PDF in a new tab). `download_label` is the control's visible name. To find out, open one row and close it again without saving anything; if a row doesn't open (some lists mix in plain entries), try the next one or two.
   - `filters` you had to change (`label` and `choose`; use `{{patient}}` for the child and `{{longest}}` for the longest period), `apply`, and `next_page` if the list has pages.
   Also note `signed_in_labels`: navigation names that show only when signed in.
   You don't need to work out how to save a file without a Save box here. `/claims-run` finds that out on the first download and remembers it.

   On an insurer's portal, also look for the plan's own booklet. It is usually called a summary plan description, plan document, benefit booklet, certificate of coverage or evidence of coverage, and sits under a menu like Benefits, Coverage, Plan documents, Forms or Resources. If the portal has a search box, searching those names is fine. Some portals ask for a plan year or effective date first: choose the one that covers this year. List every candidate link under `plan_documents`, each with `navigate`, its visible `label`, and any `filters` and `apply` you needed. Don't open them yet.

4. Save it all as one JSON file and run `claims discover-draft <root> <portal id> <survey.json>`. It answers what it recognized (`found`), what it couldn't name (`unrecognized`) and what it can't use (`unusable`).
   - For each `unrecognized` label, ask the parent what it is. If it's a kind of document this tool handles, say which word names it and run the survey again; otherwise leave it.
   - `plan_booklet` is the link taken to be the plan's booklet, or null. If it is null on an insurer's portal, tell the parent you couldn't find the booklet there and ask whether they have it as a PDF (often from their employer's benefits site); they can drop it into the claims folder and tell you.
   - If a kind is `unusable`, tell the parent plainly: documents of that kind will need to be dropped into "Docs to file" by hand.

5. For each kind in `needs_confirmation`, show the parent the `example` row and where it was found, and ask: "Is this your <superbill / invoice / receipt / EOB / letter>?" Only after a yes: `claims discover-confirm <root> <portal id> --type <kind>`. Nothing of a kind is downloaded before this.

6. Carry on with `/claims-run`. The draft is used on this computer only and is marked unverified. On an insurer's portal with no claim form recipe, the first claim is a guided filing: `/claims-submit` walks the form with the parent, who presses Submit, and saves what it learned.

7. Once the portal is mapped and its first documents have come down, ask once whether to send the map back to the team. Frame it as helping the tool learn how each unique portal works for future families, never as a favour to the company. Run `claims discover-share <root> <portal id>` and ask its `question` word for word. Show `redacted` if they want to see exactly what would go.
   - After a yes: `claims discover-share <root> <portal id> --digest <digest>`, then `claims discover-share <root> <portal id> --send`. Send exactly what that prints: through `propose_recipe` if the `claims-instructions` connector is among your tools; otherwise open the `share_page` address (from that answer, or from `claims access`) in Chrome, put exactly what the tool printed into the box on that page, nothing added or changed, and ask the parent to read it and press Send ("This is everything that will be sent. Press Send when you're happy with it."). When the page says "Sent", read the short reference under it, and record it with `claims discover-share <root> <portal id> --sent <reference>`.
   - After a no: do nothing, and don't ask again for this portal.
   - If there is no `share_page` and no connector, skip the question. If the page says something looks personal, or any step refuses, send nothing and say so in a line.
   - Also offer this when a portal could not be worked out at all (nothing usable was found): write what you saw as a failure report (`recipe_id: "none"`, `step: "discovery"`, what you expected, what you observed, and the page's control names), run `claims redact-report <root> <file>`, and after the parent's yes send what it prints the same way. That is how a website this tool can't handle yet gets noticed.

When a reviewed recipe for this portal is published later, `claims portal-recipe` switches to it by itself and retires the draft.
