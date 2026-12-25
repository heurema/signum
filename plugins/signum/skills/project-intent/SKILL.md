---
name: project-intent
description: In opted-in Signum projects, answer what can happen next with scripts/signum.py --project ROOT next --query "topic words". Recover decisions, capture changes and deliver scoped work. For “продолжи разбор поставки” use scripts/resume_delivery.py --project ROOT --rehearse. For “continue the handoff” or “продолжи передачу” use the handoff command. Skip routine independent edits.
---

# Project intent

Use the user's project root. Resolve scripts beside this installed file. Reply in the user's language.

Use focused CLI lookups for project memory. Keep raw journals and project-wide status, history or contract dumps out of the conversation, including parallel reads. Check code and tests directly.

- For an agreed rule use `python3 -B scripts/recall.py --project ROOT --topic KEY` if known, otherwise `--query "distinctive words"`. Stop on a sufficient current match. If a preview needs detail, use its key directly. Consult the short index only when no relevant key surfaced.
- For the next step or delivery readiness use `python3 -B scripts/signum.py --project ROOT next --query "subject words"`. Use the exact permission topic or just the subject. Omit the query when no subject was given. On a miss, locate the key with recall. For a relevant preview retry next with its exact key. Use `changed_decisions` for current terms and sources. Keep the reported block. Ask which contract only if several fit.

Search results are leads. Only confirmed versions govern work. A request to change the agreed method still needs the owner's decision.

Apply the project workflow when the root has its own `.signum/state.json` or its project instructions identify Signum. The core requires the local journal for writes. In other projects continue in ordinary chat. Only an explicit request to connect a project starts [project setup](../setup/SKILL.md). A parent project, another open chat or an installed language profile grants no opt-in.

## Project advice and decisions in ordinary chat

Before recommending or drafting a project approach, follow the scope check in [chat decisions](references/chat-decisions.md). A request for a “command” can define the operation while leaving its interface open. Look for a choice covering this operation. If several project entry points fit, ask which should perform it before proposing files or recording a contract. Use the same reference to capture a choice or resume a discussion.
Continue an authorized step using the current project decision. When a request conflicts with it, the first question is whether to replace the agreed choice. Stop there until answered. Discuss implementation details once the change is confirmed. Exploring an alternative leaves the choice open.
Use native receipts for attribution. Routine independent edits stay in ordinary chat.

## Starting a project or deciding where to begin

For an open kickoff, cross-component advice or a question about a running system, use the [project evidence workflow](references/project-evidence.md) and the read-only `orient.py --sources` index.

When asked to start slowly, initiate a project or work out what to do next, run `python3 -B <this-skill>/scripts/orient.py --project ROOT` and read the project's instructions. This read-only inventory shows the actual files, toolchain markers and recorded work. Open the relevant project plan, brief, latest mockup or earlier owner discussion. If there is no local link, use available project chat search by project name and subject. Check the owner's actual words before relying on a summary. An empty folder can belong to a project with substantial design work elsewhere.

On a repeated kickoff, start from today's files, current decisions and the owner's corrections in the earlier project chat. A request to revisit the starting point in an opted-in project calls for a fresh look. Carry forward useful materials. Examples, mockups, assistant suggestions and withdrawn proposals supply context and do not authorize a new rule, contract, scaffold or implementation.

Resolve intent questions internally first. Read the relevant source or try an inexpensive reversible example. On consequential ambiguity, the lead (typically Sol) can delegate one independent check to a native Astra agent while developing a recommendation. Give it the minimum relevant facts and ask it to find an unsupported premise or a counterexample. Check its objection against evidence and synthesize once. If that reviewer is unavailable, do the check locally. Agreement between models cannot supply an owner's preference or approval.

Give the owner a brief concrete result and the next step. If the decision can wait, proceed within scope with zero questions. When only the owner can resolve a choice that changes the next step, ask one focused question and say what depends on it. If the owner has no formed preference yet, offer a worked example. Avoid turning an internal list of questions into an interview. Ordinary independent tasks need no second agent.

Use the same reasoning later when a substantive request appears to assume earlier work is finished or changes an agreed sequence. Look at the relevant decision, task list or handoff and actual files or delivery result. Tell the owner which earlier step is still open and how it affects this request. A real prerequisite or an explicit prior commitment warrants pausing the dependent part and recommending a way forward. A preferable order alone is advice. Independent work can proceed. A consciously changed priority is the owner's choice. Do not turn every open task into a blocker or require a planning round on routine edits.

For an adopted Rust direction, distinguish an empty Cargo workspace from selection of an application starter or the first domain crate. A concrete owner instruction to recover a schema or create only an empty workspace gives the scope for that action. Carry out that scope directly, without reopening settled choices. A regular change in a working codebase keeps its normal path.

## From a request to working code

During a pilot with a designated Signum feedback backlog, use the [pilot feedback route](references/feedback.md) for an observed plugin bug, friction or idea. Flush pending observations at a handoff or blocker and report the returned SGF ID or pending status. Continue independent work. Logging grants no authority to repair the plugin.

Use this path for a substantive change or when the owner asks to work under a contract. A routine edit can stay in ordinary chat. Read the relevant existing behavior. If two readings imply different outcomes, give the smallest example that separates them. When the outcome is already agreed, keep it fixed across options and ask only about the remaining implementation choice before editing. Research a material unknown only until it changes that choice.

If the project has a language workflow in `mise-tasks/signum-<language>`, inspect that project-owned task when drafting verification. Choose the smallest checks that exercise the promised behavior, name them in the contract and run them through the normal evidence step. A missing required check leaves the criterion open. Projects can keep their existing verification commands.

Use the project root of a small isolated working copy. Run the adjacent `scripts/signum.py --project ROOT draft --topic KEY` with JSON on stdin:

```json
{"request":"Full verbatim owner message","owner_turn":"codex:turn:<actual turn UUID>","outcome":"Observable behavior","rationale":"Why, including any clarifying answer","excludes":"Behavior and actions outside this change","files":["relative/file"],"report":"check.json","verification":"Concrete success example and a counterexample"}
```

List decision dependencies in `depends_on` as exact `{"topic":"…","id":"…"}` versions. Use an empty list for genuinely independent work. Use a new report path. Supply a real owner turn identifier from the conversation and the full original wording when it actually assigns this work. Alternatively use `basis` with the topic and exact ID of a current owner-confirmed decision that selects it. Read the source and check the scope yourself. Never make up an identifier or use an example as an assignment. For a revision pass `expected` with the confirmed permission ID. Show the outcome, limits, paths, check and report. Only confirm the displayed permission when its full scope is authorized.

Run `start ID --touch path` before editing; repeat `--touch` for additional intended files. Implement the smallest change. If the work needs a wider boundary, stop and propose a revision. Record the check and hand the exact version to the owner using [the delivery steps](references/delivery.md). A failed check or an extra workspace change blocks delivery. A local scope check covers persistent changes in this copy; it grants no external side effects.

## Delivery investigations

Use the current Desktop receipt when supplied. Otherwise run `scripts/resume_delivery.py --project ROOT --rehearse`. If several records match, ask which one. Use `--id` or an explicitly selected `--pair ID1 ID2` with the supplied IDs. For a trial result, state what verified in the disposable copy and what still requires the owner's decision. See [delivery](references/delivery.md) for recovery details.

## A decision in conversation

Keep ordinary edits, small reversible choices and open brainstorming in the normal conversation. Continue independent work while an important choice is open. Use the local journal for a real decision. `core` below is `python3 -B <skill-directory>/scripts/signum.py --project <root>`.

For a known topic and complete wording, read this skill and run `core prepare --topic KEY` together. Send `summary, source, reason` on stdin. Include `expected` for a particular predecessor or `null` for a deliberately new topic. Display the exact pending terms. For relative changes first resolve the current wording. Surface any conflict.

For a native chat decision use the source-checked capture workflow first. In the manual journal workflow, for whole, unqualified assent to a displayed plain decision, run `core assent` once. Send JSON with `reply` (verbatim), `shown` (complete wording), and the proposal `id`. If the wording was shown before staging, send `record` instead of `id`, including the known predecessor. A returned `confirmed` or `already_current` completes the turn. Changed terms stay open. For a rich record, permission, competing version or a clear affirmative outside the short vocabulary follow [Recording a choice](references/decisions.md). Preserve the original authority limits and the project's agreed research method.

## Resuming or delivering work

When a participant hands an interdependent task to another executor or asks to resume a handoff, use [linked tasks](references/handoff.md). A fresh executor reads `scripts/signum.py --project ROOT handoff` once. For routine edits and ordinary next-step questions keep the usual workflow.

For a contract use `python3 -B <skill-directory>/scripts/signum.py --project <root> contract [--topic <key>]`. Include intended result, scope that can proceed now, open decisions, acceptance observation and authority limits. Distinguish proposed checks from observed evidence. Use `history --topic <key>` for earlier wording. For a change from agreed contract through verification and owner acceptance follow [Delivering an agreed change](references/delivery.md).
