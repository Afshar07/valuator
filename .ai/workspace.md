<!-- toolkit:sha256=d1315ee36d30af3edd98b81b3c630ec18d5d4dda6406997b9207445477c36399 -->
# unnamed-harness Workspace

## Purpose

A desktop project-operations assistant for an overloaded VC/finance professional managing many investment and portfolio projects. Reduce cognitive load by organizing project information, documents, tasks, deadlines, and follow-ups, then delegating analysis, preparation, and monitoring to an autonomous AI agent with clear user oversight.

The MVP validates the VC/finance project workflow, not software development. The chosen stack is C#/.NET with Avalonia UI, SQLite for application-owned structured state, and OpenCode behind a generic agent runtime boundary. A broader generic product remains a possible long-term direction, not MVP scope.

Shared context belongs in this root. Project-specific implementation detail belongs in the owning project's local index.

## User-directed changes

- Implement explicit user requests to add, change, replace, or remove features.
  This includes changes to product direction, UI, workflows, integrations,
  architecture, storage, and the technology stack. Do not reject a request just
  because it was outside the original MVP or conflicts with an earlier design
  decision.
- When a request clearly changes a prior decision, follow it, update the affected
  guidance and tests, and preserve behavior outside the requested scope. If the
  user leaves a consequential choice unclear, explain the tradeoff in plain
  language and clarify only that choice; continue with safe, independent work.
- Permission to change the code is not permission to access or disclose real
  project data, connect accounts, send messages, deploy, or perform destructive
  actions. Keep consent and data protections in place unless the requested design
  explicitly addresses them; explain and verify any migration or privacy impact.
- Verify changes with relevant tests and, where possible, the built-in sample
  workspace. Tell the user what to click to verify the result and what remains
  untested.
