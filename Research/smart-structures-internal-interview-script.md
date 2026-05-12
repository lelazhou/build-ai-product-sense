# Smart Structures — Internal Stakeholder Interview Script

**Research objective:** Understand how PS and CS teams help customers create and maintain structures today, what the manual process looks like, where it breaks down, and what risks or opportunities an automated solution would create.

**Decisions this informs:** MVP scope, data quality requirements, trust model, PS team impact, edge cases to design for.

**Target participants:**
- Professional Services consultants who build structures for customers
- CS/CIM team members who field structure-related questions
- Anyone who uses PayFactors + Excel together to help customers with structures

---

## Opening (2 min)

"Thanks for making time. I'm doing discovery on a potential feature that would help customers create and maintain pay structures more automatically. Before we get anywhere near building, I want to deeply understand how this works today — from your perspective on the ground.

I'm not here to pitch anything or validate a decision that's already been made. Your honest take, including the messy parts, is exactly what I need.

Do you mind if I take notes? This stays internal. We have about 30 minutes — does that still work?"

---

## Warm-Up: Context & Background (5 min)

- "Tell me about your role. How long have you been at Payscale?"
- "How often do you work with customers on pay structures specifically — is it a big part of what you do?"
- "Roughly how many customers have you helped with structures over the past year?"

---

## Core Exploration (20 min)

### The current process

- "Walk me through what it looks like when a customer comes to you needing help with pay structures. What happens from start to finish?"
- "What information do you need from them before you can do anything? How do you get it?"
- "Where does PayFactors fit in, and where do you end up using Excel or other tools? Why?"
- "How long does a typical engagement take — from kickoff to a structure the customer actually uses?"

### Where it breaks down

- "What's the hardest part of the process — for you and for the customer?"
- "What's the most common reason a structure project stalls or takes longer than expected?"
- "What data problems do you run into most often? Missing jobs, outdated pricing, incomplete employee data?"
- "Have you ever delivered a structure the customer didn't end up using? What happened?"

### Customer readiness and trust

- "What makes a customer ready to adopt a structure versus not ready?"
- "When customers push back or express doubt about a recommended structure, what's usually behind it?"
- "What does a customer need to see or understand before they feel confident approving a structure?"

### The rules and judgment calls

- "When you're building a structure, what rules or best practices do you apply? Are these documented, or mostly in your head?"
- "What judgment calls come up that aren't straightforward? Give me an example."
- "How do you handle customers with very incomplete or messy data? Do you make assumptions, or push them to clean it first?"

### Refresh and maintenance

- "After a structure is set up, what happens next? Do you stay involved, or hand it off?"
- "How often do customers come back to update or refresh? What triggers that?"
- "What does a refresh engagement look like compared to the initial build?"

### Reactions to automation

- "If customers could generate a draft structure automatically — based on their data and market benchmarks — what parts do you think would work well? What would break?"
- "What would you be worried about if this existed? What could go wrong?"
- "Is there a part of what you do that you think genuinely requires human judgment and shouldn't be automated?"
- "How do you think this would affect your team's work?"

---

## Wrap-Up (3-5 min)

- "Is there anything I didn't ask that you think I should know?"
- "Who else internally should I talk to — anyone who sees this from a different angle?"
- "If we prototype something early, would you be willing to look at it and stress-test it?"

"Thank you — this is exactly the kind of input I need before we make any decisions. Really appreciate your time."

---

## Note-Taking Template

```
Participant: [Name / Role / Years at Payscale]
Date:

Current process: [How they help customers build structures today]
Tools used: [PayFactors, Excel, other]
Typical timeline: [How long a structure engagement takes]
Biggest friction: [Where the process breaks down most often]
Data problems: [Most common data quality issues]
Rules applied: [Key rules or best practices they use — documented vs. tribal knowledge]
Trust signals: [What customers need to see before they approve a structure]
Automation concerns: [What they'd worry about if the process were automated]
Parts requiring human judgment: [What they believe can't or shouldn't be automated]
Refresh patterns: [How often and why customers refresh]
Referrals: [Who else to talk to]
Surprise finding: [Something unexpected]
Quotes worth capturing: []
```

---

## Probing Techniques

- **"Tell me more about that"** — opens up any topic
- **"Can you walk me through a specific example?"** — moves from generalities to real cases
- **"What happened next?"** — follows the story
- **"Why?"** (asked 2-3 times gently) — gets to root causes
- **"What would have to be true for that to work?"** — useful when they're skeptical about automation

**Watch for:**
- Tribal knowledge that isn't documented anywhere — this is a build risk
- Strong emotions about automation (fear or enthusiasm) — both signal something real
- Edge cases they mention casually — these are often the cases that break an MVP
