---
title: "Agents vs. Workflows Is the Wrong Question"
summary: "The label on the system tells you almost nothing. What matters is two dials, set step by step: how much the model decides, and who checks the result before it lands."
date: 2026-12-09
tags: [agents, workflows, review, production]
status: published
---

## The argument everyone is having

2026 was supposed to be the year of the agent. By December, a popular counter-claim says it was really [the year of AI workflows](https://dev.to/artificialintelligenceee/6-surprising-ai-trends-you-cannot-ignore-in-2026-11em), with humans keeping the validation and the judgment.

The numbers give that camp plenty to work with. A [Sinch survey](https://agtechdata.uga.edu/three-in-four-large-enterprises-have-rolled-back-ai-agents/) found that 74% of enterprises have rolled back or shut down a customer-facing AI agent after deploying it. Back in June 2025, [Gartner predicted](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) that more than 40% of agentic AI projects would be cancelled by the end of 2027.

So the advice hardens into a rule: build workflows, not agents. I think that rule answers the wrong question. Both camps are describing the same systems from different ends, and the label you pick tells you almost nothing about whether the thing will hold up in production.

## Every real system is both

Look inside any production system and the labels blur. A "workflow" with one LLM step that routes a ticket has handed a decision to the model. An "agent" with scoped tools, a step budget and an approval gate is mostly script.

The usual definition says the difference is who decides the next step: your code or the model. Fine. But that is a property of a step, not of a system. Most systems have dozens of steps, and the honest answer changes from one to the next.

I've circled this before. In [Why AI Needs a Procedure Not Just an Answer](/ideas/why-ai-needs-a-procedure-not-just/) I argued that a procedure should be engineered, not generated as text. That sounds like a vote for workflows. It isn't. The model still does real work there. It just does it against a structure someone can audit.

## Two dials, not one switch

Drop the binary and two separate questions appear.

- **Discretion.** How much of the next step does the model decide? At one end, code picks the path and the model fills in a field. At the other, the model picks the sub-steps, the tools and the stopping point.
- **Review.** What gets checked before effects land, and by whom? Nothing, an automated check, a second model, or a person.

The dials move independently. High discretion with heavy review is a research assistant whose draft you read before it goes out. Low discretion with no review is a cron job with an LLM in it, and that can still ruin your afternoon.

Set them per step, not per system. Two things decide the setting: can the action be undone, and how far does the damage spread if it is wrong?

Both dials have shown up here already. In [The Anchor Model](/ideas/the-anchor-model/), Guardians check results against human-owned Anchors, and Orchestrators decide when people step in. That is the review dial with a job title. [The Case for Quorum Signaling](/ideas/when-ai-agents-need-to-know-when/) is about the other one: letting agents' signals cross a threshold to decide what happens next, instead of a fixed flowchart. That is discretion moved from one model to the group.

## Review is the dial that predicts failure

VentureBeat's [September survey](https://venturebeat.com/vb-pulse-agentic-reliability-and-evals-report-september-2026) split enterprises that deploy autonomous agents by one question: may an agent push changes with no human review? Among those that said yes, 80% reported a customer-facing failure after the AI had passed its tests. Among those that require review, 36% did.

The caveats matter. The two groups were 40 and 36 respondents. The report says it cannot show that skipping review caused the failures. And a month earlier the same split showed no real difference: 76% against 75%.

So it is a signal, not a law. But the split that showed up was about review, not about architecture. The same survey found that 52% of teams that test before release saw AI pass the test and then fail customers. A pre-release eval is not the review dial. Something has to check the work where it lands.

## A rollback is the system working

Back to that 74%. The same Sinch survey, of 2,527 senior decision-makers in 10 countries, found the rollback rate climbs to 81% among enterprises with the most mature governance.

Read as agent failure, that is backwards: the best-governed companies do worst. Sinch's chief product officer, [Daniel Morris](https://agtechdata.uga.edu/three-in-four-large-enterprises-have-rolled-back-ai-agents/), reads it the other way. Those firms catch problems earlier, and their rollbacks show monitoring and control rather than weak performance. That is a vendor explaining its own survey, so discount accordingly. I still think he is right.

A rollback is the review dial doing its job after the fact. It is the same idea as drift in [The Anchor Model](/ideas/the-anchor-model/): a divergence is not automatically a failure. It may be a mistake, a one-time exception, or a sign the rule needs updating. The real failure is the divergence nobody notices.

## One system, step by step

Take automated remediation: something breaks, and software fixes it. Here is how I would set the dials, one step at a time.

| Step | Discretion | Review | Why |
| --- | --- | --- | --- |
| Detect the issue | None: rules and thresholds | Automated | Cheap to be wrong, easy to re-run |
| Diagnose the cause | High: the model reads logs and forms hypotheses | Light: a confidence check | A wrong diagnosis has changed nothing yet |
| Propose a fix | High: the model drafts the plan | Automated check against policy | Still only a proposal |
| Apply a reversible fix (restart, scale up, roll back a deploy) | Low: picked from an approved list | Automated verification afterwards | Easy to undo, small spread |
| Apply an irreversible fix (delete data, change customer records) | Low: picked from an approved list | Human sign-off before | Cannot be undone |
| Verify and close | Medium: the model judges whether it worked | Automated, sampled by people | Catches the fix that did not fix |

Is that an agent or a workflow? Yes. The diagnosis step is as agentic as anything on the market. The apply step is a script with a gate. Nobody building it gains anything from arguing over the label.

The pattern is the useful part. Discretion is highest where nothing has been touched yet. Review is heaviest where the action cannot be undone.

## The question to ask instead

"Should we build an agent?" is a question about a label. Ask three questions per step instead.

1. Who decides what happens here: code or the model?
2. Who checks the result before it lands?
3. Can we undo it, and how far does it spread if we can't?

The answers should change over time. Start with tight discretion and widen it as the checks hold. Loosen review where rollbacks are cheap and keep it where they are not.

A while back I wrote that [everyone is standardizing how agents get in the door](/ideas/everyone-is-building-the-doors-nobody-is-building-the-kitchen/) and nobody is standardizing how they work together. The protocols cover the pantry, the ticket rail and the front door. They say little about the call-outs in the kitchen while the food is being cooked.

The agents-versus-workflows argument is the same mistake at a smaller scale. It is a fight over the sign on the door. "Agent" or "workflow" tells a buyer what to expect and tells a builder almost nothing. Two systems with the same label can have opposite dial settings, and two with different labels can be step-for-step identical.

So the work is inside. Write down each step. Set its discretion and its review. Note which ones you can undo. Then revisit the settings when the evidence changes: a step that keeps passing review has earned more room, and a step that produced a rollback has earned a closer look.

That is less exciting than declaring the year of anything. It is also the part that decides whether the thing survives contact with production. I'm just trying to keep up, but I'm fairly sure the dials will outlast the labels.

## Sources

- [VB Pulse Agentic Reliability and Evals Report](https://venturebeat.com/vb-pulse-agentic-reliability-and-evals-report-september-2026) (VentureBeat, September 2026; 103 qualified responses, self-selected sample)
- [Three in four large enterprises have rolled back AI agents](https://agtechdata.uga.edu/three-in-four-large-enterprises-have-rolled-back-ai-agents/) (coverage of the Sinch survey)
- [Gartner Predicts Over 40% of Agentic AI Projects Will Be Canceled by End of 2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) (Gartner, June 2025)
- [6 Surprising AI Trends You Cannot Ignore in 2026](https://dev.to/artificialintelligenceee/6-surprising-ai-trends-you-cannot-ignore-in-2026-11em) (DEV Community)
