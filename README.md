# Autonomous Support Desk — build journal

Entry for the **Klymb x Xpectrum Workflow Hackathon 2026** (solo entry, team code NN4N4P).

The workflow is a support desk for a small online course business: a student submits a form, the
workflow classifies the ticket, retrieves the help-centre articles that apply, decides whether a
human must handle it, drafts a reply that cites the articles, and returns a structured record for
the support queue.

Published workflow: https://cloud.xpectrum.dev/agents/53260ab7-729b-4e78-8b32-d5f3f8e14618/flow

This journal records what was actually built, in the order it happened, including the parts that
broke. Times are Cairo time (EET).

---

## 18 December 2026

**16:31** Read the kickoff email and the live hackathon page before building. Confirmed the entry
requirements on the page itself rather than from the FAQ: a problem selection, a published
workflow link, a two-minute video, and this public build journal.

**Problem chosen:** support triage for a small online course business. The operator is one or two
people; tickets arrive by form; the same handful of questions repeat; refund and grade-change
requests must not be answered by a machine on its own. The problem statement asks for category,
urgency, confidence, missing fields, requested action, sources, a suggested reply, a human-review
decision and a destination queue, so the workflow returns exactly those fields.

**16:31** Created the first canvas, "Autonomous Support Desk". Tried the in-app Builder assistant
to lay out the graph. It produced a draft that would not load, so I deleted that attempt and built
the graph node by node on the canvas instead.

**16:48** Created "Autonomous Support Desk v2" and built it by hand.

**16:57** Connected a Gemini model provider. Until then the model nodes had nothing to call.

**17:35** Canvas had five working parts: the form trigger, an AI classification node, a custom
function that retrieves help-centre articles by keyword scoring, a custom function that applies the
escalation policy, and an AI node that drafts the reply. The old default custom-function template
was deleted.

## 19 December 2026

**14:15** Signed in to continue. Worked out where run results appear: the editor's run panel opens
the run, but any run error replaces the editor with a generic "Something went wrong" page, so the
results were read from the run endpoint directly instead of the panel.

**14:27** First real test run failed with `message in input form must be less than 64 characters`.
The form had been created with the default 64-character cap on every field, and the run panel also
labelled fields "(optional)" that the server treated as required. That is a defect a real student
would hit on their first ticket, so it was fixed rather than worked around: message raised to 2000
characters, subject, name and email to 200, and the order reference made genuinely optional.

**14:27** Published. The live version and the draft now match.

**14:29** The same test ticket (a 90-character password-reset message with no order reference) now
passes validation and starts a run.

**14:29** The run then stopped at the first AI node: the model key returned
`429 RESOURCE_EXHAUSTED`, free-tier quota `limit: 0`, with a retry window of about 19 hours. No
test result and no demo recording is possible until a model answers. This is recorded here rather
than hidden: the graph is built and published, the AI steps are unverified against live output.

---

## What the workflow does

1. **on Form submission** — student name, email, subject, message, optional order reference.
2. **Extract parameters** (AI) — category, urgency, confidence, key facts, missing fields,
   requested action, as strict JSON.
3. **Retrieve articles** (custom function) — scores a nine-article help corpus against the message
   and returns the top articles plus their IDs.
4. **Policy gate** (custom function) — decides whether a human is needed, the destination queue,
   the escalation reason, and whether a requested action may proceed. Refunds, grade changes and
   account changes never pass the gate automatically.
5. **Draft reply** (AI) — writes the reply in the ticket's language, cites article IDs, asks for
   missing fields, and never claims an action was taken.
6. **Output** — returns category, urgency, confidence, suggested reply, needsHuman, escalation
   reason, destination queue, proposed action status, missing fields and sources.

## Still open

- Run the four test tickets (password reset, urgent outage, incomplete ticket, duplicate charge
  with a deadline) once a model is available, and record the actual returned values here.
- Record the two-minute walkthrough.
