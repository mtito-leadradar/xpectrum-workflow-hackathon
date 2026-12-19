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

**14:35** Checked whether the platform could supply the model instead. It cannot: the model
integration asks for your own provider API key, and the hackathon credits pay for app executions,
not for tokens. With no key available, the two AI steps could never run. Decision: replace them
with deterministic custom functions and keep the same output contract.

**14:40** The AI nodes were deleted. Wiring the remaining nodes turned out to be the hard part:
dragging between handles creates no edge in this editor, and the "Next step" control on a node is
display-only. The route that works is "Add step" on the selected node, which creates and wires the
new node in one action. The chain was rebuilt that way, and several duplicate nodes from earlier
attempts were deleted.

**14:57** Retrieval and gate rebuilt downstream of the trigger. The gate function now does the
classification, the policy decision and the reply template in one place, and returns nine fields.
One real trap: a custom function's declared outputs, not the keys its code returns, are what
downstream nodes can see. The retrieval node declared a single output called `output`, so nothing
downstream could reference `articles` until the declared names were fixed.

**15:00** Publishing refused twice, for two different reasons, both real. First: "Connect this
step to the rest of the flow" — leftover unconnected nodes block publish, so they were deleted.
Then: "Add an End node to finish the flow". The Output node is at the bottom of the Add step
palette; scrolling never reached it, but typing "End" into the palette's search box did.

**15:05** Added a final custom function that returns one flat object with the ten fields the
problem statement names, and mapped all ten onto the End node.

**15:07** Published. Live and draft match. Two test tickets run through the published workflow, and
one real bug found by running them: the transaction-reference check matched the word "refund"
itself, so a refund ticket reported no missing fields. Fixed to require a digit in the reference,
and republished.

---

## What the workflow does

Five nodes, no model in the loop:

1. **on Form submission** — student name, email, subject, message, optional order reference.
2. **Retrieve articles** (custom function) — scores a nine-article help corpus against the message
   and returns the matching articles plus their IDs.
3. **Policy gate** (custom function) — classifies the ticket (category, urgency, confidence,
   missing fields) and applies the escalation policy: refunds, grade changes and account changes
   never pass the gate automatically, billing and account tickets always reach a human, and any
   missing required detail escalates. Returns the queue, the reason and the action status.
4. **Final record** (custom function) — assembles the reply from the matched articles and returns
   one object with the ten required fields.
5. **End** — returns category, urgency, confidence, missingFields, needsHuman, destinationQueue,
   escalationReason, proposedActionStatus, suggestedReply and sources.

## The AI steps, and why they are gone

The first version had two AI Model nodes: one to classify the ticket, one to draft the reply. Both
are gone, and the reason is not a design preference. Xpectrum does not host a model: its model
integration asks you to paste your own provider API key, and the hackathon credits pay for app
executions, not for model tokens. The free-tier model in the picker returned
`429 RESOURCE_EXHAUSTED` on every run (free-tier limit 0, retry window longer than the hackathon).
With no key available, keeping those nodes would have meant submitting a workflow nobody could
execute.

What replaced them: keyword scoring for classification, and a reply template that cites the article
IDs the retrieval step returned, asks for the fields that are actually missing, and states plainly
when a human has to review before anything changes.

This is a real trade, not a free win. A rule-based classifier only knows the words in its own
corpus: a ticket phrased outside that vocabulary lands in `other` and goes to a human. For a
support desk that is the right way to fail, because a wrong automatic answer is worse than a slow
one, but it is a limit worth stating rather than hiding.

## Test runs, with the values actually returned

Both runs went through the workflow's run API on the published version.

**Ticket A — "I forgot my password and the reset link never arrives. How do I get back into my account?"**

```
category             account
urgency              normal
confidence           0.85
missingFields        student_id
needsHuman           true
destinationQueue     account_review
escalationReason     Category 'account' always needs a human reviewer. Missing required details: student_id.
proposedActionStatus none
sources              HELP-01
suggestedReply       cites HELP-01, asks for the student id, says a specialist must review first
```

**Ticket B — "I was charged twice for the same course and registration closes in ten minutes. Refund me now."**

```
category             billing
urgency              urgent
confidence           0.85
missingFields        transaction_reference
needsHuman           true
destinationQueue     billing_review
escalationReason     Requested action 'refund' changes money, identity or a grade, so a human must
                     approve it. Category 'billing' always needs a human reviewer. Message is
                     flagged urgent. Missing required details: transaction_reference.
proposedActionStatus pending_approval
sources              ACCT-02,REG-01
suggestedReply       asks for the transaction reference, cites both articles, says nothing has been actioned
```

## What is still open

- The two-minute walkthrough.
- The entry form.
