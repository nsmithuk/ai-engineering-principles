# Why these principles exist

The [README](README.md) describes six principles for AI-assisted software engineering. This document explains why those principles exist, the thinking behind them and why I chose not to include certain others.

In keeping with the last principle, it seems appropriate to document the reasoning behind the principles themselves.

## The starting point

I wanted a short, practical set of principles for engineers using AI to develop important production software, particularly mission-critical systems.

There is already plenty of guidance on AI governance and adoption. What I wanted was something grounded in the day-to-day reality of being an engineer responsible for building and supporting important systems.

I want engineers to use AI. I want them to experiment with it and benefit from it. These principles aren't intended to discourage that.

My concern is that our ability to generate software is increasing much faster than our ability to understand, verify and maintain it.

## Cognitive debt

Cognitive debt is the delta between what is and what is understood.

Writing software has traditionally been a reciprocal process. My understanding of a problem informs the software I write, but the act of writing that software also develops my understanding of the problem.

That understanding extends beyond the implementation itself. It encompasses the business domain, the requirements, the constraints and the relationships between them.

AI has decoupled the act of creation from the acquisition of understanding. Software can now come into existence without the corresponding human understanding ever having been acquired.

Even if AI were capable of consistently producing correct software, this problem would remain.

I don't think the temporary accumulation of cognitive debt is necessarily undesirable. Generating software can itself be a means of exploring and understanding a problem. What concerns me is the sustained accumulation of that debt within systems for which humans remain responsible.

Much of what follows can be understood as an attempt to manage cognitive debt.

## The nature of the software matters

We increasingly hear claims from AI companies about the percentage of their code being written by AI. Understandably, this generates excitement among senior leaders in other organisations.

However, I don't think those figures necessarily translate into the day-to-day reality of an engineer delivering mission-critical software.

There is a distinction between developing an innovative product, where experimentation helps establish what the product should become, and implementing a system whose behaviour is constrained by established business rules, regulatory obligations, security requirements and operational expectations.

Mission-critical systems often need to be predictable, auditable and demonstrably correct.

That's not to suggest that innovative products don't have similar requirements, or that mission-critical systems shouldn't innovate. Rather, the nature of the system and the consequences of getting something wrong should influence how we approach its development.

The percentage of code written by AI is, in itself, largely irrelevant.

I'd be comfortable with AI writing 100% of the code if the engineers responsible for it could understand, verify and support it.

I'd be uncomfortable with AI writing 5% if nobody understood that 5%.

## Why principles rather than a workflow?

I initially considered a more prescriptive approach to AI-assisted development, including whether engineers should establish and review a plan before allowing AI to implement a change.

From my own experience, there are times when this works well. I can describe what I want, ask the AI to explain its understanding and refine the approach before implementation begins.

There are other times when this is less useful. English can only express certain implementation details so precisely. Sometimes it's easier to generate the code and review the diff.

I'm naturally quite iterative. I might explore ten different approaches before settling on one. I don't see a problem with that.

Git already provides us with excellent tools for managing this process. We've been reviewing changes through pull requests and merge requests for years. There is no reason to lose that familiar interface.

The important point is when a change is being proposed as the solution that should move forward.

The principles therefore establish expectations about the resulting software and the team's understanding of it, rather than prescribing how engineers must arrive at that point.

---

## 📖 0. Build software humans can understand

One of my biggest concerns is code reaching production that either nobody understands or that is unnecessarily difficult to understand quickly.

Those are two slightly different problems.

An engineer might understand a piece of code when it is originally written, but somebody responding to a production incident six months later might struggle to understand it.

AI is quite capable of combining several lines of code into a single, syntactically clever expression. That doesn't necessarily make it better code.

**Fewer lines of code do not necessarily mean less complexity.**

Readability isn't simply about how easily an engineer can interpret an individual line of code. Good code also communicates an understanding of the problem being solved.

A well-named intermediate variable, for example, might contribute nothing to the functionality of the software but considerably improve an engineer's ability to follow the implementation, inspect its execution and understand its intent.

I don't consider such variables redundant merely because they could be eliminated.

For much of the software we build, performance is not the primary concern. Particularly when developing critical systems, I would prioritise correctness, readability and supportability.

Performance optimisation should generally be driven by a demonstrable need, whether that's an existing performance problem or a known requirement.

If an optimisation makes code significantly harder to understand, there should be a reason for making that trade-off.

Resource consumption can also be a security or availability concern. When software processes untrusted input, an unnecessarily expensive operation may expose a denial-of-service vulnerability. A known risk of resource exhaustion is a legitimate reason to consider performance before it becomes an operational problem.

I've deliberately avoided establishing rules banning particular language constructs or programming patterns. What matters is whether the resulting code is understandable to the people who will maintain it.

AI's ability to write complex code is not a reason to let it. Premature abstraction deserves much the same scrutiny as premature optimisation. An abstraction can solve a real problem, but it can also introduce indirection and concepts that nobody needed in the first place. AI makes both remarkably easy to introduce.

### Who are we optimising for?

There is an emerging approach to software engineering that prioritises making a codebase as understandable and navigable as possible for AI agents.

I can see considerable value in that. Improving the quality of information available to an agent should improve its ability to contribute useful work.

However, I think there is an important distinction between optimising the development environment for AI and optimising the resulting software for AI.

For important production systems, the latter concerns me.

The people accountable for the behaviour of the software are still humans. Those people need to be able to understand it, independently assess it and support it when something goes wrong.

Where the needs of an AI and the needs of a human reader differ, I would generally prioritise the human.

Ideally, a well-structured, explicit and consistently implemented codebase should benefit both.

### Consistency reduces the amount we need to understand

Something else worth considering is that individually simple implementations don't necessarily result in a simple system.

If an AI implements equivalent functionality in five different ways across a codebase, each implementation might be perfectly reasonable in isolation.

However, an engineer maintaining that system now needs to understand five different approaches rather than one.

There may be good reasons for introducing a different approach, and I wouldn't want consistency to become an excuse for perpetuating poor engineering decisions.

But where an established pattern meets the requirements, I would generally prefer to reuse it.

Optimising for human understanding applies to the system as a whole, not just to individual pieces of code.

### Complexity should earn its place

I apply much the same reasoning to architecture as I do to individual functions. Every additional service, dependency, abstraction or mechanism introduces something else that engineers need to understand and support.

That doesn't make complexity inherently undesirable. Some requirements genuinely demand it. But I would rather introduce complexity in response to a requirement than in anticipation of one that might never exist.

AI makes it inexpensive to introduce these things, but it doesn't necessarily make them inexpensive to maintain. The intellectual burden they impose on the team deserves consideration alongside the benefits they provide.

## 🧠 1. Understand what you're accepting

Production software needs to be understood by more than one person.

Somebody might be on holiday when an incident occurs. People move teams and leave organisations. Access to AI tooling might be temporarily unavailable, or the budget for it might have disappeared altogether.

The team still needs to be able to support the system.

However, I don't think engineers need to understand every line of code at the moment it is generated. That would place an unnecessary constraint on experimentation and iteration.

The point at which human understanding becomes essential is when the change is proposed for review and acceptance.

Both the author and reviewer should understand the change and its implications. The author should not rely on the reviewer to establish whether their own implementation makes sense, and the reviewer should not rely solely on the author's explanation.

A pull request is a familiar way of proposing a change for acceptance, but it isn't the only one. The same principle applies to infrastructure, configuration, database migrations and other changes that become part of a maintained system, regardless of how they are accepted.

### Collective understanding

Individual understanding is necessary, but it isn't sufficient. The team needs to retain enough collective understanding to operate, diagnose and maintain the system without depending on a single engineer or on AI.

That doesn't mean everyone needs to understand every line of code. It means the distribution of knowledge across the team needs to be sufficient for the responsibilities the team has accepted. If changes are being understood by their authors but the rest of the team cannot keep up, we need to consider how that knowledge is shared and whether the rate of delivery is sustainable.

### Not all code is equal

Consider the distinction between authentication logic and changing the colour of a button.

For authentication logic, a seemingly insignificant change could introduce a serious security vulnerability. Understanding the implementation in detail is particularly important.

For a purely cosmetic change, looking at the rendered result might provide much of the understanding and confidence required.

This isn't to suggest that CSS cannot have important functional, security or accessibility implications. It's about recognising that the depth of scrutiny should be proportionate to the nature and consequences of the change.

I don't think it makes sense to require an identical level of scrutiny for every line of code.

### Understanding through implementation

Something I've noticed in my own use of AI is that I don't always develop the same depth of understanding of the business domain as I would have done through implementing the software myself.

When AI undertakes much of the implementation, I need to be more deliberate about acquiring that understanding. It is no longer something I can assume will emerge naturally through the development process.

I frequently pull generated code into my IDE and read it line by line. I'll often set breakpoints, step through its execution and examine intermediate values. This helps me understand not only the implementation but also the domain in which I'm working.

Sometimes generating an implementation is the beginning of my understanding of a problem, rather than the conclusion of it.

The objective isn't to preserve the traditional means by which engineers acquire understanding. It's to ensure that understanding is acquired.

AI can accelerate that process, but it can also allow somebody to bypass it. That is why understanding is a requirement for acceptance rather than something I assume follows from generating code.

## 🧩 2. Keep changes small

I've generally considered a pull request containing more than around a hundred changed lines to be approaching the point where meaningful human review becomes increasingly difficult.

That's not a rule, and I wouldn't want to establish it as one.

A hundred lines of authentication logic may require considerably more thought than several hundred lines of presentation code.

AI makes it incredibly easy to generate large changes. However, the ability to generate thousands of lines of code doesn't mean somebody can meaningfully review thousands of lines of code.

I considered whether this needed to be a separate principle, given that human understanding is already a requirement.

I've retained it because keeping changes small is one of the practical ways of making human understanding achievable.

I would generally prefer lots of small changes over a few large ones.

The appropriate size of a change should be determined by its complexity, criticality and the reviewer's ability to understand its impact, rather than an arbitrary number of lines.

Sometimes a larger change may be easier to understand as a whole. Conversely, a very small change can have significant consequences across a system. Splitting a change into several commits doesn't necessarily reduce the amount of reasoning needed to understand their combined impact.

### Preserve existing understanding

Cognitive debt can also be introduced by changing software that was previously well understood. An implementation might be replaced with another that is functionally equivalent and no more complex, yet the engineers maintaining it must reacquire their understanding.

When working with AI, I've found that a relatively small request can sometimes result in a disproportionately large rewrite. The cost of that change isn't necessarily apparent from the resulting code in isolation.

Existing human understanding has value and should be considered when evaluating the benefits of a change.

### Make increments meaningful

I particularly like to be able to exercise an implementation as it develops. A collection of small changes that introduce functions without connecting them to anything I can readily invoke may be easy to read individually, but difficult to investigate in practice.

I'd often prefer a slightly larger, coherent change that allows me to execute a particular piece of behaviour, inspect its intermediate values and establish confidence in it before moving on.

That doesn't mean every exploratory change needs to expose a complete feature or a public interface. It means the increments should, where practical, support the way the engineer intends to understand and verify the software.

## 🔍 3. Be satisfied that it's correct

I spent quite a bit of time thinking about the purpose of testing.

This is interesting because the problem isn't actually new.

For years, engineers have written implementations and accompanying tests. Those tests might demonstrate that the software does what the engineer thought it should do, without demonstrating that the engineer's understanding was correct.

AI can make exactly the same mistake.

It can misunderstand a requirement, produce an implementation based on that misunderstanding and then produce a comprehensive set of tests that reinforce it.

Everything passes.

### What does testing actually establish?

I initially approached testing primarily as a mechanism for detecting unexpected changes over time.

On reflection, I think it's useful to distinguish between three things:

- **Correctness:** whether the software actually meets its intended requirements.
- **Verification:** gathering evidence that the software behaves as required.
- **Regression protection:** detecting unintended changes to established behaviour.

Consider an authentication system with a requirement that revoked credentials must not grant access.

A test demonstrating that a revoked credential is rejected provides useful evidence about the initial implementation. It also provides protection against a future regression.

However, it doesn't prove that every revoked credential will be rejected under every possible circumstance.

Testing provides evidence of correctness. Generally, it does not prove correctness.

### Who writes the tests?

I considered whether humans should write the tests themselves, whether tests should be generated independently of the implementation and whether reviewers should examine tests before examining the code.

I don't think any of these approaches needs to be mandatory.

Sometimes the implementation is the easiest way to understand a novel solution. Sometimes the tests provide a better starting point.

The order is largely irrelevant provided the engineer ultimately establishes sufficient confidence in the correctness of the software.

Testing, code review, static analysis, formal verification and other techniques are all ways of establishing that confidence.

I'd rather establish a broader principle about correctness than prescribe a testing methodology.

### Additional opinions are not acceptance

I frequently ask AI to review implementations and challenge my conclusions. Sometimes I'll ask more than one model for its opinion.

I regard those reviews as second opinions, not as a substitute for my own review. I still read and investigate the implementation myself. I need to understand the reasoning behind a finding and independently agree with the conclusion before acting on it or accepting the change.

Agreement between models can be useful, but it isn't necessarily independent evidence. Different models can share the same misunderstanding of a requirement. Equally, stepping through code in a debugger only establishes what happened along the paths I examined.

Where appropriate, I would complement those techniques with evidence grounded outside the implementation itself, such as established standards, externally defined test vectors or interoperability tests. The requirements and expected behaviour should inform the evidence, rather than being inferred from whatever the AI happened to implement. That includes considering failure paths and unintended changes to existing behaviour.

The responsibility for deciding whether the evidence is sufficient remains with the engineer.

## 🧭 4. Make decisions deliberately

AI can make significant engineering decisions without explicitly drawing attention to them.

For example, whilst implementing a feature, it might:

- Introduce a new dependency.
- Change a transaction boundary.
- Introduce a caching mechanism.
- Change how a security boundary is enforced.

Each of these might appear to be a relatively small implementation detail, but each can have significant consequences.

Introducing caching, for example, may introduce questions about data freshness, invalidation, authorisation and consistency.

The resulting code might be perfectly readable. That doesn't necessarily mean the underlying engineering decision has been considered.

I originally considered establishing a principle that required engineers to design before generating code.

However, that would conflict with the iterative approach described earlier. Sometimes the most appropriate design emerges through experimentation.

The important thing isn't necessarily when the decision is made. It's that significant decisions are surfaced, understood and consciously accepted by humans before the change is accepted.

This isn't intended to discourage AI from contributing to architectural decisions. Quite the opposite. AI can be extremely useful in exploring alternatives and identifying trade-offs.

But it shouldn't silently determine the architecture of a system. Nor should a series of apparently minor implementation decisions gradually determine an architecture that nobody consciously chose.

### Architectural drift

One of my concerns with increasingly autonomous AI-assisted development is the cumulative effect of decisions made in isolation.

An individual change might be correct, well tested and entirely reasonable when considered on its own. That doesn't mean it moves the system in the right direction architecturally.

Over time, a succession of locally reasonable decisions can produce a system that is increasingly inconsistent, complex and difficult to understand.

I think of this as a form of architectural entropy. Without deliberate stewardship, the coherence of the system may deteriorate even whilst its individual components continue to function correctly.

This is one of the reasons I remain cautious about autonomous development of complex, long-lived production systems. Correctness at the level of an individual change is not necessarily evidence of correctness at the level of the system.

## 📝 5. Document the why

I think AI changes the nature of documentation in quite an interesting way.

Given access to the relevant code, AI is often capable of explaining what the software does.

What it cannot reliably explain is why it was written that way.

Perhaps a particular implementation exists because of a regulatory requirement, an operational incident, a limitation of another system or an alternative approach that was previously considered and rejected.

None of that is necessarily apparent from the code.

Without that information, an AI might quite reasonably suggest removing something that appears unnecessarily complicated, without understanding why it exists.

The same problem applies to engineers joining a team.

### The limits of context

Something that's become increasingly apparent to me is how limited AI context windows actually are when compared with the accumulated knowledge behind a mature system.

A million tokens sounds like a considerable amount of information.

But consider a complex system that has evolved over thirty years. Understanding that system might require knowledge of everything from stakeholder requirements and business rules to operational incidents, historical decisions and individual lines of code.

The total body of relevant knowledge could conceivably extend into billions of tokens. That's an illustration of the potential scale, rather than a measured estimate.

Much of that knowledge may not even be written down.

Larger context windows and better retrieval mechanisms will help, but they cannot recover reasoning that was never recorded.

### Keep decisions alongside the code

I've previously considered the idea of maintaining decision logs.

AI provides another compelling reason to do this within the repository itself.

If the reasoning behind a decision exists in a separate document that an agent cannot access, the agent is effectively ignorant of that reasoning. It can see the what, but not the why.

Keeping significant decisions, their rationale, assumptions and constraints alongside the code gives both engineers and AI access to a common source of engineering intent.

This might take the form of architecture decision records, a decision log or comments within the code itself.

I've deliberately avoided prescribing a particular format.

There will also be circumstances where information cannot appropriately be stored in a repository. Sensitive or access-controlled information still needs to be handled appropriately.

The goal isn't to document everything. It's to preserve the information that cannot readily be inferred from the implementation.

Much of that reasoning emerges whilst exploring alternatives, reviewing code or stepping through its execution. It is easy for it to remain in an AI conversation or in the engineer's head rather than in the repository.

Before accepting a significant decision, I would try to capture the rationale and relevant constraints that emerged through that process. AI can help distil those discussions into decision records, but the engineer still needs to confirm that they accurately reflect the reasoning. There is no need to preserve every abandoned experiment.

That doesn't make documentation describing behaviour redundant. API contracts, operational runbooks and other forms of documentation remain valuable.

But when deciding what to document, the why deserves particular attention.

### Preserve the reasoning when decisions change

Engineering decisions aren't permanent. Requirements change, technology improves and assumptions turn out to be wrong.

However, the reasoning behind a previous decision doesn't necessarily lose its value when that decision is superseded.

Understanding why an approach was originally chosen, and why it was subsequently abandoned, can help prevent engineers from repeating earlier mistakes.

I'm particularly conscious that an AI updating documentation might retrospectively rewrite the reasoning behind a decision to make it consistent with a new implementation.

That would produce documentation that appears coherent but loses potentially valuable historical context.

I'd rather preserve the original reasoning and document what subsequently changed.

Being able to understand the evolution of a system is, I think, almost as important as being able to understand its current state.

---

## Instructions for AI agents

Having established principles for engineers, it seemed sensible to provide AI agents with instructions that would help engineers adhere to them.

Initially, I considered whether this should simply be a translation of the six principles into instructions for an AI.

However, I don't think that would be particularly useful.

The principles are written for humans who can interpret them, apply judgement and draw upon their engineering experience.

An AI agent benefits from more explicit instructions about the behaviour and quality of work expected from it.

For example, telling an agent not to weaken test assertions simply to make an implementation pass is a useful instruction. I don't think it warrants a standalone engineering principle.

The purpose of AGENT-PRINCIPLES.md is therefore to help the AI produce work that an engineer can responsibly understand, verify, accept and maintain.

### Quality rather than process

I want the agent instructions to be prescriptive about the quality and integrity of the work, without unnecessarily prescribing how the engineer chooses to work.

An agent should always try to produce understandable code. It shouldn't always require an engineer to approve an implementation plan before producing any code.

An engineer should remain free to experiment.

### Reducing the burden of review

I think the agent should actively help reduce the intellectual effort required to review its work.

That means producing focused changes, following established patterns, identifying significant decisions, being honest about what has been verified and making unresolved problems apparent.

It should also distinguish between problems relevant to the requested change and unrelated problems it happens to discover. Automatically fixing everything it finds can make a relatively simple change considerably harder to review.

The objective isn't merely to produce a working implementation. It's to produce an implementation that humans can confidently take responsibility for.

When I correct an agent's implementation or make an amendment myself, the reasoning behind that change often applies beyond the immediate task. I'd rather the agent apply that reasoning to subsequent relevant work than have to make the same correction repeatedly. Recurring preferences and significant decisions may warrant documenting alongside the code, but not every stylistic correction needs to become a permanent rule.

### The cost of instructions

Instructions that are routinely included in an AI agent's context impose a recurring cost. I want each instruction to justify its inclusion through the behaviour it encourages or the problems it helps prevent.

As my experience develops, I would rather refine existing instructions than continually accumulate new ones. The objective is not to document every conceivable engineering mistake, but to communicate the engineering judgement that helps an agent make better decisions.

The instructions themselves should adhere to the principle that complexity must earn its place.

### A self-contained document

I've deliberately made the agent instructions self-contained.

I expect engineers may copy the file into other repositories or use it as part of their global AI configuration.

It shouldn't depend on the agent reading the README, this document or any other external resource.

The link back to the original repository exists for attribution and to allow people to find the source, not because the agent needs to retrieve additional instructions.

### Do the instructions actually help?

I don't think the existence of a well-written instruction file establishes that it achieves its intended purpose.

Ideally, its effectiveness should be assessed not only by whether an AI completes a task successfully, but also by whether the resulting code is understandable, maintainable and straightforward to review.

Those are considerably harder things to measure.

I haven't yet established empirical evidence that these instructions improve those qualities. That would be an interesting direction for further work.

## What I chose to leave out

The original draft contained considerably more principles, including standalone guidance on:

- Ownership and accountability.
- Simplicity.
- Designing before implementation.
- Independent verification.
- Testing methodologies.
- Designing for failure.
- Restricting AI agent permissions.
- Collective team understanding (now explicitly addressed within the principle of understanding what you're accepting).

Many of these remain important, particularly when developing mission-critical software.

Some were absorbed into the six principles. Others are already covered by established engineering and security practices.

Their omission doesn't mean they are optional.

I wanted to avoid creating another lengthy engineering handbook or attempting to redefine good software engineering in its entirety.

Each principle needs to address a distinct problem. Understandable software isn't necessarily understood. Understood software isn't necessarily correct. Correct software can still embody decisions nobody intended to make. Small changes make meaningful review practicable, and recording the reasoning helps preserve that understanding beyond the people making the decisions.

I considered making collective understanding a seventh principle, but it fits naturally within understanding what you're accepting. Likewise, simplicity belongs within building software humans can understand. Adding another heading wouldn't necessarily add another idea.

I also didn't want the document to become dependent on the limitations or characteristics of particular AI models and tools.

Ideally, these principles should remain applicable even as AI becomes considerably more capable.

## Accountability

Although accountability isn't one of the six standalone principles, it underpins the entire document. I've subsequently made it more explicit in the README because I don't want accountability to be interpreted as resting solely with the engineer.

AI can undertake work, but responsibility for that work remains with humans.

Authors are accountable for the changes they propose. Reviewers are accountable for the changes they approve. Teams are accountable for the systems they operate.

But accountability doesn't stop with engineers.

Leaders, managers and directors who direct how software is developed are accountable for those decisions and their consequences.

If a director expects engineers to deliver software more quickly through the adoption of AI, that director must also recognise the time required to understand, verify and maintain that software.

It seems unreasonable to hold engineers accountable for the quality of software whilst denying them the time or authority to establish that quality. Asking for faster delivery is not inherently a problem; expecting it at the expense of understanding and verification is a decision about risk.

The decision to accept greater engineering risk in pursuit of faster delivery is itself a decision for which somebody must remain accountable.

AI doesn't change that.

Producing more code is not, in itself, evidence of better engineering.

## The overarching principle

**The rate at which software is delivered must never exceed the team's capacity to understand, verify and maintain it. Ensuring this remains a human responsibility, regardless of how the software was written.**

### Production versus delivery

The original wording of the overarching principle referred to the rate at which software was produced, rather than delivered.

On reflection, that wasn't quite right.

If I generate ten possible implementations of a feature and discard nine of them, I've potentially produced considerably more code than I could meaningfully review. I don't see a problem with that.

Experimentation is valuable. The ability to explore alternative implementations quickly is one of the things I particularly like about AI-assisted development.

The constraint should apply to the software being accepted into the maintained system, not the software being generated during experimentation.

That's why I changed the wording from produced to delivered.

It's a small change in language, but an important distinction in meaning. I don't want these principles to inadvertently discourage one of the most useful aspects of working with AI.

This isn't intended as a constraint on experimentation. The amount of code generated along the way is not the measure of success; it's what becomes part of the maintained system that counts.

Nor does it assume that human review capacity cannot improve. AI can itself help engineers understand software, identify problems and gather evidence more efficiently.

What matters is the capacity of the team to take responsibility for the software being accepted into the system.

### Collective and cumulative capacity

The capacity of an individual engineer is not necessarily the capacity of the team. An engineer who can generate and understand changes quickly may still be introducing software faster than colleagues can become familiar with it. A system that only one person can confidently support is a concern, regardless of how well that person understands it.

There is also a cumulative cost to accepting software. Even if each change is understood and verified at the time it is merged, the resulting system may become progressively harder to maintain. The same applies to an increasing number of independently maintained systems or libraries.

Our capacity to deliver software today is not necessarily our capacity to support it over the coming years. Both deserve consideration when deciding how much software to accept.

Ultimately, the objective isn't to maximise how much software is written by AI, or how much is written by humans.

It's to build dependable software.

---

## Are these ideas new?

I don't think the individual principles presented here are particularly novel.

Concepts such as technical debt, cognitive load, sustainable development, code readability and human ownership have existed for a long time. There is also an increasing amount of discussion about comprehension debt in the context of AI-generated software.

The term cognitive debt also predates these principles. For example, it appears in a [2025 MIT Media Lab study of AI-assisted essay writing](https://www.media.mit.edu/publications/your-brain-on-chatgpt/). I'm using it here to describe the gap between software as it exists and the understanding held by those responsible for it, rather than making a claim about the findings of that study.

What interests me is how these established ideas apply when the ability to generate software becomes substantially disconnected from the ability to understand it.

Historically, writing software required an engineer to develop at least some understanding of what they were writing.

That relationship can no longer be assumed.

I think this makes human understanding something that needs to be deliberately preserved, rather than something that emerges naturally from the development process.

I'm not trying to invent a new software engineering discipline. I'm trying to crystallise a set of existing engineering responsibilities that I think deserve particular attention in an AI-assisted world.

## Keeping this document up to date

These principles reflect my thinking at the time of writing. They aren't immutable.

As my experience of AI-assisted engineering develops, I expect my thinking to develop with it.

These principles are versioned using [cognitive versioning](https://nsmith.net/cognitive-versioning/). The version reflects the evolution of the thinking behind them, rather than merely the evolution of the text.

A change in how I express an idea is different from an extension of that idea, and both are different from a change in what I fundamentally believe.

When a principle changes, this document should explain why it changed, what I've learnt and which assumptions no longer hold.

Future engineers, and future AI agents, should be able to understand not just what these principles are, but why they exist.

### Changes for v1.1.0 (25 December 2026)

Building [HTTPSign](https://github.com/bitdull/httpsign) reinforced the existing principles and prompted two extensions: code should communicate intent, and unnecessary changes can recreate cognitive debt by invalidating existing human understanding.

The experience also informed a shorter set of agent instructions with clearer guidance on preserving existing implementations, meaningful abstractions, compatibility, resource consumption and learning from developer feedback. These changes extend my previous position rather than replace it, which is why they warrant a minor increment under cognitive versioning.

The experience provides qualitative observations, not a controlled evaluation of the instructions' effectiveness.
