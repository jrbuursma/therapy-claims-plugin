---
name: claims-submit
description: Review and approve the out-of-network claims that are ready to file
---

Read the `therapy-claims` skill first and follow its rules throughout. `claims` below means the local tools: `node "${CLAUDE_SKILL_DIR}/../therapy-claims/scripts/claims.mjs" <command>`.

1. **Plan.** `claims submit-plan <root>`. Show the parent the `summary` line, then one line per claim (provider, month, sessions, total, what's attached). List every `excluded` session with its reason in plain words. A superbill that fails its checks, a session past the filing deadline, and a session already covered by a claim are never filed; say what would fix each.

2. **One approval.** Ask once: "File these?" Only after a clear yes: `claims submit-approve <root> --digest <digest from the plan>`. If it answers that the batch changed, show the new plan and ask again.

3. **For each approved submission, one at a time:**
   1. Ask the parent to sign in to the insurer portal if it isn't signed in. Never type credentials.
   2. `claims submit-steps <root> <submission id> --portal <insurer portal id>`. It answers with a `mode`. If the mode is `guided`, nobody has this form yet: follow "A form that is new" below instead of the rest of this step. Otherwise carry the `steps` out in order, exactly:
      - `fill`: type `value` into the field labelled `label`. Honor `clear_first` and `dismiss_picker`, and read `gotcha`. Then read the field back; it must equal `read_back`. If it doesn't, fix that field once. If it still differs, leave the form without submitting and tell the parent.
      - `click`, `attach`: only the named button or field, only the listed files.
      - `review`: read the review screen and write what it shows as JSON (`patient`, `provider_name`, `service_lines`, `total`, `attachments`), then `claims submit-review <root> <submission id> <that file>`. Submit only if it answers `ok: true`.
      - `ask_parent`: the form asks something the claim doesn't answer. Read the question to the parent word for word, enter exactly what they say, and keep the answer nowhere.
      - `parent_reviews`: after the check above says `ok: true`, tell the parent the review screen is ready and what it shows (`show`), and wait for them to read it and say yes. A no means leave the form without submitting.
      - `parent_submits`: ask the parent to press the named button themselves. Don't press it.
      - `submit`: click the one named button. Click nothing else on this page.
      - `confirmation`: read the confirmation number and save the page as a PDF.
   3. `claims submit-confirm <root> <submission id> --confirmation <n> --date <today> --portal <insurer portal id> --page <saved pdf>`. If it answers `tool_may_submit_next_time: true`, tell the parent: "That's gone in cleanly twice now. From the next claim I can press Submit for you, after you've checked the review screen."

**A form that is new (mode `guided`).** This is how the tool learns an insurer's form, with the parent watching. Say so up front: "I haven't filed on this form before. I'll fill it in step by step from the claim you approved, ask you anything it wants that I don't have, and you'll check it and press Submit yourself."
   1. The answer includes a `sheet`: the approved claim as named `values`, the `service_lines`, and the `attachments`. This sheet is the only thing you may type from.
   2. Go to the form and work through it one page at a time. Before each page, tell the parent where you are in a few words ("Page 2 of about 6: the provider"). For each field, read its label and decide which sheet value it asks for.
      - It matches a value: enter it, in the format the field wants, then read it back. If it doesn't read back exactly as typed, try once each, gentlest first: clear the field before typing; press Escape to close a calendar or list that opened instead of using its own button; both. Still wrong: ask the parent to look. Note what worked (a date picker to dismiss, a masked amount to clear first, characters it refuses) so the next filing does it straight away.
      - The sheet has nothing for it (an accident question, other coverage, a relationship): ask the parent, word for word, and enter their answer.
      - You can't tell what it wants: ask the parent. Never guess, and never leave a required field to chance.
      - Anything about bank accounts, cards, direct deposit or passwords: stop and tell the parent. You never enter those.
      One service line at a time, in the sheet's order, adding a row when the form needs one. Attach only the listed files.
   3. On the review screen, read back what it shows and run `claims submit-review` as in step 2 above. Only if it answers `ok: true`, show the parent the same summary and ask them to read the screen and press Submit themselves. If it differs, fix that field once; if it still differs, leave without submitting and say what differed.
   4. Read the confirmation number and save the page as a PDF.
   5. Write down what you did as a form log (JSON): `navigate`, then every field in order with `step` (the page heading), `label`, `kind` (`text`, `select`, `date`, `choice`, `file`, `button`), `source` (the sheet value's name, or `ask_parent`; none for buttons and the file field), `per_service` for the fields repeated per service line (and the button that adds a row), and `format`, `clear_first`, `dismiss_picker`, `gotcha` where they applied. Then `review_marker`, `submit_label`, `confirmation_marker`, and `confirmation_example` (the number you just got; only its shape is kept). No values and no answers go in the log. Run `claims form-learn <root> <insurer portal id> <log.json>`; if it refuses, fix what it names and run it again.
   6. Record the confirmation as in step 3 above, whether or not the form was saved. The next claim replays what you learned.
   7. After the first clean filing with a learned form, ask once whether to share the form's layout: `claims form-share <root> <insurer portal id>` prints the `question` and exactly what would go. After a yes: `--digest <digest>`, then `--send`, send exactly what that prints (to `propose_recipe` on the `claims-instructions` connector if you have it; otherwise through the `share_page` in Chrome as the main skill's Sharing rule describes, with the parent pressing Send), then `--sent <reference>`. With neither route, skip the question. After a no, don't ask again.

4. **If something goes wrong:**
   - A learned form no longer fits the page (a field is missing, refuses its value twice, or the review differs): leave without submitting, `claims submit-abandon ... --note "..." --portal <insurer portal id> --problem form`, and tell the parent plainly. The next attempt is guided again and the parent presses Submit until it has proved itself.
   - The session times out before submit: the partial form is gone. `claims submit-abandon ... --note "..."`, ask the parent to sign in, and start that claim again from the first step.
   - Submit was clicked and no confirmation appeared: `claims submit-unknown ... --note "..."`. Do not try again. Check the portal's submitted-claims list on the next run.
   - The parent changes their mind before submit: `claims submit-cancel ... --note "..."`.

5. Run `/claims-run` so the dashboard and To do list reflect what was filed.

A corrected claim is filed only when the parent asks for it and gives the reason: add `--corrected <session ids> --reason "<their reason>"` to both the plan and the approval.

Never run `submit-approve` on the parent's behalf. Never submit a claim that already has a confirmation.
