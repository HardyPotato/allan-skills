---
name: ask-allan
description: Help Allan choose a skill or a short workflow from his engineering skills in Codex. Use when explicitly asked which skill to use or how to combine skills for the work at hand.
disable-model-invocation: true
---

# Ask Allan

Use the request, the current chat, and any project instructions already in context to identify what would move the work forward. Recommend the smallest useful next step. Read the recommended skill’s `SKILL.md` before describing its behavior. Name the skill, explain why it fits this task, and mention a follow-on skill only when it serves a clear purpose. If the work is already clear and routine, say it can proceed directly.

When Allan asks for a recommendation, return the recommendation. When Allan also asks you to do the work, proceed within that request using the chosen skill.

## Shape the work

- **Clarify a decision.** Use `grill-me` when an interview is enough. Use `grill-with-docs` when an interview should also capture durable domain terms or decisions in the project. Use `grilling` directly for an interview without a workflow around it.
- **Test an idea that needs to be experienced.** Use `prototype` for a disposable experiment that answers a specific question. Use `handoff` if the prototype or its findings need to travel to another chat or repo.
- **Find an answer that needs evidence.** Use `research` for a focused investigation against primary sources. Use `to-questionnaire` when someone else has the missing information.
- **Untangle a large effort.** Use `wayfinder` when several unresolved decisions need to be tracked over multiple sessions. Once the decisions are clear, use `to-spec` if a spec would help turn them into a build.
- **Record or split agreed work.** Use `to-spec` to capture a settled plan and `to-tickets` when the work needs separately trackable slices. Reuse an existing spec or tracker. If publishing is requested and the destination is unclear, draft first and resolve the destination before publishing.

## Build, review, and improve

- **Implement a defined change.** Use `implement` for a spec or ticket you can work through directly. Use `tdd` when test-first development suits a specific behavior. Use `implement-spec` when the user wants a whole spec delivered and its tickets can be coordinated on an integration branch.
- **Investigate a difficult failure.** Use `diagnosing-bugs` for a persistent bug, flaky behavior, or a regression whose cause is unclear.
- **Process incoming requests.** Use `triage` for raw issues that need sorting or clarification. Tickets already prepared for implementation can go straight to the implementation step.
- **Review or describe a change.** Use `code-review` for a diff against a known baseline. Use `pr` when writing the pull request body.
- **Improve how the project works.** Use `improve-codebase-architecture` to find worthwhile structural changes and `codebase-design` to reason about interfaces and module boundaries. Use `domain-modeling` when the project’s terminology or a durable domain decision needs attention. Use `retro` when the useful output is an improvement to the working process, guidance, or checks.

## Other situations

- `wait-what` re-explains the current discussion in terms Allan already understands.
- `teach` supports learning a concept or skill over multiple chats.
- `wizard` guides a human through a task that requires human action.
- `writing-for-agents` helps write skills, `AGENTS.md`, and related agent guidance.
- `setup-allan-skills` records or updates repo conventions when Allan asks for that setup.

Keep the current chat when the next step depends on the decisions already discussed. Use the [chat continuity guide](PHASE-BOUNDARIES.md) when the work needs a handoff, a fresh chat, or a concise summary.
