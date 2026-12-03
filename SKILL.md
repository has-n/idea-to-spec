---
name: idea-to-spec
description: 'Turn a vague product idea, one-line feature request or thin ticket (e.g. "add an MCP server") into a spec a coding agent can build from: confirm users and benefit, walk the user journey and find where people fall off, map the decisions the work forces, interview the user, then check the spec with a fresh reader. Use for "spec this out", "flesh this out", "grill me", "what am I missing", or any short request headed for a coding agent.'
---

# Idea to spec

Turn a short, underspecified product idea into a spec that a coding agent can build from without coming back with questions and without guessing at anything that matters.

## Why this exists

A one-line idea like "add an MCP server" hides a dozen decisions: which tools it exposes, who may call it, how they authenticate, what limits apply. A coding agent handed the one-liner makes every one of those decisions silently, with plausible defaults, and the user finds out which were wrong at review. Worse, the agent builds the feature and not the experience around it: the server works, and nobody thought about how a person finds it, gets through login, or what they see when they hit a limit.

The job here is to find those decisions before any code exists, settle the ones that matter with the user, and write the result down so the agent's remaining freedom is in how to build, not in what to build.

The person bringing the idea usually doesn't know what they haven't thought about. So the work is less "ask them what they want" and more "work out who this is for, how they would move through it, and what that forces someone to decide, then find out which of those the person has a view on".

A note on words: below, "the user" is the person you are working with, and "end users" are the people who will use the thing being specified.

## Before starting: is the full process warranted?

- **The request already says everything that matters** ("change the daily cap from 50 to 100"). Say so, write a few lines of spec, and stop. Running an interview on a complete request wastes the user's time and teaches them to avoid the skill.
- **It is a defect in existing behaviour.** The intended behaviour is already decided; what is needed is a bug report with reproduction steps, not a journey.
- **It is really several independent pieces of work.** Say so, agree on an order, and spec them one at a time. A spec that keeps growing is usually two features.

If the work turns out bigger or smaller than it first looked, say so and change course.

## Process

### 1. Read before asking

Collect what can be learned without the user: the ticket and any linked docs, any standing product context (who the product's users are, tiers, principles, earlier specs), and the codebase if one is reachable (stack, existing auth, the endpoints or services this would build on, existing screens and flows, conventions, tests). Keep reading until you can explain how the relevant parts work today and what this change would touch.

Never ask what the project already answers, and never reopen what the user has already decided. If no codebase is reachable, don't guess: note which facts the agent will need to confirm in code and carry them into the spec under "Verify in code".

If the idea rests on a technology, protocol or third-party service, look up its current documentation before mapping decisions. The decision map is only as good as your knowledge of the domain, and for fast-moving technology that knowledge is often out of date.

### 2. Confirm the end users and the benefit

Everything downstream depends on this, and it is confirmed with the user, never assumed.

Say back in two or three sentences what you think is being asked for, plus anything you found in step 1 that bears on it: a constraint, a conflict with existing behaviour, a cheaper path.

Then establish the points below. Where the ticket or product context already answers one, restate it and ask for corrections. Where it doesn't, ask an open question with no suggested answers. Options steer: a user offered three plausible reasons will pick one, and their real reason may have been a fourth. Their own words carry intent a menu can't. Switch to proposals and options only after the why is clear.

- **Who the end users are**, specifically. "Users" is not an answer; "logged-in readers who already use an AI assistant" is. If there are several kinds (a reader, an admin, a developer integrating it, an AI assistant acting on someone's behalf), name each one, because they take different journeys.
- **What they do today** to get this job done, or that they can't do it at all.
- **What gets better for them** when this ships, in terms they would recognise. Also what the business gets out of it, if that is different.
- **Why now**, and what happens if nothing is built.
- **How anyone would know it worked**: the behaviour or number that would change.
- **Anti-goals**: what would make this a failure even if it technically works, and what must never happen.
- **Prior art**: anything similar they have used elsewhere and liked or disliked. This is the fastest way to learn what they picture.

If the benefit is thin, or the stated end users would not plausibly want this, say so now. Ask whether this is the right shape of solution and whether a smaller thing gets most of the value. A sharp spec for the wrong thing is worse than no spec.

Settle purpose before operational detail. Hosting, tooling and timeline questions come later, because the purpose decides most of them.

### 3. Walk the user journey

For each kind of end user, lay out the path from first contact to the benefit, as numbered steps. A journey usually has these stages, and each needs at least one concrete step:

1. **Discovery**: how they learn this exists
2. **Entry**: what they do to start (install, connect, sign in, navigate, be invited)
3. **First use**: the first time they get value
4. **Outcome**: what they walk away with and where it leaves them
5. **Return**: what brings them back, and how the second time differs from the first

For each step, capture what the end user does, what they see or receive, and what the system does in response. Where a step shows the end user something, sketch it in a few lines of text; a sketch gets corrected faster than a description.

**When there is no front-end UI.** Plenty of ideas have none of their own: an API, an MCP server, a CLI, a webhook, a background job, an integration. The journey still exists. It just runs across surfaces someone else owns: an AI assistant's connector settings, an OAuth consent screen, a terminal, an email, another product's dashboard. In these cases ask the user to sketch the ideal path in their own words, start to finish, as they imagine a real person going through it. If they would rather react than write, draft it for them to correct. Name which surface each step happens on and who controls it, because steps on a surface you don't control can't be redesigned, only prepared for.

Get the user to confirm the ideal path before looking for problems in it. The gaps only mean something against a path the user agrees is the intended one.

**Then find the gaps.** Go through the confirmed path step by step and between steps, and look for where a real person falls off:

- **Missing steps**: the sketch jumps from A to C. How did they get the URL, the key, the account, the permission?
- **Prerequisites**: what must they already have or know at this step, and what if they don't?
- **Handoffs**: where do they leave one surface for another (to log in, to approve, to read the full thing), and do they make it back to where they were?
- **Waiting and silence**: where do they wait, and what tells them something is happening?
- **Refusals**: what do they see when they are denied, rate-limited, expired, or lack access? A dead end, or a next step?
- **Empty and wrong results**: what if the first attempt returns nothing useful?
- **Intermediaries**: if an AI assistant or another system acts for them, what does that intermediary need in order to do the right thing, and what does the person see when it doesn't?
- **The second visit**: does anything that worked the first time break later (session expiry, changed permissions, stale setup)?
- **Existing habits**: does anyone have to change how they work today, and what happens to people who don't?

For each fall-off point, a handling decision is needed: prevent it, recover from it (and how), or accept it knowingly. Don't decide these alone; they go into the decision map in the next step. Some will have obvious handling and become defaults, others are product calls for the user.

For "add an MCP server" to a content site, a sketched path might be: a reader hears the site works with their assistant, adds the server in the assistant's settings, is sent to log in, asks a question, the assistant searches and fetches, the reader gets an answer with a link back. The gaps: where do they find the server address; what if they have no account when the login screen appears; what if they abandon the consent screen; what does the assistant show when a result is something they can't access; what happens mid-conversation when the session expires or the rate limit is hit; why would they come back.

### 4. Map the decision surface

List every decision this piece of work forces, whether or not the user mentioned it. Start with the fall-off points from the journey, each of which is a decision about handling. Then derive the rest from the specific thing being built and from how such things usually go wrong, using these lenses to check for gaps:

- **Surface and contract**: the exact operations or screens, their inputs and outputs, and what is deliberately absent
- **Access**: who may use it, how identity is established, how existing permissions or tiers carry over
- **Data and source of truth**: what is read, written or exposed; which system is authoritative for each piece and who may change it; what must never leak; attribution and retention
- **Limits and abuse**: quotas, rate limits, cost exposure, what a careless or hostile caller could do
- **Failure and edges**: errors, empty states, partial results, expiry, and the inputs nobody plans for (empty, huge, duplicate, repeated, concurrent)
- **Relationship to what exists**: is this independent, an addition to an existing feature, or a change to behaviour people rely on today? A change needs a statement of what must be preserved and how existing data or users migrate.
- **Observability**: what gets logged or measured, and whether it can answer the "how would we know it worked" question from step 2
- **Rollout and lifecycle**: who gets it first, how it is switched off, what is reversible, how it will be versioned or retired
- **Scope edges**: what is explicitly out, and what is deferred to a later version
- **Done**: how a person would check by hand that it works, and with which real inputs

For the MCP server, beyond the journey gaps, the map would include: which tools exist and what each returns; whether anonymous callers are allowed; OAuth or API keys, and whether the site's existing auth is reused; whether existing permission rules apply through the server; per-user rate limits and their window; session lifetime; transport and hosting; usage logging; and whether to build on an existing SDK.

### 5. Triage

Sort each decision into one of three bins:

- **Settled**: the request, the docs or the code already answer it. Record the answer and where it came from.
- **Default**: there is a conventional answer, being wrong is cheap to fix, and the user is unlikely to care. Choose it and record it as an assumption.
- **Ask**: different answers lead to different builds or a different experience for the end user, and it is expensive to reverse, or a product judgment only the user can make, or a place where the user's stated goals pull in two directions.

Only the third bin becomes questions. Asking about everything wastes the user's attention and buries the decisions that matter; asking about nothing is how the agent ends up guessing. Before the first question, show the user the map in brief: what you plan to ask about and what you plan to assume. A default they never heard is one they couldn't reject. They can move items between bins, and often the list alone surfaces something they hadn't considered.

### 6. Interview

**Keep a working file.** From the first answer onward, keep the draft in a file wherever the spec will live: users and benefit, the journey, the decision map with each item's bin and status, and every answer as the user gave it. Update it after each answer. Interviews get interrupted, move between devices, or continue days later in ticket comments; a new session must be able to resume from the file alone, without re-asking anything.

**Pacing.** In a live conversation, ask one question at a time, upstream decisions first, since an early answer often settles or removes later ones (whether anonymous access exists changes every auth question after it). When the exchange is slow or asynchronous (ticket comments, chat on a phone), send a round of up to four questions that don't depend on each other, so one reply moves several decisions. Keep the product judgments with real tradeoffs as single questions either way. If a multiple-choice question tool is available, use it for decisions with nameable options; otherwise ask in plain text.

Each decision question carries:

- the decision, in one sentence
- what it changes, for the end user or in the build, so the user can see why it is worth their time
- two to four concrete options with the tradeoff of each
- your recommendation and the reason for it

Frame journey questions from the end user's side: not "what status code on rate limit" but "when a reader hits the daily cap mid-conversation, what should they be told and what can they do next". Build each question on their last answer or on something you found, so it helps them think through a consequence they may have missed.

During the interview:

- Push back when an answer conflicts with an earlier one, with the stated benefit, or with what the code shows. Name both sides and ask which gives. Agreeing with everything is not the job.
- A conflict the user doesn't resolve stays visible as a tension and goes into Open questions. Never smooth one over in the write-up.
- Notice assumptions inside answers. "They'll just log in" assumes these end users have accounts; check it against step 2.
- Record only what the user said as theirs. An option you offered that they didn't pick, or a detail you filled in, is yours and goes under Assumptions.
- When the user considers an alternative and rejects it, record it with the reason. It stops the agent from drifting back to it later.
- Accept "you decide". Record your choice as an assumption and move on.
- When an answer opens a new decision or changes the journey, update the path and triage the new item like the rest.
- Track corrections exactly. If the user revises an earlier answer, the earlier version is dead; don't let it resurface in a recap or the spec.
- If a question can't be settled by talking (will the assistant pick the right tool, does the flow feel right), say so and suggest a quick throwaway prototype to find out, instead of forcing a guess into the spec.

Stop when the remaining unknowns would not change what gets built or what the end user experiences. The interview has no minimum length: a small change may need two questions, a new subsystem twenty.

### 7. Read back and confirm

Before writing the spec, play the whole picture back in your own words, short enough to read in a minute: who it is for and why, the path they take, what was decided, what remains in tension or open, and the calls you made yourself. Ask what is wrong or missing and get an explicit yes. Approval of the idea earlier in the conversation is not approval of this summary; people agree to what they were shown.

### 8. Write the spec

Write for a reader who was not in the conversation and cannot ask about it: a coding agent starting cold, or a reviewer next month. Describe what must be true and why. Leave the how, the file-by-file plan and the task order to the agent, unless a specific approach is a constraint the user set (reuse the existing search API, use an off-the-shelf library); those go under Constraints.

Scale the document to the work. Drop sections with nothing in them.

```markdown
# <Title>

## Summary
Two or three sentences: what is being built, for whom, and why.

## Users and benefit
Each kind of end user, what they do today, what gets better, why now, and how we will know it worked.

## User journey
Per kind of end user: the ideal path as numbered steps (J1, J2, ...). For each step, what they do, what they see or receive, which surface it happens on, and whether we control that surface.

### Fall-off points
F1, F2, ... For each: where in the path, what goes wrong, and the handling (prevented, recovered and how, or accepted and why).

## Context
What exists today that this builds on, grounded in the code where it was read; whether this adds to or changes existing behaviour; where the request came from.

## Goals
## Non-goals
What this deliberately does not do, including things deferred to a later version.
## Anti-goals
What would make this a failure even if it works as specified, and what must never happen.

## Decisions
D1, D2, ... Each: the decision, the choice made, the reason in one line, and any alternative the user rejected with why.

## Behavior
The functional spec: each operation, screen or interface with its inputs, outputs and errors; the rules that apply; the edge cases and what happens in each. Give at least one concrete example per operation: a real input and the exact output expected.

## Constraints
What the implementation must respect: things to reuse, things not to change, required libraries, conventions.

## Left to the builder
What the agent is free to decide. Listing it tells the agent that silence elsewhere is an omission to flag, not freedom to invent.

## Acceptance criteria
Checkable statements, each naming the journey step, fall-off point or decision it proves (J3, F2, D5). Include one that walks the ideal path end to end, and one per fall-off point with recovery handling.

## Manual test
Exact steps a person can follow to see it working, and what they should see at each. Usually the ideal path, with real inputs.

## Assumptions
Defaults chosen without the user. The agent proceeds on them; the user can overrule any.

## Verify in code
Facts nobody confirmed. For each: what to check, and what to do in either case.

## Open questions
Anything unresolved that blocks the build, including tensions the user has not resolved. Ideally empty.
```

Keep the journey in the spec even when the build has no UI. It tells the agent what the end user is doing on either side of the code it writes, which is what lets it choose sensible error messages, response shapes and defaults in places the spec didn't reach.

Keep decisions, assumptions and unverified facts in their separate sections. The agent treats them differently: a decision is fixed, an assumption is a default it may flag, an unverified fact must be checked before building on it.

### 9. Check it with a fresh reader

You wrote the spec with the whole conversation in your head, so you will read past its holes. A reader without that context won't.

If a subagent tool is available, give a fresh subagent only the spec, with this brief: you are an engineer asked to plan this build and you cannot talk to the author; report only the questions you would still need answered, where you would have to guess and a wrong guess would matter, ranked by importance; skip anything the spec leaves to the builder and anything you could reasonably decide yourself. Without a subagent tool, reread the spec as that engineer yourself.

Sort what comes back into three piles:

- **Already answered** by the conversation or the code: put the answer in the spec.
- **Minor**: a sensible builder could settle it without changing what gets built. Settle it and record it under Assumptions.
- **The user's**: only they can answer, and the answer changes the build.

Bring the third pile to the user in one message, most important first, and update the spec with their answers. One round is enough; the check is there to catch holes, not to restart the interview. Then confirm that every journey step and fall-off point has behaviour specified for it, and that an agent could tell unaided whether each acceptance criterion passed.

## Delivery

Give the user the spec as a markdown file, or as the body of the ticket if they work from a tracker and say so. Don't post to a tracker or hand the spec to an agent without their go-ahead. Close with the short list of assumptions you made on their behalf, since those are the lines most worth a second look.
