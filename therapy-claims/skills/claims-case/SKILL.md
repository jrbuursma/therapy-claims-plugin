---
name: claims-case
description: Work one case: records request, appeal, network-gap request or call
---

Read the `therapy-claims` skill first and follow its rules throughout. `claims` below means the local tools: `node "${CLAUDE_SKILL_DIR}/../therapy-claims/scripts/claims.mjs" <command>`.

1. **Pick the case.** `claims cases <root>` lists them. If the parent didn't name one, offer the open case with the nearest deadline.

2. **Draft it.** `claims case <root> <case id>`. Three outcomes:
   - `drafted`: a records packet is one PDF in "Ready to send"; letters and notes are in `Drafts/<case id>/`. Go to step 3.
   - `blocked`: `needs` lists exactly what is missing and who can supply it.
     - An item that may not apply: insurers list documents that only apply in some cases (a discharge summary "if the patient is no longer receiving services"). A need that says "may not apply" comes with the question to ask. Ask it first, with buttons, before asking anyone for a document. If it doesn't apply: `claims case-item <root> <case id> --item "<the item as the letter words it>" --answer not-applicable` (add `--reason "<one plain sentence>"` when the tool has none of its own). The cover sheet then tells the insurer it is not enclosed and why. The parent can say this about any item on the letter; never decide it yourself, and never treat a missing item as not applicable because it is inconvenient.
     - The parent decides what goes in. For every item the letter asks for that isn't on file, tell them the insurer asked for it, then ask whether to include it, with buttons: "I'll get it" or "Send without it". Say once, plainly, that a packet sent without something the insurer asked for may get the claim held or denied again. If they choose to send without it: `claims case-item <root> <case id> --item "<the item as the letter words it>" --answer leave-out` (their reason with `--reason` if they give one), then draft again. The packet is built with what they chose, and its cover sheet lists what is not enclosed. Never refuse to build a packet the parent has asked for, and never leave an item out without asking.
     - A document that is on file under another name: if the parent says a document they have already covers an item (an "evaluation and treatment plan" for a plan of care), check its dates. If the dates it covers were not recorded when it was read, read the dates off the document itself and record them with `claims doc-period <root> <file name> --start <date> --end <date>`, then draft again; don't ask the therapist for something already on file.
     - `from: provider`: a message to the provider is already drafted in the case folder. Show it; the parent sends it (or approves you sending it, as its own batch).
     - `from: parent`: ask for it in one plain sentence, and say to drop it in "Docs to file".
     - `from: agent`: do it yourself. For a network-gap case this is the insurer's provider-directory search: run it for the discipline, pediatric, near the family's ZIP; save the result page as a PDF in `Insurer/Evidence/` named with today's date; then record what it showed, including results that don't help the family's case, with `claims case-evidence <root> <case id> --date <today> --description "..." --file "Insurer/Evidence/<file>"`. Report clinics that are generic or not pediatric as ones for the parent to call. Never leave a result out.
     Then draft again.
   - `refused`: say why in one sentence.

3. **Call scripts** (`needs_approval: false`) are for the parent to use. Show the script. Nothing is sent. When the parent tells you what the insurer said, record it as a parent statement and run `/claims-run`.

   **Records packets are reviewed before they are shown.** Both `drafted` and `blocked` answers for a records case carry `review` (also `claims case-review <root> <case id>`): the packet read the way the insurer's reviewer reads it. Did a doctor order the therapy; is there a diagnosis that matches the claim; are there measurable goals with how often and for how long; does the plan cover the claim's dates; is anything in it more than the letter asks for.
   - If `review.to_read` lists documents, read each one now and record what it says with `claims doc-facts`, then review again. Don't show a review with "Not checked yet" lines you could have settled by reading.
   - Show `review.lines` to the parent as written, before the contents list. For each line marked "Needs attention", ask the one question or make the one offer in it (a document to ask for, which diagnostic report to send, a clarification), with buttons where you can. The parent decides: they can fix it, or send as it is.
   - Never add your own opinion of whether the claim will be paid, and never say a packet is sure to be accepted.

4. **Everything else needs one approval.** Show the parent the `summary` line as it is, then the letter or the packet's contents. For a records packet the answer has `contents`: show every line of `contents.lines` exactly as written, as a numbered list (each document, its date, its page count and its file name, then the total, then anything the letter asked for that is not included and why), and say where it is going (fax number or address). Never ask "Send this?" on a page total alone. The packet holds the least that answers the letter: where several documents of one kind are on file (several diagnosis reports), only the newest goes in and the rest are listed as on file and not included. The parent can change that for any single document: `claims case-doc <root> <case id> --doc "<file name>" --answer leave-out` or `--answer include`, then draft again and show the new contents. If a packet is long (over about 20 pages), point out which documents make it long and ask whether they want all of them. If the parent asks to see a document, open that file for them. Ask one question: "Send this?" If they want changes, edit the file in the case folder, run `claims case-refresh <root> <case id>`, and show the new version.

5. **Only after a clear yes:** `claims case-approve <root> <case id>`. It returns the exact files, channel and destination. Send exactly those, and nothing else:
   - `fax`: the parent attaches the file. A records packet is one PDF in the "Ready to send" folder, named by date, insurer, claim and therapist ("2026-12-16 Records packet - UMR claim 12345 - Dana Whitfield.pdf"). If a fax connector is connected, open its upload panel in the chat with the destination number filled in, and tell the parent exactly which file to pick: its name, in "Ready to send". Don't try to upload the file yourself and don't open the fax service's website. If no fax connector is connected, tell the parent the file is ready, where it is, and the number to fax it to.
     Never send to any number other than the one `case-approve` returned. Check the connector's result before recording it as sent: "queued" is submitted, not delivered; look the fax up again before the end of the session and say which it is.
   - `mail`: the parent prints and mails it. Say where to, and suggest a mailing method with tracking.
   - `portal`: upload using the insurer's recipe, reading back what was attached before submitting.

6. **Record it:** `claims case-sent <root> <case id> --date <date sent> [--confirmation <n>] [--insurer-case <n>]`. This fails if any file changed after approval; if it does, go back to step 4. Copy what was sent, and any confirmation page, into `Submissions/`.

Never run `case-approve` on the parent's behalf, and never send anything the approval didn't list.
