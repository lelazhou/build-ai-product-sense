# Four Pillars: Skills to Build in the AI Era

> People who thrive have Vision, Taste, Clarity, and Conviction.
> This doc makes each one concrete and ties it to your current work.

---

## 1. Vision — Knowing what to build

**What it means:** You reason from user outcomes, not requests. You can see what a feature needs to become, not just what it is today.

**What underdeveloped looks like:** You build what the loudest voice asks for. You optimize locally. You react instead of direct.

### How to build it

**Write the future press release first.** Before any planning conversation, write one paragraph: "It's January 2027. Structures has 40% adoption. Here's why." That forces you to reason backward from outcome, not forward from feature list.

**Ask "what would make this obsolete in 2 years?"** For any feature you're scoping, if you can't answer this, you don't have a clear vision for it. The AI threat to your own ideas is a useful forcing function.

**Separate the job-to-be-done from the request.** "Build a salary grade editor" is a request. "Help comp analysts explain pay decisions to managers without doing custom analysis every time" is the job. Vision lives at the job level.

**Your current proving ground:** The Smart Structures AI direction. Rules vs. ML vs. LLM is a vision call disguised as a technical one. The answer comes from "what does the user experience need to feel like?" not "what can the model do?"

---

## 2. Taste — Knowing what good looks like

**What it means:** You can evaluate quality beyond "does it work." You recognize when something is mediocre before a user tells you. You have a standard and you hold it.

**What underdeveloped looks like:** You ship things that technically pass acceptance criteria but feel off. You can't articulate why a design is bad. You accept the first AI output that's passable.

### How to build it

**Do QA yourself — every sprint.** Don't delegate all testing. Click through the feature like a user who doesn't know what it's supposed to do. Your job isn't to confirm it works; it's to notice what feels wrong.

**Write one sentence of critique after every product you use.** Not a review. One sentence: what they got exactly right, and what they got wrong. Do this for your own product, competitors, and products in adjacent domains. Sustained exposure + active critique is how taste compounds.

**Study one "exceptional" PM artifact per week.** A well-written PRD from a PM you respect. A product changelog that's actually clear. A feature that solved a hard UX problem elegantly. Taste is built by exposure to high standards.

**Your current proving ground:** UI modernization. The question isn't just "did we ship the redesign?" It's "does using these pages feel meaningfully better than before?" You need a bar for what "better" means that goes beyond ticket completion.

---

## 3. Clarity — Articulating requirements precisely

**What it means:** When you write something, engineers build the right thing the first time. No interpretation required. No ambiguity to resolve asynchronously.

**What underdeveloped looks like:** Engineers build what you wrote, not what you meant. Acceptance criteria are vague. Specs leave room for interpretation. You revisit decisions in review cycles.

### How to build it

**The falsifiability test.** Every requirement should be stated so you can tell when it's wrong. Not "the page should load quickly" — "the page loads in under 2 seconds for 95th percentile on a 4G connection." If you can't write a test for it, rewrite the requirement.

**The two-interpretation test.** After writing a spec, read every sentence and ask: "could a reasonable engineer read this differently than I intend?" If yes, rewrite until there's only one reading.

**Write the edge cases before the happy path.** What happens when the user has no data? What happens when the API call fails? What happens when they're on mobile? Edge case thinking forces precision. It also catches scope creep before it becomes a sprint surprise.

**Your current proving ground:** Romania team. You don't have the option to walk over and clarify. Everything you write needs to stand alone. Treat async communication as a forcing function for precision — if it's ambiguous in Slack, it was ambiguous in your head first.

---

## 4. Conviction — Believing in what you're doing

**What it means:** You make a bet with incomplete information and hold it under pressure. You can distinguish between "I'm getting pushback" and "I was wrong." You give the team a direction to move toward.

**What underdeveloped looks like:** You change direction in every meeting where someone pushes back. Stakeholders sense uncertainty and fill the vacuum. The team doesn't know what you're building toward.

### How to build it

**Pre-commit to what would change your mind.** Before a decision, write: "I'll hold this direction unless I see X or Y." That makes you harder to move by opinion and easier to move by evidence. It also signals intellectual honesty — you're not being stubborn, you're being structured.

**Separate confidence from certainty.** You will never have certainty on a bet. The question is whether you have enough signal to act. If you've talked to 8 customers, run assumption mapping, and pressure-tested with the team — act. Waiting for more signal is often just avoiding accountability.

**Write your reasoning before you share your decision.** The act of writing exposes whether your logic actually holds. If you can't write it down cleanly, you haven't thought it through cleanly. A one-paragraph decision log ("here's what we're doing, here's why, here's what we'd need to see to change it") builds your own conviction and earns stakeholder trust.

**Your current proving ground:** The Smart Structures direction. You'll need to pick a model approach and defend it through engineering skepticism, stakeholder pressure, and data science debate. That means forming a view, writing it down, and owning it — not crowdsourcing the answer until it feels safe.

---

## Practice loop (weekly)

| Day | Practice |
|---|---|
| Monday | Write one "future press release" for something you're working on (Vision) |
| Wednesday | Critique one product you used this week — one sentence each on what worked and didn't (Taste) |
| Friday | Review one spec or ticket you wrote — run the falsifiability and two-interpretation tests (Clarity) |
| Ongoing | Before any major decision, write the one-paragraph reasoning + what would change your mind (Conviction) |

---

*Last updated: April 2026*
