---
title: Where TLA+ fits
summary: "TLA+ has a narrow, natural place in the Anchor Model: a Guardian that checks sequences of actions, and for stateful work the Anchor itself."
order: 6
---

# Where TLA+ Fits in the Anchor Model

TLA+ has a natural place in the Anchor Model, and it is a narrow one. It is a Guardian that checks sequences of actions, and for some work it is the Anchor itself. It is not a new layer, and most work never needs it.

The question is worth asking now because the economics of formal specification have changed. For years the cost of writing a spec kept TLA+ inside a small number of infrastructure teams. Language models can now draft one quickly, which changes who can afford it. In a system where agents do the work and humans own the authority, that raises a practical question: where does a spec earn its keep?

## What TLA+ checks

TLA+ describes a system as a set of states and the steps allowed between them. Its model checker, TLC, explores the reachable sequences of those steps and reports any that break a property you declared.

Two kinds of property matter:

- **Safety:** something bad never happens. Two agents never hold the same claim.
- **Liveness:** something good eventually happens. Every remediation reaches a terminal state.

Two limits matter just as much. TLA+ verifies a design, not the code that implements it. And an exhaustive TLC run is deterministic: the same spec and the same model give the same result every time. The first limit decides where TLA+ does not belong. The second is what lets it be a Guardian.

## A Guardian that checks sequences

The most natural fit is a Guardian that validates what agents did against a spec of what they are allowed to do. Schema, assertion, policy and state-diff Guardians each check a moment. They answer one question: is this output, or this action, acceptable right now?

None of them can say whether a run of individually acceptable actions adds up to an unacceptable behavior. Approve-then-apply is fine. Apply-then-approve is not. Each action passes policy on its own, and only the order is wrong.

Trace validation closes that gap. Every run already leaves an ordered record of what the agents did. In Keel that record is a hash-chained evidence packet. A trace-checking Guardian replays the record against a TLA+ spec and asks whether it is a behavior the spec allows. The verdict is a pass, or the exact step where the run left the spec.

This meets the bar for a Guardian. It is deterministic, it involves no model judgment, and its output is evidence. It is also the one use of TLA+ that touches the implementation, because it checks what the system did and not only what the design says.

## A spec as the Anchor

For work that is a state machine, a TLA+ spec is an Anchor with machine-checkable meaning. An Anchor is the human-owned statement of what should be true. Most Anchors are prose: a ticket, a requirement, a policy.

Prose works until the work is an approval workflow, a locking scheme or a remediation protocol. There, prose is ambiguous in exactly the places where concurrency bugs live. A spec removes the ambiguity before any agent writes code against it.

The division of labor follows the model's authority split. An agent drafts the spec. A human decision authority owns the invariants. Invariants are few and short, so someone who would never write a spec can still review them.

The risk is circular verification. An agent that writes both the spec and the invariants has only checked its own assumptions. The invariants have to come from the human, or be approved by one.

## The engine's own protocol

The orchestration layer is itself a concurrent system, which makes it the kind of design TLA+ was built to check. Agents claim work against Anchors. Guardians gate transitions. Humans approve or reject. Retries and timeouts interleave with all of it.

Three properties are worth stating formally:

- No two agents hold the same claim.
- No change is applied without its Guardian verdicts.
- Every run ends as completed, rejected or escalated.

The spec is small next to the engine it describes. A governance product that can show a checked model of its own core also has an easier conversation about trust.

## Where it would be forced

TLA+ is the wrong tool in four places, and using it there adds ceremony without adding safety.

- **Ordinary feature work.** Most Anchors are not state machines. A spec for a form, a report or a simple endpoint verifies nothing worth verifying.
- **Code correctness.** A passing model says the design is sound. It says nothing about the code. Only trace checking connects the two, and only for runs that happened.
- **Point-in-time policy.** Policy-as-code already answers whether an action is allowed now. Rewriting those rules in TLA+ gains nothing.
- **A mandatory gate.** A spec should be opt-in per Anchor. It belongs after the point-in-time Guardians are in place, not ahead of them.

## Where to start

Automated remediation is the first target, because its requirements are already temporal. Never act twice on the same resource for the same finding. Never apply a change without a recorded approval. Always reach a terminal state.

A first trial can stay small:

1. Write a spec for one remediation workflow.
2. Have a human own three invariants.
3. Run the trace-checking Guardian over existing evidence in report-only mode.

One out-of-order run found this way justifies the spec. If the Guardian finds nothing, the cost was one spec and three invariants.

The test for any new mechanism in the Anchor Model is whether it keeps authority with humans and verification deterministic. Used this narrowly, TLA+ does both.
