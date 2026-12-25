# Principles of AI-assisted software engineering

*For systems that are actually important.*

> [!IMPORTANT]
> The rate at which software is delivered must never exceed the team's capacity to understand, verify and maintain it. Ensuring this remains a human responsibility, regardless of how the software was written.

Cognitive debt is the delta between what is and what is understood. AI has decoupled the act of creation from the acquisition of understanding. Managing that gap is fundamental to engineering dependable software.

AI is a powerful tool for writing software, but there's a difference between generating code and engineering a system, especially one that people can depend on. I've written these principles with important, long-lived production systems in mind.

They're deliberately not a workflow. The emphasis is on what you deliver, not how you interact with AI.

If you're a leader pushing for faster delivery through AI, this applies to you too. Expecting speed while denying engineers the time to understand what they're shipping is a decision about risk. It's yours, and so are the consequences.

## 📖 0. Build software humans can understand

Optimise software for the humans who will maintain it, from individual lines of code to the architecture of the system.

I'd rather read five obvious lines of code than decipher one clever one.

Code should communicate the intent behind the implementation, not just its behaviour.

Optimise for performance when you have a reason to, not just because you can.

Premature optimisation was once the root of all evil. Then came premature abstraction. With AI, we now get both. At speed!

AI's ability to write complex code is not a good reason to let it.

**Complexity should have to earn its place.** This applies to the system as a whole, not just individual pieces of code.

## 🧠 1. Understand what you're accepting

Experiment. Generate code, throw it away, try different approaches. You don't need to understand every line of code as it's being generated.

But by the time a change is proposed for acceptance, understand it and what it implies. The reviewer needs to reach their own understanding too, rather than leaning on the author's explanation.

It isn't just about the two of you, either. Someone will be on holiday when it breaks. Someone will have left. Finance will almost certainly have cut your AI budget by then. The team still needs to be able to support what it's shipped.

Not all code is equal. Authentication logic deserves considerably more scrutiny than the CSS for the colour of a button.

**Could you debug and fix this at 3am, with the AI unavailable?**

## 🧩 2. Keep changes small

Prefer lots of small changes over a few large ones.

AI can write a thousand lines of code in seconds. Unfortunately, you can't read them quite that quickly.

There is no magic number of lines. **A change needs to be small enough for a reviewer to understand its impact and establish confidence in it.**

Small doesn't mean pointless, though. A change you can't run is hard to judge. Balance the trade-offs.

Unnecessary changes to code that people already understand create cognitive debt, even when the resulting code is equally understandable.

## 🔍 3. Be satisfied that it's correct

**Passing tests does not mean the code is correct. It means the tests pass.**

AI hasn't invented the problem of engineers testing their own misunderstandings. It's just made it easier to do at scale.

Understand the requirements. Does the software actually meet them? What evidence do you have beyond the tests it wrote for itself?

AI reviews are handy for challenging your conclusions, but two models agreeing may just mean they share the same misunderstanding. **Establish your own confidence.**

## 🧭 4. Make decisions deliberately

Ask AI for options and trade-offs. It's very good at that. Just don't let it quietly pick one: a significant decision needs a human consciously accepting it.

Introducing a dependency, changing a transaction boundary or adding a cache might look like a small implementation detail, but each can have significant consequences.

**Make those decisions yourself. Don't discover them later.**

## 📝 5. Document the why

AI is remarkably good at working out what code does. It's considerably less capable of working out why it was written that way.

Keep a record of significant decisions, their rationale, assumptions and constraints within the repository. Focus on what can't be inferred from the code, including reasoning that emerges while you experiment and review. An AI working on your code should have the same documented reasoning as an engineer joining your team.

When a decision changes, don't let anyone, human or AI, rewrite the old reasoning so it fits the new code. **Record what changed and why.** How a system got here matters almost as much as where it is.

It would be somewhat uncouth not to have a [WHY.md](WHY.md) of my own.

---

The objective isn't to maximise the amount of code written by AI. It's to build dependable software.

**It doesn't matter whether AI wrote 5% of your code or 100%. What matters is that you can stand behind it.**

This document is versioned using [cognitive versioning](https://nsmith.net/cognitive-versioning/).

## Using these principles with AI agents

[AGENT-PRINCIPLES.md](AGENT-PRINCIPLES.md) is a companion written for AI coding agents. It's more explicit than the principles above, because an agent needs telling things an engineer would just know.

See [INTEGRATION.md](INTEGRATION.md) for global and per-project adoption with Claude Code, OpenCode and OpenAI Codex.

Agent instructions supplement, rather than replace, human review and technical controls.

## Licence

Copyright © 2026 Neil Smith.

This work is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) licence.
