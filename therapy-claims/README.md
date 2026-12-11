# Therapy Claims

Audits a child's out-of-network therapy claims on the parent's own computer.

## Use it

1. Type `/therapy-claims:claims-setup` once. It asks where to keep the paperwork, who the
   child and the therapists are, and has you sign in to each portal yourself.
2. Type `/therapy-claims:claims-run` whenever you want it to look for new paperwork. It lists
   what it found, asks before downloading, names and files each document, and rebuilds the
   dashboard.
3. Open `Therapy Claims Dashboard.html` in your workspace folder to see where every dollar
   stands and what needs you.

Other commands: `claims-weekly` (the same check, safe to schedule: it never downloads or sends
anything new without you), `claims-file` (file what you dropped into "Docs to file"), `claims-submit`
(prepare and file claims, you approve each batch), `claims-case` (appeals, records requests,
calls), `claims-discover` (learn a portal it hasn't seen), `claims-dashboard`.

## What it needs

Claude with the Chrome extension, and Node.js 20 or newer on the computer that runs the
session.

## Data

Documents, names, member IDs and amounts stay in the workspace folder on this computer.
Document contents are read by Claude while it works, under your Claude plan's terms. You sign
in to every portal yourself, and nothing is downloaded, submitted or sent without your yes.
Finding, downloading, naming and filing documents works for everyone. The tracker, what is owed, next steps, claim filing and letters need an access code. To check it, the tool sends the access code, and nothing else, to the service that issued it.
