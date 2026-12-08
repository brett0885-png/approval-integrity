# Approval Integrity

A pattern for safer approval of agent-proposed actions.

Agents often ask permission before they act. A bare yes-or-no prompt looks simple, but it can hide several failure modes: a denial gives the proposer nothing to learn from, a request left waiting can be treated as if it were approved, one approval can be stretched to cover a different action, and stray text already sitting in an input field can be mistaken for a deliberate answer. This document describes a stricter shape for approvals. It is a design pattern, not a library and not a product specification.

## Problem

Approval is a safety boundary. If the boundary is vague, the system around it becomes vague too.

Common weaknesses:

- **Binary outcomes only.** Allow and deny are treated as the whole decision, so a proposer cannot tell whether to stop, revise, or ask again with a narrower request.
- **Silent timeout.** A request that waits too long remains emotionally and operationally "pending," even when nobody intends to approve it.
- **Reusable approval.** A yes for one action is treated as a yes for a similar action, a later action, or a new destination.
- **Self-graded risk.** The proposer describes its own request as low risk, and the system accepts that description without an independent check.
- **Stray input.** Text typed ahead, pasted, or queued before a prompt appears is treated as the answer to that prompt.
- **Untested gates.** The approval flow is trusted because it exists, not because anyone has tried to defeat it.

## Principles

### 1. Three outcomes, not two

Every approval decision resolves to one of three outcomes:

- **Allow** — the exact proposed action may proceed.
- **Deny** — the exact proposed action may not proceed.
- **Deny with reason** — the exact proposed action may not proceed, and the reason is returned to the proposer as machine-readable input it can use to revise, narrow, or abandon the request.

A reason belongs to a denial. Attaching a reason to an allow creates ambiguity about whether the action was approved, approved with conditions, or not approved at all.

### 2. Timeout means denied

An approval request carries a deadline. If no deliberate decision arrives before the deadline, the request resolves to denied by timeout. It never drifts into approval, and it cannot be decided after it has expired. The proposer can read the expired-denied outcome from the same record it used to submit the request, so the result is visible without relying on a side conversation.

### 3. Risk is graded twice

Each request can carry a risk grade declared by the proposer. The host also checks the request with its own local rules. The effective grade is the higher of the two:

**effective risk = max(declared risk, checked risk)**

A proposer can raise its own grade. It cannot lower the grade below what the independent check finds. Low effective risk may be eligible for a standing auto-allow policy where the host has one; anything higher takes the deliberate approval path.

### 4. Approval binds to one action and one destination

An approval is issued for a specific request: a defined action, its parameters, and its destination. It does not stretch.

- A yes for action A does not approve action B.
- A yes for one destination does not approve a new destination.
- A general yes never covers a fetch, a send, an upload, or any step that reaches a new external destination; each of those takes its own approval.
- A changed request is a new request. If the action, parameters, destination, or declared risk changes, the earlier decision no longer applies.

### 5. Prompts are input-isolated

The answer to an approval prompt must be a deliberate response made while that prompt is the live question. Text that was typed ahead, pasted in bulk, or queued before the prompt appeared is discarded for decision purposes and can never answer the prompt by accident. A decision is recorded once, against the current state of the request; a late, duplicate, or out-of-state decision is refused.

### 6. A breaker tests the gate

Security-sensitive approval logic is verified by an independent breaker whose assigned job is to defeat it. The breaker is not the builder reviewing its own work. At minimum, the breaker tries:

- Reusing one approval for a different action or destination.
- Deciding the same request twice.
- Approving or denying after the deadline has passed.
- Smuggling a reason onto an allow, or an empty or oversized reason onto a denial.
- Lowering the effective risk by declaring a lower grade than the check finds.
- Stretching a general yes across a fetch or a new destination.
- Slipping a changed request through under an earlier request's identity.

What the breaker finds is fixed and re-tested, or the limitation is written down as a known limit. An approval flow that has never been attacked is a claim, not a control.

## State and outcome shape

A request moves through a small set of states:

1. **Proposed** — the proposer submits a defined action with its destination and, where used, a declared risk grade.
2. **Checked** — the host applies its local check; the effective grade is the higher of declared and checked.
3. **Awaiting decision** — the request is live until its deadline. Only a deliberate decision in this window can allow it.
4. **Resolved** — the request ends in exactly one outcome: allowed, denied, denied with reason, or denied by timeout.
5. **Read back** — the proposer reads the outcome from the request record. A denial with reason includes the reason in a coded, bounded form the proposer can consume without parsing prose.

Decisions are terminal. A resolved request is not reopened; a revised proposal is submitted as a new request with its own check, deadline, and decision.

## Non-goals and limits

- **A wording screen is a tripwire, not enforcement.** Pattern checks that look for risky phrasing can be evaded by rephrasing. They are useful for routing requests to a human decision; they do not prove a request is safe. Real enforcement belongs in the component that carries out the action, which must check the approval against the exact action at the moment of use.
- **Notification depends on the host.** This pattern requires the outcome to be readable by the proposer. Whether the host also pushes a notice is a host property, not a guarantee of the pattern.
- **Approval is not judgment.** The pattern makes decisions explicit, bounded, and open to testing. It does not decide which actions deserve approval; that policy belongs to the operator.
- **No pattern removes the operator.** Input isolation and deadlines reduce accidents. They do not replace a person or policy that can say no and mean it.

## Attribution

This pattern synthesizes ideas seen in public open-source projects — the approval dialog in uniTerm, which returns a reason with a denial and treats timeout as denial, and the agent permission model in vibeOS, which scopes approvals narrowly and isolates approval prompts from stray input — combined with the maintainer's own approval discipline: graded risk, per-action binding, and independent breaker verification. What is borrowed is the shape of the ideas. No code is reproduced from any source.
