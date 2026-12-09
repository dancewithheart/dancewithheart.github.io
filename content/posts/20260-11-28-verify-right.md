---
title: Formally verify the right way
date: 2026-11-28
---

# Formally verify the right way

# Formally verify the right way

## Constructive proofs (the right way)

I value proofs that type-check, but I value **constructive proofs** that can be executed and extracted into software more.

- Extract proofs into functional programs that programmers can understand and experiment with.
- Refactor proofs to discover reusable, composable and elegant mathematics.
- Use property-based testing to cheaply find counterexamples to conjectures and test extracted programs.

I value the help that proof assistants offer through tactics, but I value mathematics expressed as functional programs more.

The Curry–Howard correspondence tells us that propositions are types and proofs are programs. Proofs do not need to be opaque pieces of code written just to satisfy a proof assistant.

We can apply decades of software engineering experience to writing, maintaining and refactoring proofs.

## The right tools for software and proof assistants

Proof assistants are software too. We should use techniques that improve their correctness.

Many programming languages are designed around practical needs, such as simplicity in Python or performance in Rust. For proof assistants, we should particularly value:

- Languages with strong type systems and well-studied mathematical foundations, such as Haskell, [Scala](https://arxiv.org/abs/1904.07298), [Agda](https://www.cse.chalmers.se/~ulfn/papers/thesis.pdf) and [Plutus](https://homepages.inf.ed.ac.uk/wadler/topics/iohk.html#system-f-in-agda).
- Languages that minimize undefined behavior, memory safety issues and other sources of errors.
- Formal verification of the tools themselves, including certified compilers and formally verified type theory.

Good examples are Agda, written in Haskell, and Idris 2, written in Idris.

## Understanding

Mathematics should be written with readers in mind.

We should aim for elegant mathematics rather than large chunks of code that type-check.

Mathematical constructions should be:

- Reusable.
- Composable.
- General.
- Built around structures with useful properties, such as algebraic laws.

Every significant result should have an explanation or tutorial with examples. Constructive proofs allow us to extract and execute these examples.

Proofs and explanations should distinguish between material intended for:

- **Humans:** Reviewed by humans, concise and easy to understand.
- **AI:** Potentially longer, more detailed and easy to search.

## Useful mathematics as a priority

AI amplifies existing cybersecurity problems by making poorly maintained software easier to produce and vulnerabilities easier to discover and exploit.

This makes mathematics that supports the following areas particularly important:

- Cryptography.
- Formal verification of protocols.
- Formal verification of web applications and frameworks.
- Formal verification of parsers and distributed systems.

## Freedom

We should be free to choose and pursue the mathematics that interests us.

Solving an open problem should not be the only goal. Understanding the proofs and intermediate results, and communicating them to others, matters too.

## Open access

Mathematics has often been hidden behind paywalls. Opportunities to learn mathematics have been limited by access to universities, academic communities and conferences.

Mathematics should be accessible to everyone willing to spend time understanding it.

Free and open-source software and open learning communities provide good models to follow.

## References

- Acknowledge previous work and reference the original results.
- Reference other formalizations.
- Mention alternative approaches.

# Software as mathematics

## Lessons from functional programming

Functional programming uses abstractions from abstract algebra, such as monoids, and category theory, such as functors and monads. These allow us to write generic, composable and reusable code.

Software problems can be modeled in ways that expose properties and enable property-based testing.

Perhaps mathematics should also focus more on constructions with useful properties and make greater use of general results from abstract algebra and category theory.

## Lessons from the AI software crisis

Maintaining large codebases with many low-quality contributions leads to maintainer burnout. Reviewing AI-generated summaries and poorly understood code consumes time and attention.

Cheaply generated code that is difficult to review leads to an accumulation of software that few people understand and that becomes increasingly difficult to maintain and improve.

We should avoid repeating these mistakes in formal mathematics.

## Software engineering and formal mathematics

| Software engineering | Formal mathematics |
|---|---|
| Unit tests | Examples |
| Property-based tests | Proofs of properties |
| Refactor: extract a function | Refactor: extract a lemma |
| Good domain models and clean code | Elegant mathematics |
| Reuse libraries | Build on previous work |
| Reference discussions and pull requests | Reference other formalizations |
| Precise abstractions | Minimal theorem assumptions |
| Polymorphic functions | Generalized theorems |
| Design patterns and FP abstractions | Category theory and abstract algebra |
| TDD: Red → Green → Refactor | Theorem → Proof → Refactor |
| Composable, reusable components | Small, reusable mathematical results |
