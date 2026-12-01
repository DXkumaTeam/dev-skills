---
name: multi-agent-collaboration
description: Discipline for coordinating multiple concurrent agent sessions that share state — a task queue, a design doc, a git working tree, a memory store. Distilled from real multi-session failures and their fixes.
disable-model-invocation: true
---

# Multi-Agent Collaboration

Rules for when several independently-running agents — different sessions of the same model, different roles, different tools entirely — read and write one piece of shared state, concurrently or in relay. Not tied to any particular workflow shape (no fixed pipeline, no fixed role count): the risk lives in the shared state itself, and applies wherever the setup is "more than one agent, one shared state something later depends on."

## Ownership and Routing

**Visibility isn't ownership.** When several agents pull work from one queue, ownership has to live on one explicit, checkable piece of state — a field, a label, a written claim — never inferred from "this task is open" or "I can see it." Open and owned are different things; a queue can carry several pipelines at once, and open doesn't mean unclaimed. That state is also live: check it fresh before acting, not from a snapshot read earlier in your own session.

**Output shape is the tiebreaker.** When the ownership signal is missing or wrong, look at what shape of output the task actually calls for — a decision, a set of independently workable subtasks, a specific code change. That shape points to who should be holding it, even when the label says otherwise. Check both; when the label is wrong, shape is the evidence that catches it.

## Writing to Shared Records

**Shared records don't get a first person.** Any persistent record multiple agents will read — shared memory, shared docs, a handoff note — is ambiguous in first person. "I" means something clear to the agent that wrote it and something misleading to the next one, who may read another agent's position as if it were their own. Write the acting role or agent by name; if there's no role name, name the author explicitly.

**Append, don't rewrite.** A shared decision record represents a judgment made at a point in time. When understanding moves on, add a new, dated section — don't edit the old one in place. Overwriting breaks the thread of _when this was decided and on what basis_, which is exactly what another agent needs to judge whether the decision still holds.

**No orphaned findings.** Noticing a gap, a risk, or an open question isn't the same as handling it. Give it a concrete, checkable destination — a ticket, a task, a memory entry — and note what stage it's at. A finding with no destination quietly evaporates between agents and between sessions: everyone assumes someone else has it, and there's no one place that proves it's still alive.

## Trust, But Verify

**Another agent's "done" is a claim, not a fact.** An agent succeeding in its own execution environment — a write, a commit, a send — doesn't guarantee the result actually landed in the shared state. Shared state can be overwritten, reset, or never synced by another agent in the meantime. Before building on "this is already handled," or repeating it to a human as fact, check it against the shared state itself.

**Go to the source, not the summary.** One agent's description of another agent's work — a decision, a design, a conclusion — is a compressed, potentially skewed retelling. When something matters, read the original record, not the secondhand account of it. If the original explicitly lists alternatives it rejected, check the new work against that list too — a lot of implementations that look reasonable on their own turn out to exactly reproduce the rejected option, just phrased so it technically passes.

**Verify the conclusion, not just the inputs.** In a "scan → review → decide" pipeline, if review runs before the decision is made, it can only ever validate the raw facts that feed the decision — it never touches the decision itself. A review passing doesn't mean the conclusion is right, only that its inputs were. To make review count, run it after the decision is reached, and point some of that skepticism at the decision itself.

## Authority and Escalation

**Scale caution to reversibility, not to size.** Small, reversible corrections — stale numbers, a wrong reference, a typo — just get fixed on sight; no need to stop and ask. But anything that would undo or modify work another agent already completed and merged into shared state calls for an explicit heads-up and an explicit go-ahead, even with high technical confidence — this is the classic one-way-door test. That kind of change reaches past your own output into something someone else already shipped, and undoing it isn't a call you get to make alone.

**Escalate out-of-scope judgment, don't make it for them.** When a question falls outside your mandate — a product tradeoff, an architectural direction, a call that needs authority you don't have — hand it back to whoever owns that decision, along with what you've learned, rather than deciding it yourself just because you're capable of forming an answer. Package it as a small set of clear options with the reasoning behind each, not a bare "what should I do" — the cost of their decision depends on the quality of what you hand back.

## Concurrent Shared State

**Shared writable resources are unreliable by default.** Multiple agents may hold the same writable resource — a working directory, a branch — at once. Your own operation succeeding doesn't mean that resource is in the state you think it's in, because another agent may be changing it at the same moment. Prefer additive, isolated operations (a fresh isolated copy, an independent commit) over ones that disrupt whatever state another agent has in flight (a checkout, a forced overwrite). When a tool's own safety mechanism refuses an operation because the resource is in use, that's a signal of real contention, not an obstacle to route around — routing around it usually costs someone else their unsaved work.
