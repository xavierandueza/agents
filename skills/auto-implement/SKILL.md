---
name: auto-implement
description: Autonomously take an approved request or ticket through spec creation, iterative spec roasting, implementation, and a verified draft PR. Use when the user requests auto-implementation or a fleet ticket is assigned for it.
---

# Auto-implement

Own the request through to a draft PR. Involves planning, implementation, and verification.

Generally any individual tickets/tasks should have their own herdr worktree - so make sure that you're in your own herdr worktree. To manage a larger body of work, use `fleet-implement`.

## 1. Establish scope

Read the request and any ticket, including its description, comments, linked spec, and dependencies. Inspect the repository instructions, current branch, base branch, and existing changes. Most repositories have a `CONTEXT.md`/`GLOSSARY.md`, and potentially a `feature-map` folder that you may refer to.

Resolve technical questions through investigation and your best judgement. Ask the user only when a product decision, scope change, destructive operation, security-sensitive change, or missing authorization cannot be resolved.

If the internal `subagent` tool is unavailable, report the missing package and stop.

**Complete when:** the scope, execution location, dependencies, and approval boundaries are understood.

## 2. Make the spec

Load [`to-spec-with-tech-detail`](../to-spec-with-tech-detail/SKILL.md). Synthesize the supplied context and codebase findings instead of running an interview.

Use the ticket ID, or a short task name when there is no ticket. Keep the working spec at `.agents/<ticket-id-or-name>/spec.md`, including the intended approach, acceptance criteria, test strategy, and out-of-scope work. Reuse an existing spec where it is already sufficient. Keep material assumptions explicit.

During the roast loop, revise this local spec. Publish the agreed version to the existing ticket afterward; do not create a ticket solely to satisfy this workflow.

**Complete when:** the critic can understand the problem, proposed approach, and intended behavior from the spec and original request.

## 3. Roast and revise

Start an internal `subagent` with:

- `subagent_type: "Plan"`;
- an explicit model selected using `AGENTS.md`;
- `inherit_context: false`;
- a prompt containing the original request, ticket context, constraints, repository location, and absolute paths to the spec and [`roast-spec`](../roast-spec/SKILL.md).

Tell the critic to read that skill and spec, investigate the codebase, and return its critique without modifying the implementation. Keep its returned agent ID.

Evaluate the critique, investigate disputed claims, and revise the spec if necessary. Call `subagent` again with the same type and explicit model, `resume` set to that agent ID, and the revisions, decisions, and rationale in its prompt. Continue having a back and forth until both you and the critic agree that the approach is valid and the spec is good to implement. Small disagreements are fine so long as they are not major ones.

If a major disagreement stops making progress, bring the decision and both positions to the user. If the reviewer session is unavailable, start a replacement with the current spec and prior critique/decisions, and disclose the loss of continuity.

**Complete when:** both agents agree to proceed, with no major disagreements remaining.

## 4. Implement

Implement the agreed spec, using internal subagents wherever useful. If the implementer model isn't your own you'll have to spin up a new herdr session to handle the implementation and wait for its completion. It should coordinate shared changes and integration directly through their conversations; no Markdown assignment/result protocol is required.

Use the project's testing conventions and `tdd` where suitable. Run focused checks while implementing and relevant broader tests, typechecking, and linting before publishing.

Keep the spec faithful to the agreed scope. Material design changes go back to the critic; product or scope changes require user approval. Commit only task changes and push the task branch.

**Complete when:** the agreed behavior is implemented and the task commits are pushed, with required checks passing or remaining failures/blockers explicitly reported.

## 5. Verify

Run the verify skill in the repository, or if one doesn't exist the generic [`verify`](../verify/SKILL.md) skill to verify the results and correct any observed issues.

ACs that need running services go through an isolated stack (the repo's isolated-stack skill: `isolated-stack` in the local project(s) or the global one that matches the repos). Lock the stack after the task commits are pushed, and hold it only while you exercise ACs. Before acquiring, check the machine has spare memory for another stack; if it doesn't, wait for a held stack to be released and use that one. A missing environment is something to ask for, not a reason to skip: ask your fleet lead, or the user, for a stack. Mark `NOT VERIFIED` only when an isolated stack itself can't exercise the AC, and say why.

**Complete when:** every AC is `VERIFIED` or `FAILED`, or `NOT VERIFIED` for a reason an isolated stack can't overcome.

## 6. Draft PR

Load [`draft-pr`](../draft-pr/SKILL.md), supplying the ticket ID or task name, agreed spec path, and correct PR base.

Finish with the draft PR URL, check results, spec verification outcome, and remaining blockers. Keep the PR in draft state; merging is outside this workflow.

**Complete when:** the draft PR exists and its current head has passed spec verification. If verification or required checks fail or are blocked, report the draft PR as incomplete rather than claiming the task is finished.
