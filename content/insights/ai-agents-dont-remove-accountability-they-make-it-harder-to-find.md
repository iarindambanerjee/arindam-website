---
title: "AI Agents Don't Remove Accountability. They Make It Harder to Find."
date: "2026-11-10"
author: "Arindam Banerjee"
category: "AI Governance"
excerpt: "When an AI agent acts on its own, someone still has to answer for the outcome. Here is how to give that someone a name, a limit and a stop button before the agent starts working."
readingTime: "7 min"
featured: true
image: "/images/insights/ai-agents-accountability/cover.png"
---

Consider a scenario that is already plausible in many finance teams. An AI agent handles supplier invoices. One Tuesday it releases a payment it should have held, because an email from a "vendor" announced new bank details and the agent treated the email as a valid instruction. The money goes out.

By Wednesday there is an incident review, and one question refuses to get a straight answer: who decided to pay?

The model provider says it supplies the model, not the workflow. The team that built the workflow says it followed the specification. The finance leader says nobody asked him to approve this kind of change. The sponsor who approved the rollout says he approved a pilot, not this.

Every answer is reasonable. Together they add up to nobody being accountable. That is the real risk of AI agents, and it has very little to do with the model.

In Episode 11 I argued that guardrails fail when they are designed after the incident. Agents raise the stakes of the same argument, because an agent can cause the incident without anyone clicking anything. [Read Episode 11: AI Guardrails Aren't a Technology Problem. They're a Timing Problem.](https://www.arindam-banerjee.com/insights/ai-guardrails-arent-a-technology-problem-theyre-a-timing-problem)

![AI Agents and Accountability cover](/images/insights/ai-agents-accountability/cover.png)

**AI Agents and Accountability.**

### From Copilot to Agent: What Actually Changes

*Figure 1. The more an AI system acts on its own, the less obvious it is who answers for it.*

![From suggestion to autonomous action](/images/insights/ai-agents-accountability/figure1-autonomy-spectrum.png)

**The autonomy spectrum.**

A copilot suggests, and a human acts. An agent acts, and a human, at best, supervises. That one change moves accountability from obvious to ambiguous.

It helps to think of four levels:

**Suggests.** The system offers an answer. A human decides and does the work.

**Drafts.** The system prepares the work. A human reviews it and sends it.

**Acts with approval.** The system takes the action once a human approves that specific action.

**Acts within limits.** A human sets the limits. The system acts on its own inside them.

Most governance policies were written for the first two levels. Most new deployments are moving towards the last two. Accountability follows the policy, not the deployment, and that is where the gap opens.

So the first question about any agent is not "how accurate is it?" It is "what can it do without asking anyone?"

### The Accountability Gap

*Figure 2. Everyone is involved. No one owns the outcome.*

![The accountability gap](/images/insights/ai-agents-accountability/figure2-accountability-gap.png)

**The accountability gap.**

When an agent causes an incident, four parties usually sit around the table, and each has a defence.

**The model provider** built the model and owns its general behaviour. It does not know your invoices, your vendors or your risk appetite.

**The build team** configured the agent, wrote the instructions and connected the tools. It did what the specification said.

**The business owner** wanted the outcome and signed off on the use case. He did not review every action the agent could take.

**The approver or user** clicked "approve", or was meant to be watching. They approved what they were shown.

Where it lets organisations down: the incident review becomes a hunt for the person who "decided". Nobody did. The outcome came from a chain of reasonable decisions, none of which was the decision to accept this specific risk.

Blame does not fix that. Naming one owner before the agent starts working does.

### One Owner, One Page: The Agent Accountability Card

*Figure 3. A single page that answers who, what, how far and how to stop it.*

![The agent accountability card](/images/insights/ai-agents-accountability/figure3-accountability-card.png)

**The agent accountability card.**

The most useful control I know for this is also the simplest: a one-page card for every agent, completed before it goes live. Here is what one looks like for the invoice agent in the opening scenario.

- **Agent:** Supplier invoice processor
- **Accountable owner:** Head of Accounts Payable (one named person, not a team)
- **Purpose:** Match invoices to purchase orders and queue payments
- **Can read:** Invoices, purchase orders, the vendor master record
- **Can change:** The payment queue only. It cannot edit vendor bank details.
- **Spend limit:** A fixed amount per invoice. Above it, a human approves.
- **Must escalate when:** Bank details differ from the vendor master, the amount is above the limit, or confidence is low
- **Stop button held by:** Head of Accounts Payable, with the Finance Controller as backup
- **Audit trail:** Every action logged with the reason and the source
- **Reviewed:** Every quarter, and after any incident

Run the same card against the opening scenario and the incident changes shape. The bank-detail change is an escalation trigger, so the payment never leaves the queue without a human looking at it.

The test is blunt. If you cannot fill in the "accountable owner" line with one name, the agent is not ready.

Where it earns its keep: the "can read" and "can change" lines force the permissions conversation. Teams often discover that the agent quietly inherited broad access from whoever set it up.

Where it lets organisations down: the card is written once, filed, and never opened again. A card that is not reviewed is a document, not a control.

### Earn Autonomy in Tiers

*Figure 4. Autonomy is promoted, not assumed.*

![Earning autonomy in tiers](/images/insights/ai-agents-accountability/figure4-autonomy-tiers.png)

**Earning autonomy in tiers.**

The most common mistake is starting an agent at the top of the spectrum because it performed well in a demo. A better approach is to let it earn each step.

**Tier 1, Observe.** The agent proposes actions. A human carries them out.

**Tier 2, Draft.** The agent prepares the work. A human submits it.

**Tier 3, Act with approval.** The agent acts after a human approves each action.

**Tier 4, Act within limits.** The agent acts alone inside the limits on its card. Humans audit samples and handle exceptions.

Promotion needs evidence: a track record at the current tier, an error rate measured on real work, a stop procedure that has actually been tested, and a sign-off from the named owner. Demotion needs only one thing, an incident.

Watch Tier 3 closely. When approvals arrive in volume, people click through them. A Tier 3 agent whose approvals are rubber-stamped is a Tier 4 agent with none of the Tier 4 controls. This is the same production-volume trap I described for human checkpoints in Episode 11.

### Before the Agent Gets the Keys

*Figure 5. A pre-deployment checklist, not a post-incident one.*

![Before the agent gets the keys](/images/insights/ai-agents-accountability/figure5-checklist.png)

**Before the agent gets the keys.**

Before an agent goes live, its sponsor should be able to answer five questions with confidence:

- Can I name the one person accountable for what this agent does?
- Do I know exactly what it can read, change and spend?
- Which actions always need a human, and has that been tested at real volume?
- Who can stop it right now, and have they practised?
- Can we reconstruct every action it took, and why?

If any answer is "not sure", the agent is not ready, however well it performed in the pilot.

### Final Thought

Agents make organisations faster. They do not make them less responsible.

The organisations that benefit most will not be the ones with the most capable agents. They will be the ones that decided, before the agent started acting, who answers for it: a person with a name, a limit, and a stop button.

If you missed the previous episode, it covers why the guardrails around these agents have to be built before deployment: [AI Guardrails Aren't a Technology Problem. They're a Timing Problem.](https://www.arindam-banerjee.com/insights/ai-guardrails-arent-a-technology-problem-theyre-a-timing-problem)

If one of your AI agents took an action today that you did not expect, would you know whose name goes on the incident report?

### About the Author

Arindam Banerjee is a technology executive with more than 21 years of experience leading enterprise technology transformation, AI strategy, digital transformation, and large-scale delivery across global organisations.

If you're deciding how much autonomy your AI agents should have, I'd be glad to connect and exchange ideas.
