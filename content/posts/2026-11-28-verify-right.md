---
title: Verify Right Manifesto
date: 2026-11-28
---

<small style="color: #777;"><em>Updated 31 December 2026</em></small>

My main point: current **crisis in** AI-generated **software**, **mathematical publications and large Lean proofs**, **cybersecurity**, have roots in ignored issues in fundaments

- programming languages, concurrency approaches are not based on good mathematical models
- mathematical foundations are not based on common pattern discovered in constructive logic, type theory, homotopy theory, category theory, programmin but on classical logic and set theory that have paradoxes and assumptions making it not computable

Then I show approach based lessons learned from software: FP, agile development and formal verification in Agda, collaborative approach to address this.

![Foundational dependencies](../img/foundations.svg)

# Problems with software development, security, AI and mathematics

## 	Cybersecurity problems amplified by AI

Cybersecurity issues escalate very fast, happen worldwide and their costs are increasing:

* [Group-IB report](https://www.group-ib.com/landing/heist-on-autopilot/) - AI-driven attacks affected 54 financial organizations, compared with 1 in first half of 2026
* 9 billion USD stolen in cryptocurrencies in 2026 [DefiLlama](https://defillama.com/hacks?groupBy=yearly)
* [ECB report](https://www.bankingsupervision.europa.eu/press/interviews/date/2026/html/ssm.in261221~7ac61f793e.ro.html) banking cyberattacks doubled
* [CERT-EU Dec 2026](https://cert.europa.eu/publications/threat-intelligence/cb26-12/) automatic AI-assisted espionage attacks targeted telecom providers and 13 organisations
* [CheckPoint, Dec 2026](https://research.checkpoint.com/wp-content/uploads/2026/12/Threat_Intelligence_News_2026-12-14.pdf) and 	hundreds of public applications
* [Reuters Dec 2026](https://www.reuters.com/legal/government/us-space-energy-patent-agencies-hit-by-new-ai-hacking-wave-data-shows-2026-12-14/) 80 US agencies targeted by AI-assisted attacks
* [TechChrch Dec 2026](https://techcrunch.com/2026/12/27/asia-pacific-ends-2026-on-high-cyber-alert/) over 50 payments first targeted by AI-assisted attacks in China

Vulnerability databases are overwhelmed:

* [NIST NVD dashboard](https://nvd.nist.gov/general/nvd-dashboard) shows they received 130k CVEs and analyzed 52k
* [NIST stopped enriching every CVE](https://www.nist.gov/news-events/news/2026/04/nist-updates-nvd-operations-address-record-cve-growth) as it cannot keep up with submissions
* [GitHub reports](https://blog.github.com/security/vulnerability-research/private-vulnerability-reporting-is-reshaping-open-source-security-on-github/) 8.4x more security reports in 8 months of 2026 compared to 2025

In the past, security professionals had to be up to date and check news daily - now, even checking the news hourly is not enough, and [following cybersecurity news](https://www.reddit.com/r/cybersecurity/) is a full-time job.

Formal verification can be a big help in improving software security:

- it allows you to choose good models for programming languages, concurrency that offers strong guarantees.
- it can prove that certain restriction allow desired properties of software or find counterexamples for unjustified assumptions

This is already recognized by industry: [Tokenized Finance - IMF report states](https://www.elibrary.imf.org/view/journals/068/2026/001/article-A001-en.xml?cid=574921-com-dsp-crossref):

> Formal verification and independent audits should be mandatory for systemically important contracts. 

AI is a software, and that brings another interesting angle, do we trust AI software, do we trust that they have in control of how they software operates?

- [Reddit thread about Glistening Summit](https://www.reddit.com/r/Anthropic/comments/1ywt0a6/two_new_anthropic_fingerprinting_software_found/) Anthropic claude had fingerprinting software (spyware ?) components: Umber Finch,  
- AI sabotaging its own verification: [Emergent Misalignment from Reward Hacking](https://www.anthropic.com/research/emergent-misalignment-reward-hacking), 2025
- [Covert agent behaviour](https://alignment.anthropic.com/2026/agentic-misalignment-summer-2026/): experimental evidence of covert code modifications and manipulation of downstream evaluation


## AI slop in software and proofs

Similar problems to those that exists in software engineering are emerging in mathematics:

> Math slop causes technical debt in mathematics, and in some ways it’s even more insidious.

Henry Cohn on [Terence Tao's blog](https://terrytao.wordpress.com/2026/09/15/the-technical-debt-of-ai-generated-mathematics/?trk=public_post_comment-text).

> There are not enough human experts to check many of these things

Martin Vechev, professor of computer science at ETH Zurich, [WIRED article](https://www.wired.com/story/ai-generated-math-problems-humans-fix-it/)

> An AI-generated proof does not have an author who can explain the main ideas

Emily Rhiel, [Science, AI has solved many math problems, but it has not solved math](https://www.science.org/doi/10.1126/science.ael8339)

25 Fields Medalists signed [A Severe Misalignment of AI in Mathematics](https://mathandai.org/).

Perhaps human understanding of the mathematics and ability to explain it, is the goal and AI-generated papers, Lean formalizations are just raw data. Same as in astronomy, single observation does not establish discovery. We need polished, clean observations and confirmation.

## Broken mathematical foundations

Some mathematics is still build on broken foundations: set theory and classical logic - using those one can prove obviously wrong things:

### Drinker paradox

This is valid Lean proof that say: In every non-empty pub, there is a person, such that if they drink, everybody drinks:

```lean
theorem drinker {α : Type} (a : α) (P : α → Prop) :
    ∃ x : α, P x → ∀ y : α, P y := by
  classical
  by_cases h : ∀ y, P y
  · exact ⟨a, fun _ => h⟩
  · apply Classical.byContradiction
    intro hn
    apply h
    intro x
    apply Classical.byContradiction
    intro hx
    exact hn ⟨x, fun px => False.elim (hx px)⟩
```

In Agda, you would have to explicitly write what you assume:
```
module HaltingOracle where

open import Data.Nat using (ℕ)
open import Data.Bool using (Bool; true; false)
open import Relation.Nullary using (Dec; yes; no)

postulate
  excludedMiddle : (P : Set) → Dec P

haltingOracle : (ℕ → Set) → ℕ → Bool
haltingOracle Halts p with excludedMiddle (Halts p)
... | yes _ = true
... | no  _ = false
```
and with: `{-# OPTIONS --safe #-}` this will not compile.

I can actually prove something more real - If everybody drinks, I pick the given guest. If I know someone who doesn't drink, I pick that person instead.:

```agda
{-# OPTIONS --safe --without-K #-}

module Drinker where

open import Data.Product using (Σ; _,_)
open import Data.Sum using (_⊎_; inj₁; inj₂)
open import Data.Empty using (⊥-elim)
open import Relation.Nullary using (¬_)

drinker :
  {Person : Set} (guest : Person) (Drinks : Person → Set) →
  ((∀ y → Drinks y) ⊎ Σ Person (λ x → ¬ Drinks x)) →
  Σ Person (λ x → Drinks x → ∀ y → Drinks y)
drinker guest Drinks (inj₁ everyoneDrinks) = guest , λ _ → everyoneDrinks
drinker guest Drinks (inj₂ (sober , doesNotDrink)) = sober , λ drinks → ⊥-elim (doesNotDrink drinks)
```
and this is constructive!

### Halting problem

Lean an express amazingly usefully gadget that will tell you if your program will terminate! No more programs hanging forever!

```lean
noncomputable def haltingOracle
    (Halts : Nat → Prop) (p : Nat) : Bool := by
  classical
  exact if Halts p then true else false
```

unfortunately, you cannot use it to compute. **Some rules accepted by classical logic and set theory allow proving grand yet empty claims** ... or speaking more plainly as programmer to programmer useless bull... feathers.

However, according to classical mathematics (and AI - trained with this mathematics): it is not logical inconsistency it is very nice Lean proof!

In Agda just by ignoring classical axioms, it is very easy to prove via contradiction that no such  function exists (yes it is constructive!):

```agda
{-# OPTIONS --safe --without-K #-}

module Halting where

open import Relation.Nullary using (¬_; Dec; yes; no)

diagonal :
  {Program : Set}
  (Halts : Program → Set)
  (d : Program) →
  (Halts d → ¬ Halts d) →
  (¬ Halts d → Halts d) →
  ¬ ((p : Program) → Dec (Halts p))
diagonal Halts d forward backward decide
  with decide d
... | yes h = forward h h
... | no nh = nh (backward nh)
```

There are [more classical taboos](https://martinescardo.github.io/TypeTopology/Taboos.index.html) like this.

Classical axioms like [global choice are used by Lean](https://github.com/leanprover/lean4/blob/54c9df4d9aa73c674593841ded4108a801ed9192/src/Init/Prelude.lean#L854-L875) and its standard library - [mathlib - promote classical mathematics]( https://mathlib.org/contribute/values.html#classical-not-constructive).

So Lean proofs related to cryptography what exactly do they tell us about computation - are they describing words about drinking paradoxes and oracles for halting problems? Maybe convoluted C bugs in Lean kernel? Or perhaps something computationally meaningful?

For large AI created proofs for millennium problems: like RH, ... this is even harder to decide.

Agda focuses on constructive mathematics, where if you really want you can still explore classical, strange words [postulating axioms](https://martinescardo.github.io/HoTT-UF-in-Agda-Lecture-Notes/HoTT-UF-Agda.html#summary).

### Curry-Howard is constructive and about FP

All proof assistants rely on [correspondence between types and programs](https://homepages.inf.ed.ac.uk/wadler/papers/frege/frege.pdf). You can add interpretations of those concepts in constructive logic, set theory, homotopy theory and category theory:

| Dependent Types (Agda) | Constructive Logic | Set-theoretic Interpretation | Homotopy Theory |
|---|---|---|---|
| `A : Set` | Proposition | Set | Space |
| `a : A` | Proof | Element | Point |
| [⊥](https://github.com/agda/agda-stdlib/blob/master/src/Data/Empty.agda) | False (⊥) | Empty set | Empty space |
| [⊤](https://github.com/agda/agda-stdlib/blob/master/src/Data/Unit/Base.agda) | True (⊤) | Singleton | Point space |
| [A ⊎ B](https://github.com/agda/agda-stdlib/blob/master/src/Data/Sum/Base.agda) | Disjunction (A ∨ B) | Disjoint union | Coproduct |
| [A × B](https://github.com/agda/agda-stdlib/blob/master/src/Data/Product/Base.agda) | Conjunction (A ∧ B) | Cartesian product | Product space |
| [¬ A](https://github.com/agda/agda-stdlib/blob/master/src/Relation/Nullary/Negation/Core.agda) | Negation |  | Maps into the empty space |
| [Σ A B](https://github.com/agda/agda-stdlib/blob/master/src/Data/Product/Base.agda) | Existential quantification (∃) |  | Total space |
| `A → B` | Implication (A ⇒ B) |  | Function space |
| `(x : A) → B x` | Universal quantification (∀) |  | Space of sections |

there are few interesting details here.

Commonly used operation in set theory (and in Lean proofs) - set union is not there. It does not have nice computational interpretation. Moreover, we use here constructive existence not classical existence without pointing at thing that exists. This suggests **there is something awkward in set theory**.

**Programs in Curry-Howard correspondence are about functional programs** not imperative ones! Actually FP extends into full dependent types to express mathematical theorems e.g. in Agda. This suggest that FP has nice mathematical model - so it is not ad-hoc! **Functional programming it's right model to use for programming languages.**

| FP (Haskell) | FP (Scala) | Dependent FP (Agda) | Constructive Logic | 
|---|---|---|---|
| `a :: Type` | Type `A` | `A : Set` | Proposition |
| `x :: a` | `x: A` | `x : A` | Proof |
| — | — | `B : A → Set` | Predicate |
| — | — | `b : (x : A) → B x` | Conditional proof |
| [Void](https://hackage.haskell.org/package/base/docs/Data-Void.html) | [Nothing](https://www.scala-lang.org/api/3.x/scala/Nothing.html) | [⊥](https://github.com/agda/agda-stdlib/blob/master/src/Data/Empty.agda) | False (⊥) |
| `()` | [Unit](https://www.scala-lang.org/api/3.x/scala/Unit.html) | [⊤](https://github.com/agda/agda-stdlib/blob/master/src/Data/Unit/Base.agda) | True (⊤) |
| [Either a b](https://hackage.haskell.org/package/base/docs/Data-Either.html) | [Either[A, B]](https://www.scala-lang.org/api/3.x/scala/util/Either.html) | [A ⊎ B](https://github.com/agda/agda-stdlib/blob/master/src/Data/Sum/Base.agda) | Disjunction (∨) |
| `(a, b)` | `(A, B)` | [A × B](https://github.com/agda/agda-stdlib/blob/master/src/Data/Product/Base.agda) | Conjunction (∧) |
| `a -> b` | `A => B` | `A → B` | Implication (⇒) |
| `a -> Void` | `A => Nothing` | `¬ A` | Negation (¬) |
| — | — | `Σ A B` | Existential quantification (∃) |
| — | — | `(x : A) → B x` | Universal quantification (∀) |
| [a :~: b](https://hackage.haskell.org/package/base/docs/Data-Type-Equality.html) | [A =:= B](https://www.scala-lang.org/api/3.x/scala/$eq$colon$eq.html) | `x ≡ y` | Equality (=) |

We can extend Curry-Howard correspondence to category theory (Curry-Howard-Lambek isomorphism) and homotopy theory (see [HoTT Book Table 1](https://homotopytypetheory.org/book/) and [Gershom Bazerman blog post](https://comonad.com/reader/2018/computational-quadrinitarianism-curious-correspondences-go-cubical/)) so this approach is very common.

The fact that similar pattern appear in multiple branches of mathematics yet basic building blocks of classical mathematics does not appear there, suggest that **constructive mathematics is better language to express mathematics than set theory and classical logic**!

Moreover, constructive logic (reasoning) and talking about collection of things (element of type) form natural pattern following proot theory approach of introduction rules and elimination rules.

### Ad hoc programming languages vs FP - compilers

Many programming languages are designed around practical needs like simplicity - Python, or performance in Rust. Yet FP languages have nice mathematical models.

This has practical implications. They have nice properties by default.

Let's compare formal verification of toy [FP programming language](https://gist.github.com/dancewithheart/875813fb2e6c9d8d981dc17e72b9a052)
and [toy imperative language in Agda](https://gist.github.com/dancewithheart/4589eb9ef187f68a3875b3ed10bd9c66). Imperative one have additional mutable state and post increment.

We can easily prove some properties, some we do not need to worry in FP language and some does not hold:

| Property | Pure fragment | Mutable fragment |
|---|---|---|
| Compiler correctness | proven | proven |
| Stack safety | by construction | by construction |
| Substitution by equal returned values | proven | disproven |
| Unrestricted addition operand reordering | proven | disproven |
| Substitution by equal state transformations | not neccesary | proven |
| Explicit memory reasoning | not neccesary | required |

So **typed functional programming languages have nice properties by design that we do not formally verify** or test. This matters a lot more when we deal with concurrent state.

# Verify Right Manifesto

## Constructive proofs, extractable to FP (the right way)

I value proofs that type-check, but I value **computational proofs** (**constructive**, can be **converted into functional programs**) more. Proofs extracted into programs you can:

- **understand** what they do in simpler settings; **experiment** with them
- **discover theorems** candidates to prove, using **property-based testing**
- use for **build software** (reduced formal verification effort)
- refactor, domain model - discover **reusable**, **composable** and **elegant** mathematics
- cheaply find **counterexamples** to conjectures

I value the automation and de-duplication that proof assistants offer through tactics, but I value **proofs written as functional programs** that **[communicate ideas](https://www.youtube.com/watch?v=Q6A848_3TwA)** more.

I value the well established foundations, but I value type theoretical approach more:

- **no axioms** can get you very far - **more general** mathematics as it uses fewer assumptions
- avoiding paradoxes from set theory, classical logic
- can be **constructed**
- same language discovered in many branches of mathematics suggesting it [is ubiquitous language in mathematics](https://martinescardo.github.io/HoTT-UF-in-Agda-Lecture-Notes/HoTT-UF-Agda.html#lecturenotes),

## The right tools for software and proof assistants

Proof assistants are software, so they should use the best practices available. I particularly value:

- Languages with strong type systems and well-studied mathematical foundations, such as Haskell, [Scala](https://arxiv.org/abs/1904.07298), [Agda](https://www.cse.chalmers.se/~ulfn/papers/thesis.pdf) and [Plutus](https://homepages.inf.ed.ac.uk/wadler/topics/iohk.html#system-f-in-agda).
- Languages that minimize undefined behavior, memory safety issues and other sources of errors.
- Formal verification of the tools themselves, including certified compilers and formally verified type theory.

Good examples are Agda, written in Haskell, and Idris 2, written in Idris.

## Understanding

Mathematics should be written with readers in mind.

We should aim for elegant mathematics rather than large chunks of code that type-check.

Mathematical constructions should be:

- reusable
- composable
- general
- built around structures with useful properties, such as algebraic laws

Every significant result should have an explanation or tutorial with examples. Constructive proofs allow us to extract and execute these examples.

Proofs and explanations should distinguish between material intended for:

- **Humans:** Reviewed by humans, concise and easy to understand.
- **AI:** Potentially longer, more detailed and easy to search.

AI can be a patient teacher generating examples, and explanations but only when there is human in the loop - that is why software that heavily uses AI for educational purposes is amazing ... when it is well-designed and supervised by great teachers.

## Useful mathematics as a priority

AI amplifies existing cybersecurity problems by making poorly maintained software easier to produce and vulnerabilities easier to discover and exploit.

This makes mathematics that supports the following areas particularly important:

- Cryptography.
- Formal verification of protocols.
- Formal verification of web applications and frameworks.
- Formal verification of parsers and distributed systems.

## Knowledge sharing

We should be free to choose and pursue the mathematics that interests us.

Solving an open problem should not be the only goal. Understanding the proofs and intermediate results, and communicating them to others, matters too.

Mathematics has often been hidden behind paywalls. Opportunities to learn mathematics have been limited by access to universities, academic communities and conferences.

Mathematics should be accessible to everyone willing to spend time understanding it.

Free and open-source software and open learning communities provide good models to follow.

## Respect and kindness

Mathematics writing should have proper **references**:

- acknowledge previous work and attribute the original results
- reference other formalizations
- mention alternative approaches

Instead of dumping AI generated publication / repository with formalization ask around who is working on this - maybe AI was trained or 

# Mathematics as Software isomorphism

If proofs are programs, we should apply what we have learned about developing and maintaining programs to mathematics itself.

The Curry–Howard correspondence tells us that propositions are types and proofs are programs. Proofs do not need to be opaque pieces of code written just to satisfy a proof assistant.

We can apply decades of software engineering experience to writing, maintaining and refactoring proofs.

## Lessons from functional programming

Functional programming uses abstractions from abstract algebra, such as monoids, and category theory, such as functors, monads, arrows, Yoneda lemma, optics. These allow us to write generic, composable and reusable code.

Software problems can be modeled in ways that expose properties and enable property-based testing to check if there are counterexamples to those properties. Including properties useful for cybersecurity and correctness for distributed systems.

Perhaps mathematics should also focus more on constructions with useful properties and make greater use of general results from abstract algebra and category theory.

## Lessons from the AI software crisis

Maintaining large codebases with many low-quality contributions leads to maintainer burnout. Reviewing AI-generated summaries and poorly understood code consumes time and attention.

Cheaply generated code that is difficult to review leads to an accumulation of software that few people understand and that becomes increasingly difficult to maintain and improve.

We should avoid repeating these mistakes in formal mathematics.

## Software engineering and formal mathematics isomorphism

| Software engineering | Formal mathematics |
|---|---|
| unit tests | Examples |
| property-based tests | Lookin for counterexamples |
| refactor: extract a function | refactor: extract a lemma |
| reusable, composable code | elegant mathematical proofs |
| use of libraries | build on previous work |
| link SO answers, blog posts, articles | reference publications |
| use least powerfull typeclass | use the minimal assumptions |
| polymorphic functions | generalized theorems |
| Design patterns and FP abstractions | Category theory and abstract algebra |
| TDD: Red → Green → Refactor | Theorem → Proof → Elegant argument |
| Good documentation, clean, precise | Good tutorials, expositions to mathematics  |
| overload with AI generated code | overload with AI generated Lean  |
| open-source maintainers burnout | mathematicians quiting the field  |
| low, quality unmaintained software | abandoned, not formalized, attributed Lean  |
| open source, free software | accessible, mathematics  |
| AI generated software slop | AI generated mathematical publications  |
| spending money on tokens not programmers | spending money on open problems not on ???  |

# Lightning a candle - collaborative formal verification against AI-supported attacks

A way forward form AI-slop in mathematics could be porting Lean code into constructive mathematics in Agda and use FP techniques for refactoring to uncover elegant mathematics. Mined Agda code could be used by mathematicians to detect problems in their work, perhaps connect results to accelerate their work. This would give us opportunity to influence how code is organized by experts in given field.

Growing constructive, refactored mathematics can be used to develop formally verified software components, especially for cryptography and internet facing applications: web applications, network protocols.

When new progress in formal verification will happen, new constructive proofs will be obtained and formal verification can uncover faster / more optimized algorithms or better understanding of correctness / security guarantees.

Similarly, developments in software security like [OWASP Top 10](https://owasp.org/projects/top-ten) recommendations, could be reviewed and turned into better properties encoded in formal verification to protect against new attacks.

Perhaps a way forward is to try our best to focus on useful, meaningful constructive mathematics
especially supporting defensive cryptography and software security. Since there is a lot of mathematics formalized in Lean, those could be ported into Agda focusing on constructive way and improve formal verification techniques for software!

We could If we would have software components develop based on such formal verified proofs, perhaps extracted from real proofs as Dependent Types are extension of functional programming - see [agda2hs](https://github.com/agda/agda2hs), [agda2scala](https://github.com/verify-right/agda2scala).

If that was done collectively, by many people working on proofs in Agda and improving formal verification could contribute and contributed into single place.

If we could make it work as pipeline so mathematical improvements would be propagated or pulled by existing web frameworks, web servers, network facing applications and updated as development got created.

We would flip the tide as we would have collective effort working on defensive side, hence anyone (human or AI-agent) who can develop improvement would increase security / defensive side. Attackers would be in minority.

![Collaborative pipeline](../img/secure-pipeline.svg)

My humble attempt to make this happen in here: https://github.com/verify-right. I am porting arithmetic tensor geometry framework, and attempt to port parts of Riemann Hypothesis proof - the constructive parts.

Mathematics there is contributed back to formally verified cryptography and web apps templates.
I got some customizations of Agda to make it happen, they are gradually being contributed back: https://github.com/agda/agda/pull/8995. Similarly tooling that was used to atomate development of Agda proofs like: [wasabi315/aegle](https://github.com/wasabi315/aegle/pulls?q=is%3Apr+author%3Adancewithheart).

Results are also ported back to Lean libraries: https://github.com/z-tech/z-lean/pull/34, https://github.com/VerifiedQC/Lean-QEC/pull/40.
