---
name: claims-file
description: File whatever is in Docs to file
---

Read the `therapy-claims` skill first and follow its rules throughout. `claims` below means the local tools: `node "${CLAUDE_SKILL_DIR}/../therapy-claims/scripts/claims.mjs" <command>`.

For each file in `Docs to file/`: read it, extract it against the schema for its type, and run `claims ingest`. Then run `claims reconcile "<root>"`. Report what was filed and where, what went to `_duplicates/`, and any question that is now on the To do list.
