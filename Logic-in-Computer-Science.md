# 🤖 Course 3: Logic in Computer Science

## Overview
Teaches mathematical logic as applied to computing — **propositional** and **predicate logic**, proof techniques, logical reasoning, and formal verification.  
It’s the backbone for understanding algorithms, AI reasoning, and programming semantics.

## Prerequisites
- Discrete Mathematics  
- Basic Set Theory  
- Mathematical Reasoning  

## Core Topics
- Propositional and predicate logic  
- Truth tables and inference rules  
- Soundness and completeness  
- Automata theory introduction  
- Formal proofs and logical programming  

## Recommended Resources
- [Logic for Computer Scientists – Uwe Schöning (PDF)](https://tinman.cs.gsu.edu/~raj/8710/f16/UweSchoning/UweSchoningBook.pdf)  
- [Lecture Notes – Logic in Computer Science: Modelling and Reasoning](https://logicincs.github.io/notes_pl.pdf)

## Common Challenges & How to Handle Them

| Challenge | Strategy |
|---|---|
| Abstract notation confusion | Translate logic into English sentences |
| Struggling with proofs | Practice short proofs daily; use visual truth tables |
| Losing motivation | Relate topics to AI and programming logic |


---

## How to Use This File
- Read Overview and Core Topics, then follow the Weekly Roadmap.
- Practice a few exercises daily; short, frequent sessions work best for logic.
- Use Labs as guided practice; attempt proofs before checking solutions.

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Core Topics](#core-topics)
- [Recommended Resources](#recommended-resources)
- [Common Challenges & How to Handle Them](#common-challenges--how-to-handle-them)
- [Learning Outcomes](#learning-outcomes)
- [Weekly Roadmap](#weekly-roadmap)
- [Labs and Exercises](#labs-and-exercises)
- [Proof Techniques Cheatsheet](#proof-techniques-cheatsheet)
- [FAQ](#faq)
- [Glossary](#glossary)
- [Contributing](#contributing)

## Learning Outcomes
By the end you can:
- Translate English statements into propositional/predicate logic.
- Construct truth tables and test arguments for validity.
- Apply direct, contrapositive, contradiction, and induction proofs.
- Understand soundness/completeness at a high level.
- Recognize connections to automata and program correctness.

## Weekly Roadmap
- Week 1: Propositional syntax/semantics, connectives, truth tables.
- Week 2: Logical equivalence, normal forms (CNF/DNF), inference rules.
- Week 3: Predicate logic: quantifiers, domains, nested quantifiers.
- Week 4: Proof methods I: direct, contrapositive, contradiction.
- Week 5: Proof methods II: induction (weak/strong), structural induction.
- Week 6: Resolution, unification (intro), logic programming ideas.
- Week 7: Applications: specification, Hoare triples snapshot.
- Week 8: Review, mixed exercises, exam strategies.

## Labs and Exercises
- Lab 1: Build truth tables for 5 formulas; identify tautologies/contradictions.
- Lab 2: Transform to CNF/DNF; use De Morgan and distributive laws.
- Lab 3: Quantifier negation practice; domain pitfalls.
- Lab 4: Write and check simple proofs; peer review with a rubric.

Example truth table snippet:

```
p → q  ≡  ¬p ∨ q
p q | p→q | ¬p | ¬p∨q
0 0 |  1  |  1 |  1
0 1 |  1  |  1 |  1
1 0 |  0  |  0 |  0
1 1 |  1  |  0 |  1
```

## Proof Techniques Cheatsheet
- Direct proof: Assume premises; derive conclusion linearly.
- Contrapositive: Prove ¬Q → ¬P when goal is P → Q.
- Contradiction: Assume P and ¬Q; derive contradiction.
- Induction: Base case + inductive step (assume n, prove n+1).

## FAQ
- Q: Do I need to memorize all equivalences?
  A: Memorize a small core (De Morgan, implication, double negation); derive others.
- Q: I get stuck writing proofs.
  A: Work backwards from the goal and forwards from premises; meet in the middle.

## Glossary
- Tautology: Formula true under all valuations.
- Entailment (⊨): All models of premises are models of conclusion.
- Validity: No counterexample exists to the argument form.
- Quantifier: ∀ (for all), ∃ (there exists).

## Contributing
Add exercise sets or short proof examples. Ensure symbols render in plain text as above.

> Last updated: 2025-11-12
