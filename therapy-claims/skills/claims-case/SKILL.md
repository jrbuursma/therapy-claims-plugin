---
name: claims-case
description: Work one case: records request, appeal, network-gap request or call
---

Read the `therapy-claims` skill first and follow its rules throughout. `claims` below means the local tools: `node "${CLAUDE_SKILL_DIR}/../therapy-claims/scripts/claims.mjs" <command>`.

1. **Pick the case.** `claims cases <root>` lists them. If the parent didn't name one, offer the open case with the nearest deadline.

2. **Draft it.** `claims case <root> <case id>`. Three outcomes:
   - `drafted`: files are in `Drafts/<case id>/`. Go to step 3.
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

4. **Everything else needs one approval.** Show the parent the `summary` line as it is, then the letter or the packet's contents. Ask one question: "Send this?" If they want changes, edit the file in the case folder, run `claims case-refresh <root> <case id>`, and show the new version.

5. **Only after a clear yes:** `claims case-approve <root> <case id>`. It returns the exact files, channel and destination. Send exactly those, and nothing else:
   - `fax`: use the fax connector if one is connected, to the destination number. If none is connected, tell the parent the packet is ready to fax or upload and where.
   - `mail`: the parent prints and mails it. Say where to, and suggest a mailing method with tracking.
   - `portal`: upload using the insurer's recipe, reading back what was attached before submitting.

6. **Record it:** `claims case-sent <root> <case id> --date <date sent> [--confirmation <n>] [--insurer-case <n>]`. This fails if any file changed after approval; if it does, go back to step 4. Copy what was sent, and any confirmation page, into `Submissions/`.

Never run `case-approve` on the parent's behalf, and never send anything the approval didn't list.
