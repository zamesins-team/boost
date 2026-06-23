---
name: feature-dev
description: Guided end-to-end feature development workflow for Codex. Use when the user asks to build, implement, add, or plan a non-trivial product/code feature and wants a structured process with codebase exploration, clarifying questions, architecture options, implementation, and quality review. Also trigger when the user explicitly mentions feature-dev or asks for the adapted Feature Dev workflow.
---

# Feature Dev

Use this workflow to implement features deliberately. The goal is to understand the existing system before editing, resolve ambiguity before design, choose an architecture before implementation, and review the result before summarizing.

This is a Codex adaptation of Anthropic's Apache-2.0 `feature-dev` workflow. Prefer Codex-native skills and subagents over Claude slash commands.

## Invocation

Treat the user's request as the feature description. If the user supplied only `$feature-dev` or an unclear request, ask for the feature goal before continuing.

Keep the user in the loop at the phase boundaries that require decisions:

- before architecture design, ask clarifying questions and wait for answers when material details are unknown;
- before implementation, ask for explicit approval of the chosen approach;
- after review, ask whether to fix important findings now when the answer is not obvious.

## Phase 1: Discovery

1. Restate the feature request in concrete terms.
2. Identify the user-visible behavior, constraints, and success criteria.
3. If the feature is unclear, ask focused questions about the problem, expected behavior, constraints, and out-of-scope items.
4. Create and maintain a todo list for the phases when the environment supports task planning.

## Phase 2: Codebase Exploration

1. Inspect repository guidance first (`AGENTS.md`, package scripts, test conventions, framework conventions).
2. Search for similar features, entry points, data models, routing, UI patterns, service layers, tests, and existing error handling.
3. Use parallel subagents when the task is broad enough and subagents are available. Ask for focused exploration, for example:
   - similar feature implementation and key files;
   - architecture boundaries and data flow;
   - UI/API/testing patterns relevant to the feature.
4. If custom agents named `feature-code-explorer`, `feature-code-architect`, or `feature-code-reviewer` are available, use them for the matching phase. Otherwise use Codex built-in agents or do the work directly.
5. Read the key files identified by exploration before proposing architecture.
6. Present a concise findings summary with important file references.

## Phase 3: Clarifying Questions

Do not skip this phase for non-trivial work.

1. Compare the feature request with the explored codebase.
2. Identify ambiguities: edge cases, error states, scope boundaries, backwards compatibility, data persistence, permissions, UX details, performance, rollout, and tests.
3. Ask all material questions in one organized list.
4. Wait for answers before designing if the choices affect architecture or behavior.
5. If the user says to choose, state your recommendation and continue only when the risk is low or the user has delegated judgment clearly.

## Phase 4: Architecture Design

1. Propose 2-3 approaches when meaningful:
   - minimal change and maximum reuse;
   - clean architecture and long-term maintainability;
   - pragmatic balance.
2. For each approach, state concrete files/components affected, trade-offs, test strategy, and risk.
3. Recommend one approach with reasoning grounded in the codebase.
4. Ask the user to approve or choose an approach before implementation when the feature is non-trivial.

## Phase 5: Implementation

Start only after the user approves the approach, unless the user explicitly asked for autonomous implementation and the scope is low risk.

1. Implement in small, reviewable steps.
2. Follow existing project conventions over new abstractions.
3. Keep edits scoped to the feature.
4. Add or update tests in proportion to risk.
5. Run the smallest relevant validation commands first, then broader checks if needed.
6. Update the todo list as work progresses.

## Phase 6: Quality Review

1. Review the diff for correctness, regressions, missing tests, security concerns, maintainability, and convention drift.
2. Use parallel review subagents for larger changes when available:
   - correctness and bugs;
   - simplicity and maintainability;
   - project conventions and tests.
3. Report only important findings. Avoid low-confidence nitpicks.
4. Fix high-confidence issues when they are clearly in scope. Ask before making larger follow-up changes.
5. Re-run relevant validation after fixes.

## Phase 7: Summary

Finish with:

- what changed;
- key design decisions;
- files modified;
- validation commands and results;
- remaining risks or follow-ups.

Keep the final response concise and actionable.
