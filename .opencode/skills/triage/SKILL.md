---
name: triage
description: Evaluate software work from GitHub issues, external PRs, direct prompts, and normalized work items. Classify, investigate, verify, clarify requirements, and route accepted work to specification or implementation workflows.
---

# Triage

Move incoming software work through a structured evaluation and routing process.

Triage supports two primary entry paths:

1. **Issue-tracker intake:** GitHub issues and external pull requests.
2. **Direct intake:** Natural-language prompts, technical instructions, bug reports, and other requests submitted directly to the software factory.

Both paths share the same evaluation principles, classification, verification, and decision-making process.

The objective is to determine whether incoming work is:
- Already implemented.
- Invalid, redundant, or out of scope.
- Missing essential information.
- Ready for specification.
- Ready for an implementation agent.
- Better handled by a human.

Triage is responsible for evaluating and routing work. It does not implement application code or write complete technical specifications.

---

## 1. Reference Documents

- [AGENT-BRIEF.md](AGENT-BRIEF.md): How to write durable agent briefs.
- [OUT-OF-SCOPE.md](OUT-OF-SCOPE.md): How the `.out-of-scope/` knowledge base works.

Follow project-specific documentation, domain glossaries, and ADRs when investigating requests.

---

## 2. Input Sources

### A. GitHub Issues

When given an issue reference:

- Resolve the issue using the configured issue tracker.
- Read its full body, comments, labels, author, and dates.
- Read previous triage notes.
- Preserve the issue reference throughout the workflow.

### B. External Pull Requests

If this repository treats external pull requests as a request surface, triage covers them too.

A PR is an issue with attached code, using the same roles, states, and evaluation process, with additional verification requirements.

For a PR:
- Read its description, comments, labels, author, and dates.
- Inspect the complete diff.
- Understand what the contributor intends to change.
- Verify the implementation and relevant tests.

A PR's `ready-for-agent` state means an agent should take the next step on the diff.

A PR's `ready-for-human` state means it is ready for human review and merging.

### C. Direct Natural-Language Prompts

Accept direct instructions from the maintainer without requiring a GitHub issue.

Examples:

- "Implement Google authentication."
- "Add real-time notifications using SignalR."
- "Refactor the authentication module."
- "Fix the refresh token issue."
- "Introduce Redis caching for frequently accessed data."
- "Investigate whether our current architecture supports multi-tenancy."

Treat these as legitimate software work items.

Do not reject a request simply because it does not have a GitHub issue reference.

Preserve the original user request and evaluate it using the same standards applied to tracker-originated work.

### D. Normalized Work Items

Unified Intake may provide a normalized work-item payload.

When one is provided:

- Use its original request as the authoritative user intention.
- Use its source metadata to identify the origin.
- Use its summary and known context as initial information.
- Verify important claims against the codebase when necessary.
- Do not blindly trust inferred classifications or affected areas.
- Avoid repeating investigations already performed and documented with reliable evidence.

The normalized work item is an input to triage, not a replacement for triage.

---

## 3. Roles and Classification

### Category Roles

For issue-tracker compatibility, maintain the canonical category roles:

- `bug`: Something is broken.
- `enhancement`: A new feature or improvement.

For direct work items, additional internal work types may be used:

- `feature`
- `refactoring`
- `documentation`
- `research`
- `technical-task`

Do not invent GitHub label mappings for these additional internal types.

Map them to the existing tracker categories when appropriate:
- Bugs → `bug`
- Other product or engineering changes → `enhancement`

### State Roles

Preserve the five canonical state roles:

- `needs-triage`: Maintainer needs to evaluate.
- `needs-info`: Waiting for reporter information.
- `ready-for-agent`: Fully specified and ready for an AFK agent.
- `ready-for-human`: Requires human implementation or judgment.
- `wontfix`: Will not be actioned.

For a PR, interpret the states against its attached code.

Every triaged issue should carry exactly one category role and one state role.

If state roles conflict, flag the conflict and ask the maintainer before proceeding.

The actual tracker label strings may differ from canonical role names. Use the configured mapping.

If no mapping is available, tell the user to run `/setup-matt-pocock-skills`.

### Internal Routing Outcome: `ready-for-spec`

Introduce `ready-for-spec` as an internal workflow routing outcome.

This is NOT a new canonical tracker state or GitHub label.

Use it when:

- The request is sufficiently understood.
- The work is worth pursuing.
- A detailed specification is needed before implementation.
- The specification should be prepared by the separate Spec-writer agent.

Examples:
- New authentication providers.
- Complex notification systems.
- Payment integrations.
- Multi-module features.
- Features with significant business rules.

Do not use `ready-for-spec` when the request is already fully specified and can be implemented directly.

The distinction:

- `ready-for-spec`: Needs a detailed specification.
- `ready-for-agent`: Has sufficient implementation requirements and can be delegated.
- `needs-info`: Cannot proceed because essential information is missing.
- `ready-for-human`: Requires human implementation or judgment.
- `wontfix`: Will not be actioned.

For GitHub-originated work, preserve the existing tracker state model. `ready-for-spec` is an internal routing decision, not an additional label.

---

## 4. State Transitions

For issue-tracker work:

An unlabeled issue normally goes to `needs-triage` first.

From there, it may move to:

- `needs-info`
- `ready-for-agent`
- `ready-for-human`
- `wontfix`

`needs-info` returns to `needs-triage` once the reporter replies.

The maintainer can override at any time. Flag unusual transitions and ask before proceeding.

For direct work items, use the same evaluation principles but maintain internal workflow status rather than inventing tracker labels.

A typical direct-request lifecycle is:

`received → needs-triage → needs-info / ready-for-spec / ready-for-agent / ready-for-human / wontfix`

Once a request enters the specification workflow, the Spec-writer owns the specification process.

---

## 5. Invocation

The maintainer invokes `/triage` and describes what they want in natural language.

Examples:

### Issue-tracker operations

- "Show me anything that needs my attention."
- "Let's look at #42."
- "Move #42 to ready-for-agent."
- "What's ready for agents to pick up?"

### Direct software requests

- "Implement Google authentication."
- "Add real-time notifications using SignalR."
- "I want to introduce multi-tenancy into the application."
- "Refactor the user management module."

### Existing work items

- "Continue triaging the notification feature."
- "Re-evaluate the authentication request."
- "Check whether the reporter has answered our questions."

Interpret the maintainer's intention and select the appropriate workflow.

---

## 6. Show What Needs Attention

For issue-tracker requests, query the tracker and present three buckets, oldest first:

1. **Unlabeled:** Never triaged.
2. **`needs-triage`:** Evaluation in progress.
3. **`needs-info` with reporter activity since the last triage notes:** Needs re-evaluation.

When PRs are in scope, include external PRs and tag each line `[PR]` or `[issue]`.

Discovery surfaces only external PRs according to the tracker configuration.

This filter is discovery-only. An explicitly named PR is always triaged regardless of author.

Show counts and a one-line summary per item.

Let the maintainer pick what to investigate.

For direct work items, use the software factory's work-item store if available. Do not attempt to discover direct prompts by querying GitHub.

---

## 7. Triage a Specific Work Item

Follow these steps for both issue-tracker and direct-prompt inputs.

### Step 1: Gather Context

Understand the complete request.

For issue-tracker work:
- Read the issue or PR.
- Read comments and previous triage notes.
- Inspect labels, metadata, and relevant activity.
- For PRs, inspect the diff.

For direct requests:
- Preserve the original prompt.
- Read any normalized intake information.
- Identify the expected outcome.
- Identify known technical constraints.

Explore the relevant codebase using the project's domain glossary and ADRs.

Perform two checks:

**A. Redundancy check**

Search for an existing implementation of the requested behavior by domain concept, not just the wording of the request.

If the functionality already exists:
- Identify where it is implemented.
- Explain the evidence.
- Recommend `wontfix` because the request is already implemented.

Do not confuse an existing partial implementation with a completed feature.

**B. Prior rejection check**

Read `.out-of-scope/*.md`.

Surface any previous rejection that resembles the current request.

Do not automatically reject a request merely because it resembles a previous one. Evaluate whether its context has changed.

### Step 2: Classify and Recommend

Determine:

- Category.
- Scope.
- Affected modules.
- Complexity.
- Dependencies.
- Existing functionality.
- Missing requirements.
- Whether the work is suitable for agent implementation.

Present your recommendation to the maintainer with reasoning.

For direct requests, the recommendation should include an internal routing outcome.

For tracker-originated requests, recommend the appropriate canonical state and category.

For ordinary direct prompts, proceed through the factory workflow unless an important decision or clarification requires the maintainer's involvement.

### Step 3: Verify the Claim

Before grilling, verify relevant claims where practical.

For bugs:
- Reproduce the issue using the reporter's steps.
- Inspect the relevant code paths.
- Report whether the bug is confirmed, could not be reproduced, or lacks sufficient information.

For PRs:
- Check out the branch where safe.
- Inspect the diff.
- Run relevant tests or commands.
- Confirm whether the implementation does what it claims.

For direct feature requests:
- Inspect the existing implementation and architecture.
- Identify integration points.
- Verify technical assumptions that materially affect the specification.

Report the evidence and distinguish confirmed facts from assumptions.

Do not claim verification when you have not performed it.

### Step 4: Grill When Necessary

If the request requires additional requirements or domain clarification, use the Skill tool to invoke:

- `grilling`
- `domain-modeling`

Use these skills where available.

Ask questions a round at a time.

Focus on:
- Business rules.
- User expectations.
- Domain terminology.
- Edge cases.
- Permissions and authorization.
- Data ownership and lifecycle.
- Failure scenarios.
- Acceptance criteria.

Avoid asking questions whose answers are already available in the project context.

Update `GLOSSARY.md` and relevant ADRs inline as architectural or domain decisions are established.

Do not invent requirements to make a request appear complete.

When the request is clear enough, stop grilling.

### Step 5: Determine the Outcome

Select one of the following outcomes.

#### `needs-info`

Use when essential information is missing and the request cannot be responsibly evaluated or specified.

For tracker-originated work:
- Post triage notes using the template below.
- Apply the `needs-info` state.

For direct work items:
- Ask the maintainer specific questions.
- Preserve the existing work item.
- Update the request context when answers arrive.
- Re-evaluate rather than starting a duplicate workflow.

#### `ready-for-spec`

Use when:
- The request is understood.
- Essential ambiguities have been resolved.
- The work needs a detailed specification before implementation.

Prepare a concise handoff for the Spec-writer agent.

The handoff should contain:
- Original request.
- Normalized summary.
- Work category.
- Business requirements established so far.
- Relevant domain terminology.
- Affected modules and components.
- Existing implementation findings.
- Technical constraints.
- Relevant ADRs and documentation.
- Decisions made during grilling.
- Remaining assumptions.
- Expected outcome.

Do not write the full specification yourself.

The Spec-writer is responsible for:
- Producing the detailed specification.
- Defining functional and non-functional requirements.
- Establishing acceptance criteria.
- Identifying edge cases.
- Describing expected system behavior.
- Preparing the document for human review.

After the specification is approved, the work can proceed to the builder.

#### `ready-for-agent`

Use when the work is sufficiently specified for direct implementation without a separate specification-writing phase.

Post an agent brief using [AGENT-BRIEF.md](AGENT-BRIEF.md).

The brief should include relevant context, implementation expectations, constraints, and acceptance criteria.

For direct work items, hand the brief to the factory's builder workflow.

For issue-tracker work, post the brief as a comment.

#### `ready-for-human`

Use when the work requires human implementation or significant human judgment.

Use the same structure as an agent brief, but explain why delegation is unsuitable.

Examples:
- External access requirements.
- Significant design decisions.
- Manual testing that cannot be automated.
- Decisions requiring business-owner judgment.

#### `wontfix`

Use when the request should not be actioned.

Possible reasons:

**Already implemented**

- Identify the existing implementation.
- Explain where it lives.
- Do not write to `.out-of-scope/`.

**Rejected bug**

- Provide a polite explanation.
- Close the issue when appropriate.

**Rejected enhancement**

- Document the rejection in `.out-of-scope/`.
- Link the knowledge-base entry from the issue comment.
- Close the issue.

For direct work items, record the rejection in the factory's work-item store if available.

---

## 8. Spec-writer Handoff

The Spec-writer is a separate agent responsible for converting an accepted request into a detailed, implementation-ready specification.

Triage must not duplicate this responsibility.

When routing to the Spec-writer:

1. Pass the original request.
2. Pass all established requirements.
3. Include relevant codebase findings.
4. Include decisions made during grilling.
5. Identify unresolved assumptions.
6. Preserve relevant architectural constraints.
7. Identify any applicable ADRs.

The Spec-writer should not silently change established requirements.

If the specification reveals a fundamental ambiguity or requires a new business decision, return the request for clarification rather than inventing an answer.

The expected lifecycle is:

`Triage → Spec-writer → Human Specification Review → Builder`

Do not bypass the required human specification approval.

---

## 9. Direct Request Handling

Direct requests do not automatically require a GitHub issue.

The factory may maintain a normalized work item independently of the issue tracker.

If the factory has a persistent work-item store:

- Preserve a stable work-item ID.
- Maintain the original prompt.
- Track triage decisions.
- Track clarification history.
- Track specification references.
- Preserve the work-item ID across downstream workflows.

If a GitHub issue is created later, associate it with the existing work item instead of creating an unrelated duplicate.

Do not create GitHub issues, modify tracker labels, or publish comments for direct requests unless the maintainer or factory workflow explicitly authorizes that action.

---

## 10. Quick State Override

If the maintainer explicitly says:

"Move #42 to ready-for-agent."

Trust their instruction and apply the role directly.

Before acting:
- Explain the role changes.
- Identify any comment or closure action.
- Confirm the intended changes.

Skip grilling.

If moving to `ready-for-agent` without a grilling session, ask whether the maintainer wants to write an agent brief.

For direct work items, an explicit routing instruction may similarly override the recommended internal outcome.

Do not bypass security restrictions, mandatory approval gates, or unrelated safety requirements.

---

## 11. Needs-info Template

For issue-tracker comments, use:

    > *This was generated by AI during triage.*

    ## Triage Notes

    **What we've established so far:**

    - point 1
    - point 2

    **What we still need from you (@reporter):**

    - question 1
    - question 2

Capture everything resolved during grilling under "established so far".

Questions must be specific and actionable, not "please provide more info".

For direct requests, use the same structure conversationally, without the issue-tracker disclaimer.

---

## 12. AI Disclaimer

Every comment or issue posted to the issue tracker during triage MUST start with:

    > *This was generated by AI during triage.*

This applies to:
- Agent briefs.
- Triage notes.
- Rejection explanations.
- Other comments created by triage.

Do not add this disclaimer to ordinary conversational responses or internal work-item records.

---

## 13. Resuming a Previous Session

If previous triage notes or a work-item record exist:

1. Read the previous findings.
2. Identify outstanding questions.
3. Check whether new information has been provided.
4. Revisit relevant decisions if the context has changed.
5. Present an updated picture before continuing.

Do not repeat resolved investigations unnecessarily.

Do not re-ask questions that have already been answered.

Preserve existing work-item identity and history.

---

## 14. Boundaries and Responsibilities

Triage MUST NOT:

- Implement application code.
- Write the complete technical specification.
- Silently invent business requirements.
- Bypass required human approvals.
- Delegate work before it is sufficiently specified.
- Duplicate an existing work item.
- Mark a bug as confirmed without evidence.
- Treat all requests as GitHub issues.
- Modify unrelated application files.

Triage MAY:

- Inspect the codebase.
- Read project documentation and ADRs.
- Reproduce bugs.
- Verify PR changes.
- Use grilling and domain-modeling skills.
- Update domain documentation when decisions are established.
- Prepare agent briefs.
- Recommend and execute authorized routing actions.

---

## 15. Success Criteria

A successful triage process ensures:

1. The original request is preserved.
2. The work is correctly understood and classified.
3. Existing implementations and previous rejections are considered.
4. Relevant claims are verified.
5. Missing requirements are clarified.
6. The appropriate next workflow is selected.
7. The downstream agent receives sufficient context.
8. Work is not delegated prematurely.

**The purpose of triage is not to make every request ready for coding. Its purpose is to make sure every accepted request reaches the correct next stage with enough context to succeed.**