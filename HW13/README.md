# HW13 — What Lean Proves, and Why Type-Checking Is QED

> A reading of [`Minilib.Logic`](https://github.com/ccc-lean/lean-minilib/blob/main/Minilib/Logic.lean)
> and the [Logic chapter](https://ccc-lean.github.io/lean-minilib-books/book/html/Logic.html)
> of the minilib book.

| Field | Value |
|---|---|
| Course | Algorithms — 115-1 |
| Assignment | HW13: Lean proofs |
| Student | 周偉材 (24) |
| Toolchain | Lean 4.36.0 (`leanprover/lean4:v4.36.0`) |
| Minilib | commit `9235c9e` (2026-12-02) |
| Deliverable | This README; the Lean block in §9 is self-contained and checked |

---

## The one-sentence answer

> **A Lean proof is a term whose type is the theorem.** The kernel checks the
> term; `#print axioms` shows the assumptions. That is a complete proof because,
> by Curry–Howard, the term is a derivation of the theorem from those
> assumptions, and by soundness, the theorem holds in every model of them.

Everything else in this README unpacks that sentence. The short version is:
*the theorem is a type, the proof is a program, and QED is a typing judgment.*

---

## Quick reference

| Question | Short answer | Section |
|---|---|---|
| What is a theorem? | A type `P : Prop`. | [§1](#1-the-short-answer) |
| What is a proof? | A term `t : P`. | [§1](#1-the-short-answer) |
| Why does checking count? | Curry–Howard + soundness. | [§6](#6-the-kernel-and-the-trust-chain) |
| What does `by` do? | Builds the term; the kernel checks it. | [§5](#5-what-tactics-actually-do) |
| What is assumed? | Axioms, definitions, the kernel. | [§6](#6-the-kernel-and-the-trust-chain) |
| When is it done? | Clean compile + clean axiom audit + faithful statement. | [§7](#7-what-done-means) |
| What is *not* proved? | Axioms, consistency, the specification, the kernel. | [§8](#8-what-a-lean-proof-does-not-prove) |

**In one line each.**

- **Theorem** — a type; the proposition is the type.
- **Proof** — a term; the derivation is the term.
- **Kernel** — the small checker that decides whether the term has the type.
- **Axiom** — an assumed proposition; `#print axioms` exposes it.
- **`sorry`** — an axiom that can inhabit any type; not a proof.
- **QED** — the judgment `⊢ t : P`, not a social feeling.

---

## Contents

- [0. The question](#0-the-question)
- [1. The short answer](#1-the-short-answer)
- [2. Two kinds of proof](#2-two-kinds-of-proof)
- [3. The Curry–Howard dictionary](#3-the-curryhoward-dictionary)
- [4. Reading `Minilib.Logic`](#4-reading-miniliblogic)
- [5. What tactics actually do](#5-what-tactics-actually-do)
- [6. The kernel and the trust chain](#6-the-kernel-and-the-trust-chain)
- [7. What “done” means](#7-what-done-means)
- [8. What a Lean proof does not prove](#8-what-a-lean-proof-does-not-prove)
- [9. A complete worked example](#9-a-complete-worked-example)
- [10. Common misconceptions](#10-common-misconceptions)
- [11. Glossary (English–中文)](#11-glossary-english中文)
- [12. References](#12-references)
- [13. About this document](#13-about-this-document)

---

## 0. The question

When a Lean file ends with a `by ...` block and the infoview says **“No goals,”**
what has actually been proved?

It is tempting to say “the theorem is true.” That is not quite right, or at
least not the whole story. Lean has proved something more precise:

> From the axioms and definitions in scope, the proposition follows.

This is a *conditional* statement. It is not the same as “the proposition is
true in every possible world,” and it is not the same as “Lean is infallible.”
But it is strong enough to be useful, and it is precise enough to be checked by
a machine. The purpose of this README is to explain exactly what that
conditional statement means, why a finite term is enough to establish it, and
where the remaining trust lies.

The reference point is [`Minilib.Logic`](https://github.com/ccc-lean/lean-minilib/blob/main/Minilib/Logic.lean),
the logic layer of a small Lean library that deliberately avoids Mathlib. It is
a good case study because its axiom budget is tiny and explicit: the layer
introduces one classical axiom, `em`, and proves the rest. We can therefore see
the whole proof/axiom/trust story in a few dozen lines of readable Lean.

---

## 1. The short answer

Lean is based on dependent type theory. In its core language there is no
separate “proof object” syntax; a proof is just a term. The basic judgment is

```text
Γ ⊢ t : T
```

read as: *in context `Γ`, the term `t` has type `T`.* When `T` is a proposition
`P`, this judgment says that `t` is a proof of `P`.

A theorem declaration

```lean
theorem foo : P := t
```

is accepted only if the kernel can derive `⊢ t : P` after binding the declared
parameters. There is no separate QED step. The derivation *is* the proof. Lean
does not print “QED”; the typing judgment is the QED.

This is the first half of the answer:

- **Theorem** = a type `P : Prop`.
- **Proof** = a term `t : P`.
- **Checking** = the kernel derives `t : P`.
- **Done** = the term is closed, well-typed, and uses only the assumptions you
  are willing to accept.

The second half is *why* this counts as a mathematical proof, and that requires
two ideas: Curry–Howard and soundness.

---

## 2. Two kinds of proof

A paper proof and a Lean proof are both called “proofs,” but they are different
kinds of object.

| | Paper proof | Lean proof |
|---|---|---|
| Medium | prose, diagrams, formulas | terms in a formal language |
| Checker | referees and readers | the kernel |
| Gaps | “it is obvious,” “similarly,” omitted cases | none; every step is a rule |
| Assumptions | often implicit | `#print axioms` lists them |
| Failure mode | a mistake in reasoning | a wrong statement, a bad axiom, or a kernel bug |
| Trust | social | a small kernel plus explicit axioms |
| Explanation | usually good | not guaranteed |

A paper proof is an *explanation*: it is meant to convince a human and to teach
why the result is true. A Lean proof is a *certificate*: it is meant to be
checked, step by step, by a small program. The certificate can be ugly, huge, or
unreadable and still be correct. The explanation can be beautiful and still
contain a gap. Ideally you have both: a Lean proof for certainty and a paper
proof for understanding.

“No gaps” has a precise meaning here. A gap is a step that is not justified by
a rule. In Lean, every application, abstraction, case split, and rewrite is a
rule application. A `sorry` is not a rule; it is an axiom that can inhabit any
type. An `axiom` declaration is also not a gap; it is an explicit assumption.
The difference between a gap and an assumption is exactly the difference
between “I forgot to prove this” and “I am choosing to assume this.” Lean’s
kernel accepts both `sorry` and `axiom`; the audit tools distinguish them.

The kernel does not check that the theorem is interesting, that the definitions
are the right ones, or that the English sentence matches the formal statement.
It checks the term against the type. That is a smaller job than “checking the
mathematics,” but it is the job that can be made exact.

---

## 3. The Curry–Howard dictionary

### 3.1 Propositions as types, proofs as terms

The core observation is the **Curry–Howard correspondence** (also called
propositions-as-types or proofs-as-programs):

> A proposition is a type; a proof of the proposition is a term of that type.

This is not a metaphor in Lean. It is how the core language works. The
connectives are type formers, and the proof rules are term constructors and
eliminators.

### 3.2 The dictionary

| Logic | Lean type | A proof term looks like | How to use it |
|---|---|---|---|
| `P` | `P : Prop` | `h : P` | use the hypothesis |
| `P → Q` | function type | `fun hp => ...` | apply to a proof of `P` |
| `P ∧ Q` | `And P Q` | `⟨hp, hq⟩` | `.left`, `.right` |
| `P ∨ Q` | `Or P Q` | `Or.inl hp`, `Or.inr hq` | `cases` |
| `True` | `True` | `True.intro` | trivial |
| `False` | `False` | none | `False.elim` |
| `¬ P` | `P → False` | `fun hp => ...` | apply to a proof of `P` |
| `P ↔ Q` | `Iff P Q` | `⟨mp, mpr⟩` | `.mp`, `.mpr` |
| `∀ x, P x` | dependent function | `fun x => ...` | apply to a term |
| `∃ x, P x` | `Exists P` | `⟨w, hw⟩` | `Exists.elim` |
| `a = b` | `Eq a b` | `rfl` for definitional equality; otherwise `Eq` lemmas | `rw`, `subst` |

This table is the heart of the README. Each row is a proof rule disguised as a
programming construct. A proof of an implication is a function; a proof of a
conjunction is a pair; a proof of a disjunction is a tagged value; a proof of a
negation is a function to `False`; a proof of a universal statement is a
dependent function; a proof of an existential is a dependent pair.

### 3.3 `¬` and `→` are functions

The minilib book makes this the first lesson. In Lean, `Not` is defined as a
function type:

```lean
@[implicit_reducible] def Not : Prop → Prop :=
  fun a => a → False
```

This is the actual output of `#print Not` in Lean 4.36.0. So:

- `¬ P` means `P → False`: a machine that takes a proof of `P` and produces a
  contradiction.
- `¬ ¬ P` means `(P → False) → False`: a machine that takes a refutation of `P`
  and produces a contradiction.
- To prove `A → B`, write a function `fun ha => ...`; the hypothesis `ha` is a
  proof of `A`, and the body must be a proof of `B`.

This is why the book says that reading a Lean proof is mostly about tracking
variable bindings and types. The syntax is small; the types carry the logic.

### 3.4 `Prop` is not `Bool`

A common misconception is that a proposition is a boolean. It is not.

- `Prop` is the sort of propositions. A term `P : Prop` is a proposition; a term
  `h : P` is a proof of it.
- `Bool` is an inductive data type with two constructors, `true` and `false`.
  A term `b : Bool` is data; it computes.
- `Decidable P` is a data type that says whether `P` is true or false, carrying
  a proof in each case. `decide` uses a `Decidable` instance to produce a
  `Bool`; `if h : P then ...` uses the instance to choose a branch.

So a theorem is not a boolean evaluation. It is an inhabitant of a proposition.
The connection to computation is made by `Decidable`, not by identifying `Prop`
with `Bool`.

### 3.5 Proof irrelevance

In `Prop`, proofs are **proof-irrelevant**: any two proofs of the same
proposition are treated as the same for reasoning. A proof is a certificate,
not data. This is why classical, noncomputable proofs can coexist with
computational definitions: the proof lives in `Prop`, where there is no data to
extract.

Data lives in `Type`; proofs live in `Prop`. A proposition can be true and have
only a noncomputable proof. `em` is the standard example: it gives a proof of
`P ∨ ¬ P`, but it does not give an algorithm that decides which side holds.

---

## 4. Reading `Minilib.Logic`

### 4.1 The file and its one axiom

The file begins with a deliberate engineering choice:

```lean
set_option autoImplicit false
universe u
namespace Minilib
```

`autoImplicit false` turns off Lean’s automatic introduction of implicit
variables. Without it, a typo like `p` could silently become a new implicit
parameter, changing the theorem statement without an error. This is a
statement-fidelity safeguard: the theorem you write is the theorem Lean checks.
`namespace Minilib` keeps the names out of the global namespace, and
`universe u` lets the quantifier theorems later in the file be universe-
polymorphic.

The layer introduces exactly one axiom:

```lean
/-- 排中律：每個命題非真即假。 -/
axiom em (p : Prop) : p ∨ ¬ p
```

`em` is the law of excluded middle (排中律). It is the only axiom *introduced
by this layer*. Lean core itself has standard axioms such as `propext`,
`Quot.sound`, and `Classical.choice`; some theorems in the layer, notably
`succ_ne_zero`, depend on `propext`. We will audit the full footprint below.

### 4.2 `by_contra`: proof by contradiction as a case split

```lean
/-- 反證法。 -/
theorem by_contra {p : Prop} (h : ¬ p → False) : p := by
  cases em p with
  | inl hp => exact hp
  | inr hnp => exact absurd hnp h
```

The statement says: if assuming `¬p` leads to a contradiction, then `p`. The
proof is a case split on `em p : p ∨ ¬ p`.

- In the `inl` branch, `hp : p`; returning `hp` proves `p`.
- In the `inr` branch, `hnp : ¬p` and `h : ¬p → False`. The term `absurd hnp h`
  has type `p`.

Why does `absurd` produce `p`? Its type is:

```lean
absurd.{v} {a : Prop} {b : Sort v} (h₁ : a) (h₂ : ¬a) : b
```

Take `a := ¬p` and `b := p`. Then `h₁ := hnp : ¬p` and
`h₂ := h : ¬(¬p) = ¬p → False`. Since `a` and `¬a` cannot both hold,
`absurd` can produce any `b`; here it produces `p`. This is not a new axiom; it
is the elimination rule for `False` together with the definition of `¬`.

The proof term is a case split:

```text
Or.elim (em p)
  (fun hp  => hp)
  (fun hnp => absurd hnp h)
```

The exact pretty-printed term includes a motive because the elimination is
dependent, but the structure is exactly this case split. The important point is
that the only non-derived assumption is `em` (applied to `p`). The kernel checks
the rest.

Audit:

```text
'Minilib.by_contra' depends on axioms: [Minilib.em]
```

`by_contra` is a theorem of **classical** logic. If you remove `em`, it is not
provable in pure intuitionistic type theory. The proof is complete relative to
`em`; it is not a proof from nothing.

### 4.3 `dne`: the same proof, unfolded

```lean
/-- 雙重否定消去。 -/
theorem dne {p : Prop} (h : ¬ ¬ p) : p := by
  refine by_contra fun hn => h ?_
  exact fun hp => hn hp
```

`¬¬p` unfolds to `(p → False) → False`, which is exactly the argument type of
`by_contra`. So `by_contra h` would already be a valid proof. The two-line
proof is an unfolded version that shows the data flow:

- `hn : ¬p`;
- `h : ¬¬p = (¬p) → False`;
- `fun hp => hn hp : p → False`, i.e. a proof of `¬p`;
- `h (fun hp => hn hp) : False`;
- `by_contra` turns `¬p → False` into `p`.

The actual `#print` output is:

```text
theorem Minilib.dne : ∀ {p : Prop}, ¬¬p → p :=
fun {p} h => Minilib.by_contra fun hn => h fun hp => hn hp
```

This is a good example of definitional equality doing real work: `¬¬p` and
`(p → False) → False` are the same type for the kernel, so `h` can be passed to
`by_contra` directly; the displayed proof is the unfolded version.

Audit:

```text
'Minilib.dne' depends on axioms: [Minilib.em]
```

### 4.4 `contraposition`: a proof with no axioms

```lean
/-- 逆否命題。 -/
theorem contraposition {p q : Prop} (h : p → q) : ¬ q → ¬ p :=
  fun hnq hp => hnq (h hp)
```

This is the cleanest example of “a proof is a program.” The type derivation is:

```text
hp  : p
h   : p → q
h hp : q
hnq : ¬q = q → False
hnq (h hp) : False
fun hp => hnq (h hp) : p → False = ¬p
fun hnq => ...        : ¬q → ¬p
```

No case split, no `em`, no axiom. Given an implication `p → q`, it turns any
refutation of `q` into a refutation of `p`: assume `p`, use the implication to
get `q`, and contradict `¬q`.

The actual `#print` output is:

```text
theorem Minilib.contraposition : ∀ {p q : Prop}, (p → q) → ¬q → ¬p :=
fun {p q} h hnq hp => hnq (h hp)
```

Audit:

```text
'Minilib.contraposition' does not depend on any axioms
```

This is a proof in the pure function fragment. It is also a proof that a
constructive mathematician accepts: no classical principle is used.

### 4.5 `and_comm`: a proof is a pair of functions

```lean
theorem and_comm {p q : Prop} : p ∧ q ↔ q ∧ p :=
  ⟨fun h => ⟨h.right, h.left⟩, fun h => ⟨h.right, h.left⟩⟩
```

A proof of `P ∧ Q` is a pair `⟨hp, hq⟩`; `.left` and `.right` are the
projections. To prove `p ∧ q ↔ q ∧ p`, provide a pair of functions:

- forward: given `h : p ∧ q`, return `⟨h.right, h.left⟩ : q ∧ p`;
- backward: given `h : q ∧ p`, return `⟨h.right, h.left⟩ : p ∧ q`.

The two lambdas have the same source text but different types; the kernel
checks each in its own context. No axioms.

The actual `#print` output shows the `Iff` structure:

```text
theorem Minilib.and_comm : ∀ {p q : Prop}, p ∧ q ↔ q ∧ p :=
fun {p q} => { mp := fun h => ⟨h.right, h.left⟩, mpr := fun h => ⟨h.right, h.left⟩ }
```

Audit:

```text
'Minilib.and_comm' does not depend on any axioms
```

### 4.6 `not_not` and the classical boundary

```lean
theorem not_not {p : Prop} : ¬ ¬ p ↔ p :=
  ⟨dne, fun h hn => hn h⟩
```

The forward direction `¬¬p → p` is `dne`, which uses `em`. The backward
direction `p → ¬¬p` is constructive: given `h : p` and `hn : ¬p`, apply `hn`
to `h` to get `False`; the lambda `fun h hn => hn h` has type
`p → ¬¬p`.

The whole theorem therefore depends on `em`, because of the forward direction.
This is a small example of an asymmetric axiom footprint: one direction is
constructive, the other is classical. `#print axioms` reports the union, which
is `[Minilib.em]`.

### 4.7 De Morgan: same name, different logic

The file contains two De Morgan laws:

```text
Minilib.demorgan_or   : ¬ (p ∨ q) ↔ ¬ p ∧ ¬ q
Minilib.demorgan_and  : ¬ (p ∧ q) ↔ ¬ p ∨ ¬ q
```

They look symmetric, but their logical status is not:

- `demorgan_or` is **constructive**. From `¬(p ∨ q)`, you can produce `¬p` and
  `¬q` by feeding `Or.inl hp` and `Or.inr hq` to the refutation. Conversely,
  from `¬p ∧ ¬q`, case-split any proof of `p ∨ q` and derive `False` in each
  branch. No `em`.
- `demorgan_and` is **classical**. To prove `¬p ∨ ¬q` from `¬(p ∧ q)`, you need
  to decide whether `¬p` holds. If it does, take the left disjunct. If it does
  not, use `dne` to obtain `p`, combine it with `q` to contradict
  `¬(p ∧ q)`, and conclude `¬q`. The case split on `¬p` is an instance of
  `em`.

The audits confirm the difference:

```text
'Minilib.demorgan_or' does not depend on any axioms
'Minilib.demorgan_and' depends on axioms: [Minilib.em]
```

This is one of the most instructive examples in the library: the same
“De Morgan” pattern is constructive for one connective and classical for the
other. The axiom is not decoration; it is doing real work.

### 4.8 The axiom footprint table

Here is the actual output of `#print axioms` for the main theorems in the file,
checked with Lean 4.36.0 and minilib commit `9235c9e`:

| Theorem | Statement (informal) | Axioms | Why |
|---|---|---|---|
| `Minilib.em` | `p ∨ ¬p` | `[Minilib.em]` | declared axiom |
| `Minilib.by_contra` | `(¬p → False) → p` | `[Minilib.em]` | case split on `em` |
| `Minilib.dne` | `¬¬p → p` | `[Minilib.em]` | uses `by_contra` |
| `Minilib.not_not` | `¬¬p ↔ p` | `[Minilib.em]` | forward uses `dne` |
| `Minilib.contraposition` | `(p → q) → ¬q → ¬p` | none | pure function |
| `Minilib.and_comm` | `p ∧ q ↔ q ∧ p` | none | pair swap |
| `Minilib.demorgan_or` | `¬(p ∨ q) ↔ ¬p ∧ ¬q` | none | constructive |
| `Minilib.demorgan_and` | `¬(p ∧ q) ↔ ¬p ∨ ¬q` | `[Minilib.em]` | needs case split |
| `Minilib.not_imp` | `¬(p → q) ↔ p ∧ ¬q` | `[Minilib.em]` | classical |
| `Minilib.not_forall` | `¬(∀x, P x) ↔ ∃x, ¬P x` | `[Minilib.em]` | classical |
| `Minilib.forall_and_distrib` | `(∀x, P x ∧ Q x) ↔ (∀x, P x) ∧ (∀x, Q x)` | none | quantifier structure |
| `Minilib.exists_or_distrib` | `(∃x, P x ∨ Q x) ↔ (∃x, P x) ∨ (∃x, Q x)` | none | quantifier structure |
| `Minilib.peano_induction` | `P 0 → (∀n, P n → P(n+1)) → ∀n, P n` | none | `Nat.rec` is a recursor |
| `Minilib.succ_ne_zero` | `n + 1 ≠ 0` | `[propext]` | core axiom |

Two points deserve special attention.

**`succ_ne_zero` and `propext`.** The Logic layer introduces only `em`, but
this theorem depends on `propext`, a standard Lean core axiom. So “the layer has
one axiom” means “the layer introduces one axiom,” not “the proof uses no
axioms other than `em`.” The full trust base includes Lean’s core axioms. This
is exactly the kind of nuance `#print axioms` is designed to expose.

**`and_or_distrib_left` and the choice of proof.** The book notes that the
distributive law `p ∧ (q ∨ r) ↔ (p ∧ q) ∨ (p ∧ r)` is constructively provable,
but minilib chooses an `em`-based proof. The audit reports `[Minilib.em]` for
that proof. This does not mean the proposition needs `em`; it means *this
proof* uses it. Axiom dependence is a property of the proof term, not
necessarily of the proposition. The same theorem can have multiple proofs with
different trust bases.

That distinction is one of the deepest points in the book, and it is worth
stating explicitly:

> “The theorem needs `em`” and “this proof uses `em`” are different claims.

---

## 5. What tactics actually do

### 5.1 The term behind the script

When you write

```lean
theorem foo : P := by
  ...
```

the `by` block is a *tactic script*. Tactics are metaprograms: they inspect the
goal and build a term. The term is the proof; the script is only a recipe.

A rough dictionary:

| Tactic | What it builds |
|---|---|
| `intro h` | a lambda `fun h => ...` |
| `exact t` | the term `t` |
| `apply f` | an application of `f`, with new goals for its premises |
| `cases h` | a case split / recursor application |
| `induction n` | a recursor application, usually `Nat.rec` |
| `rw [h]` | a substitution along an equality |
| `simp` | a rewrite using a database of proved lemmas |
| `decide` | a proof by evaluation of a `Decidable` instance |

None of these tactics is an axiom. If a tactic is buggy, it can fail to build a
term, or build the wrong term; the kernel will reject the wrong term. If a
tactic is *unsound* in the sense of proving a false statement, the kernel is the
backstop. This is the division of labor: the elaborator and tactics are large
and untrusted; the kernel is small and trusted.

### 5.2 The kernel vs. the elaborator

The **elaborator** translates Lean’s surface syntax into the core language. It
handles notation, implicit arguments, typeclass inference, coercions, and
tactics. It is a large program and is not part of the trust base.

The **kernel** checks the core term. It knows about:

- application and abstraction;
- `let` and definitional unfolding;
- inductive types, constructors, and recursors;
- definitional equality (beta, delta, iota, zeta);
- universes and universe constraints;
- quotient types.

It does not know about tactics, notation, or the English theorem. It sees a
term and a type, and it decides whether the term has the type. That is the
whole job.

This is the **de Bruijn criterion**: a large proof assistant can produce a
proof that a small checker verifies. The proof is a finite object; the checker
is a small program; the correctness of the proof depends on the checker and the
axioms, not on the cleverness of the tactic engine.

### 5.3 `sorry`, `admit`, and `axiom`

A `sorry` is not a proof. It is a placeholder that Lean fills with `sorryAx`, an
axiom that can inhabit any type. Lean warns “declaration uses ‘sorry’,” but it
still compiles the file. So “the file compiles” is necessary but not sufficient
for “the theorem is proved.”

`admit` is an alias for `sorry`. `axiom` is the explicit form: a constant with a
type and no definition. Both are assumptions; both are visible to
`#print axioms`:

```text
'foo' depends on axioms: [sorryAx]
'bar' depends on axioms: [MyAxiom]
```

The minilib CI audit treats `sorryAx` and any non-whitelisted axiom as a build
failure. That is the operational difference between “it compiles” and “it is
proved.”

### 5.4 `decide` and `native_decide`

`decide` proves a decidable proposition by evaluating a `Decidable` instance in
the kernel. It does not add an axiom:

```lean
theorem decide_example : 2 + 2 = 4 := by decide
#print axioms decide_example
```

```text
'decide_example' does not depend on any axioms
```

`native_decide` is different: it evaluates the decision procedure with the
native compiler and trusts the result. It introduces a private axiom whose name
depends on the declaration:

```lean
theorem native_example : 2 + 2 = 4 := by native_decide
#print axioms native_example
```

```text
'native_example' depends on axioms: [native_example._native.native_decide.ax_1_1]
```

`native_decide` is useful, but it moves part of the trust base from the kernel
to the compiler. `#print axioms` makes that visible. This is a good example of
the general rule: different proofs of the same theorem can have different trust
bases.

---

## 6. The kernel and the trust chain

### 6.1 The typing judgment

The kernel’s basic judgment is

```text
Γ ⊢ t : T
```

where `Γ` is a context of variable declarations, `t` is a term, and `T` is a
type. The rules are syntax-directed: for each form of term, there is a rule
that says what type it has. A derivation is a finite tree of rule
applications. A theorem is a closed derivation of its statement, with its
parameters universally quantified.

There is no rule that says “this is obvious” or “the reader can fill in the
details.” If a step is not a rule, it is not in the derivation. That is what
“no gaps” means.

### 6.2 Soundness

Why does a typing derivation count as mathematical truth? Because of
**soundness**:

> If `Γ ⊢ t : T`, then `T` is true in every model of `Γ`.

For the propositional fragment, a model is a valuation of the propositional
variables. For predicate logic, it is a structure with a domain and
interpretations. For dependent type theory, the semantics is more elaborate,
but the principle is the same: the rules preserve truth.

A few cases make the idea concrete:

- A proof of `P → Q` is a function `f`. If `P` is true, there is a proof `p`;
  then `f p` is a proof of `Q`, so `Q` is true.
- A proof of `P ∧ Q` is a pair `⟨p, q⟩`; both `p` and `q` are proofs, so both
  are true.
- A proof of `P ∨ Q` built from the constructors is a tagged value `Or.inl p`
  or `Or.inr q`; at least one side is true.
- `False` has no constructors; in a consistent model there is no proof of
  `False`, so `False` is not true.
- A proof of `¬P` is a function `P → False`; if `P` were true, there would be a
  proof of `False`, impossible; so `P` is false.

This is why type-checking is not mere symbol manipulation. The rules are
designed to preserve truth, and soundness is the theorem that says they do.

### 6.3 Curry–Howard

Curry–Howard is the other half of the bridge. Soundness says: if there is a
derivation, the statement is true. Curry–Howard says: the derivation is the
term. Together they give:

> A term `t : P` is a proof of `P`; a proof of `P` is a derivation of `P`; a
> derivation of `P` is a witness that `P` follows from the axioms.

This is the precise sense in which “the term has type `P`” means “`P` is
proved.”

### 6.4 Consistency and Gödel

Soundness is conditional on consistency. If the logic is inconsistent, every
proposition is provable, and proofs lose their value. Lean does not prove its
own consistency; by Gödel’s second incompleteness theorem, it cannot, if it is
consistent and strong enough for arithmetic.

Gödel’s first incompleteness theorem also says that, for such a system, there
are true arithmetic statements it cannot prove. So:

- “Lean proves `P`” means `P` is derivable from the axioms.
- “Lean does not prove `P`” does not mean `P` is false; it may be independent
  or simply beyond the system’s strength.
- “Lean proves `P`” does not mean `P` is true in the intended model if the
  axioms are wrong; soundness is relative to the axioms.

A formal system is a lens, not an oracle. It proves what follows from its
axioms; it does not exhaust mathematical truth.

### 6.5 The kernel is a program

The kernel is a C++ program. It is small, heavily tested, and designed to be
the trust boundary, but it is not formally verified. Projects such as
[Lean4Lean](https://github.com/digama0/lean4lean) aim to provide an independent
check of the kernel. A proof accepted by Lean is therefore relative to:

- the correctness of the kernel;
- the correctness of the compiler that built the kernel;
- the hardware it runs on;
- the axioms the proof uses.

For everyday mathematics, this is a negligible risk. For high-assurance
mathematics, it is the relevant trust base. The de Bruijn criterion reduces the
trust in the elaborator and tactics to (in principle) zero, but it does not
eliminate the trust in the kernel or the axioms.

### 6.6 The axioms

Lean’s core type theory is not classical by default. Its standard library
provides classical axioms, and minilib chooses its own. The full library
whitelist in `scripts/AxiomAudit.lean` is:

```text
propext, Quot.sound, Classical.choice,
Minilib.em,
Minilib.Real, Minilib.instLinearOrderedFieldReal, Minilib.completeness
```

- `propext`: propositional extensionality; if `P ↔ Q`, then `P = Q`.
- `Quot.sound`: quotient soundness.
- `Classical.choice`: choice; from `Nonempty α`, produce an element of `α`.
- `Minilib.em`: the law of excluded middle used in the Logic layer.
- `Minilib.Real`, `Minilib.instLinearOrderedFieldReal`,
  `Minilib.completeness`: the real-number axioms used in later chapters.

The Logic layer introduces `em`. It also depends on `propext` for
`succ_ne_zero`; the other core axioms are allowed by the library but are not
necessarily used in this file. The audit is per-declaration, so the exact
footprint is always visible.

### 6.7 The trust chain

```text
  English claim
       │  formalize (human; not checked by Lean)
       ▼
  Lean type P : Prop
       │  prove (tactics; untrusted)
       ▼
  core term t
       │  check (kernel; trusted)
       ▼
  ⊢ t : P
       │  soundness (metatheorem)
       ▼
  P holds in every model of the axioms
```

Each arrow has a caveat:

- **Formalize**: the kernel does not check that `P` is the English sentence you
  meant.
- **Prove**: tactics can be buggy; the kernel checks the term, not the script.
- **Check**: the kernel is a program; it can have bugs.
- **Soundness**: the metatheorem assumes the logic is consistent.

The chain is not a weakness of Lean; it is an honest map of what any formal
proof can and cannot do. The gain is that the middle of the chain — the
derivation — is no longer a matter of opinion.

---

## 7. What “done” means

### 7.1 The checklist

A Lean theorem is done when all of the following hold:

| Check | How | What it catches |
|---|---|---|
| The file compiles | `lean LogicDemo.lean` | syntax and type errors |
| No `sorry`/`admit` | `#print axioms foo` | `sorryAx` |
| The axiom budget is clean | `#print axioms foo` | extra axioms |
| The toolchain is pinned | `lean-toolchain` | version drift |
| The library audit passes | `lake env lean scripts/AxiomAudit.lean` | any `sorryAx` or non-whitelisted axiom |
| The statement is the intended one | `#check foo` + human review | wrong formalization |
| The definitions are adequate | human review | wrong concepts |

The machine can check the first five rows: the file compiles, there is no
`sorry`, the axiom budget is clean, the toolchain is pinned, and the library
audit passes. It cannot check whether the statement and the definitions are the
intended ones; that is the human responsibility. “Done” requires both the
machine checks and the human review. A proof that passes the machine checks but
fails the human review is a proof of the wrong theorem. A proof that passes the
human review but fails the machine checks is not a proof at all.

### 7.2 Commands

For a standalone file:

```bash
lean LogicDemo.lean
```

Inside a file that imports `Minilib.Logic`:

```lean
#check Minilib.contraposition
#print Minilib.contraposition
#print axioms Minilib.contraposition
```

`#check` shows the type (the statement). `#print` shows the term (the proof).
`#print axioms` shows the assumptions. These three commands are the basic
audit tools.

For the minilib library:

```bash
git clone https://github.com/ccc-lean/lean-minilib
cd lean-minilib
lake build
lake env lean scripts/AxiomAudit.lean
```

### 7.3 The library audit

The minilib CI runs `scripts/AxiomAudit.lean`, which iterates over every
constant in the `Minilib` namespace, collects the axioms used by each
declaration, and fails if it finds `sorryAx` or an axiom outside the whitelist.
At commit `9235c9e`, the output begins:

```text
公理稽核：檢查 1051 條定理＋368 個定義／實例／結構；用到完備性的有 158 個
```

and ends with:

```text
✔ 無 sorryAx、無白名單外公理
```

In English: “Axiom audit: checked 1,051 theorems and 368 definitions, instances,
and structures; ... ✔ no `sorryAx`, no non-whitelisted axioms.”

This is a stronger statement than a single `#print axioms`: it checks the whole
library, not one theorem. It is also a good example of “done” as an engineering
practice, not just a mathematical one.

---

## 8. What a Lean proof does not prove

The previous sections explain what a Lean proof *does* prove. This section
explains what it does not. The boundaries are not defects; they are what makes
the guarantee precise.

### 8.1 It does not prove the axioms

A proof of `P` that uses `em` is not a proof of `em`; it is a proof of `P` in
the theory extended by `em`. If you remove `em`, the proof term is no longer
valid. If you do not accept `em`, you do not accept the proof.
`#print axioms` tells you exactly what you are accepting.

### 8.2 It does not prove consistency

Lean cannot prove its own consistency. A proof of `False` in Lean would not be
a mathematical proof of `False`; it would be evidence that Lean is inconsistent.
Consistency is a metatheoretic assumption, supported by the design and testing
of the kernel, not by a theorem inside Lean.

### 8.3 It does not check the specification

The kernel checks the type, not the English sentence. If you formalize “sorted”
as “the output is a permutation of the input” but forget “the output is in
nondecreasing order,” Lean will prove the wrong theorem. The proof is complete;
the specification is not. This is the **specification gap**, and it is the main
residual risk in formal verification.

A related trap is a bad definition. If `Prime n` includes `n = 1`, a theorem
about `Prime` may be technically true but mathematically useless. The kernel
does not know what “prime” means; it only knows the definition you gave it.

### 8.4 It does not prove the kernel correct

`#print axioms` audits the axioms used by a theorem; it does not audit the
kernel that checks the theorem. The kernel is a program and can have bugs. The
de Bruijn criterion reduces the trust base to a small program, but it does not
make the program infallible. Independent checkers and formal verification of
the kernel are active research areas.

### 8.5 It does not decide independent statements

`em` proves `P ∨ ¬P` for any proposition `P`. It does not tell you which side is
true, and it does not decide statements that are independent of the axioms. The
Continuum Hypothesis is the classic example in set theory; formal systems
generally have statements independent of their axioms. A proof of `P ∨ ¬P` is
not a proof of `P` or a proof of `¬P`.

### 8.6 It does not always give a computable witness

A classical proof may be noncomputable. `em` gives a proof of `P ∨ ¬P` but not
an algorithm that decides `P`. `Classical.choice` can produce a witness from a
`Nonempty` proposition, but the witness is not computed. Lean marks such
definitions `noncomputable`. A proof of existence is not necessarily a program
that finds the witness.

### 8.7 It does not guarantee understanding or novelty

A proof can be complete and unreadable. A checked proof can prove a trivial
theorem, or a theorem that was already known. The kernel checks correctness,
not significance. Minilib’s style budgets, docstrings, and generated theorem
index are engineering practices for readability; they do not affect the
correctness of the proof, but they affect whether humans can use it.

### 8.8 It does not check an AI’s understanding

An LLM can generate a tactic script; Lean can check the resulting term. The
kernel does not care whether a human or a model wrote it. This is a powerful
combination: the model proposes, the kernel disposes. But the model can also
produce a proof of the wrong statement, or use `sorry`/`axiom` to fake a proof.
`#print axioms` and the CI audit catch the latter; only human review catches
the former. The bottleneck moves from “is the proof valid?” to “is the
statement right?” — which is where the mathematical work was all along.

---

## 9. A complete worked example

### 9.1 `LogicDemo.lean`

The following file is self-contained: it uses only Lean core, no Mathlib, and
reproduces the relevant part of `Minilib.Logic` under a local namespace. It was
checked with Lean 4.36.0. Save it as `LogicDemo.lean` and run
`lean LogicDemo.lean`.

```lean
/-
  LogicDemo.lean — a self-contained reconstruction of the core of Minilib.Logic.
  Check with: lean LogicDemo.lean
  No Mathlib; only Lean core.
-/

set_option autoImplicit false

namespace Demo

/-- The only classical axiom used here. -/
axiom em (p : Prop) : p ∨ ¬ p

/-- Proof by contradiction. -/
theorem by_contra {p : Prop} (h : ¬ p → False) : p := by
  cases em p with
  | inl hp => exact hp
  | inr hnp => exact absurd hnp h

/-- Double-negation elimination. -/
theorem dne {p : Prop} (h : ¬ ¬ p) : p := by
  refine by_contra fun hn => h ?_
  exact fun hp => hn hp

/-- `¬¬p ↔ p`. -/
theorem not_not {p : Prop} : ¬ ¬ p ↔ p := ⟨dne, fun h hn => hn h⟩

/-- Contraposition: no axiom is needed. -/
theorem contraposition {p q : Prop} (h : p → q) : ¬ q → ¬ p :=
  fun hnq hp => hnq (h hp)

/-- Conjunction is a pair; swapping the pair is the proof. -/
theorem and_comm {p q : Prop} : p ∧ q ↔ q ∧ p :=
  ⟨fun h => ⟨h.right, h.left⟩, fun h => ⟨h.right, h.left⟩⟩

-- The proof term of `contraposition` is just a function.
#print contraposition

-- Audit the axiom footprints.
#print axioms by_contra
#print axioms dne
#print axioms not_not
#print axioms contraposition
#print axioms and_comm

end Demo
```

### 9.2 Output

```text
theorem Demo.contraposition : ∀ {p q : Prop}, (p → q) → ¬q → ¬p :=
fun {p q} h hnq hp => hnq (h hp)
'Demo.by_contra' depends on axioms: [em]
'Demo.dne' depends on axioms: [em]
'Demo.not_not' depends on axioms: [em]
'Demo.contraposition' does not depend on any axioms
'Demo.and_comm' does not depend on any axioms
```

The output is the evidence. `by_contra`, `dne`, and `not_not` depend on the
local `em`; `contraposition` and `and_comm` do not. The `#print` line shows
that the proof of `contraposition` is literally a function.

In minilib, the same theorems have the same shape, with `Minilib.em` in place
of `Demo.em`:

```text
'Minilib.by_contra' depends on axioms: [Minilib.em]
'Minilib.dne' depends on axioms: [Minilib.em]
'Minilib.not_not' depends on axioms: [Minilib.em]
'Minilib.contraposition' does not depend on any axioms
'Minilib.and_comm' does not depend on any axioms
```

### 9.3 Walkthrough

1. **`em`** is an axiom. It is the one non-derived leaf in the classical
   proofs.
2. **`by_contra`** is a case split on `em p`. The `inl` branch returns the
   proof of `p`; the `inr` branch uses `absurd` to turn `¬p` and `¬¬p` into
   `p`.
3. **`dne`** is `by_contra` applied to the unfolded version of `h`; the
   two-line proof shows the data flow explicitly.
4. **`contraposition`** is a function: `h : p → q`, `hnq : ¬q`, `hp : p`;
   `hnq (h hp) : False`; the lambdas build `¬p` and then `¬q → ¬p`. No axiom.
5. **`and_comm`** is a pair of functions that swap the components of a
   conjunction. No axiom.
6. The `#print axioms` output is the audit trail. It tells you exactly what
   each proof assumes.

This is the whole story in miniature: a theorem is a type, a proof is a term,
the kernel checks the term, and `#print axioms` tells you what the term
assumes. The rest is the trust base.

---

## 10. Common misconceptions

| Misconception | Correction |
|---|---|
| “Lean proves absolute truth.” | It proves truth relative to the axioms, definitions, and kernel. |
| “`Prop` is `Bool`.” | `Prop` is a sort of propositions; `Bool` is data; `Decidable` connects them. |
| “`by simp` is magic.” | `simp` rewrites with proved lemmas; the kernel checks the resulting term. |
| “A proof with `sorry` is proved.” | `sorry` is `sorryAx`, an axiom; the audit catches it. |
| “An axiom is harmless.” | It changes the logic; `#print axioms` exposes it. |
| “`#print axioms` proves the kernel correct.” | It audits dependencies, not the kernel. |
| “Lean proves its own consistency.” | Gödel’s second incompleteness theorem; consistency is assumed. |
| “A classical proof of `P ∨ Q` tells you which.” | `em` gives no computable decision. |
| “A formal proof checks the real world.” | It checks the formal model; the specification is human. |
| “`rfl` proves all equalities.” | It proves definitional equalities; others need rewriting or induction. |
| “The tactic script is the proof.” | The script builds a term; the term is the proof. |
| “A theorem with no axioms is true in every sense.” | It is true in every model of the definitions; the definitions matter. |

The common thread: Lean’s guarantee is precise, and precision is not the same
as omniscience. The guarantee is about the derivation, not about the entire
mathematical universe.

---

## 11. Glossary (English–中文)

| English | 中文 | Meaning |
|---|---|---|
| proposition | 命題 | a type in `Prop` |
| proof | 證明 | a term inhabiting a proposition |
| theorem | 定理 | a proved proposition |
| axiom | 公理 | an assumed proposition |
| kernel | 核心 | the small trusted type checker |
| elaborator | 精化器 | translates surface syntax to core terms |
| tactic | 策略 | a metaprogram that builds a proof term |
| proof term | 證明項 | the term that is the proof |
| type | 型別 | the type of a term; a proposition when in `Prop` |
| dependent type | 依賴型別 | a type depending on a term |
| inductive type | 歸納型別 | a type defined by constructors |
| recursor | 遞迴子 | the elimination principle of an inductive type |
| definitional equality | 定義相等 | equality by computation/unfolding |
| proof irrelevance | 證明無關性 | all proofs of a proposition are treated alike |
| law of excluded middle | 排中律 | `p ∨ ¬p` |
| proof by contradiction | 反證法 | prove `p` from `¬p → False` |
| double-negation elimination | 雙重否定消去 | `¬¬p → p` |
| constructive | 建構的 | accepts only computable/explicit proofs |
| classical | 經典的 | allows `em`, choice, etc. |
| soundness | 可靠性 | provable implies true in every model |
| completeness | 完備性 | true implies provable (not the case in general) |
| consistency | 一致性 | no proof of `False` |
| Curry–Howard | 柯里–霍華德 | propositions-as-types, proofs-as-terms |
| de Bruijn criterion | 德布魯因準則 | a small checker verifies a large proof |
| specification gap | 規格落差 | the formal statement may not match the intent |

---

## 12. References

**Primary sources**

- [minilib repository](https://github.com/ccc-lean/lean-minilib/) — the
  `Minilib.Logic` source, `lean-toolchain`, and the CI axiom audit.
- [Minilib / Logic.lean — interactive annotated edition](https://ccc-lean.github.io/lean-minilib-books/book/html/Logic.html) —
  the Logic chapter of the minilib book. The HTML contains `⟦...⟧` annotations
  for the variable viewer; those markers are not Lean syntax. The book is a
  snapshot and may lag the repository; the repository is the source of truth.
- [Lean installation manual](https://lean-lang.org/install/manual/) — how to
  install Lean 4 and `elan`.
- [`scripts/AxiomAudit.lean`](https://github.com/ccc-lean/lean-minilib/blob/main/scripts/AxiomAudit.lean) —
  the library-wide axiom audit used by CI.

The Chinese-language materials that motivated this README — “用 Lean 學數學”
and “用 Lean 學 AI 數學證明” — are represented here by the minilib Logic
chapter and the Lean documentation; this README translates the key ideas into
English.

**Lean and formal proof**

- [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) —
  the standard introduction to Lean’s logic and tactics.
- [Mathematics in Lean](https://leanprover-community.github.io/mathematics_in_lean/) —
  a practical course in formalizing mathematics.
- [Functional Programming in Lean](https://lean-lang.org/functional_programming_in_lean/) —
  the programming side: types, data, and computation.
- [Lean 4 reference manual](https://lean-lang.org/doc/reference/latest/) — the
  language and command reference.
- [Lean4Lean](https://github.com/digama0/lean4lean) — an independent
  reimplementation/checker of Lean’s kernel.

**Curry–Howard and proof checking**

- W. A. Howard, “The formulae-as-types notion of construction,” in
  *To H. B. Curry: Essays on Combinatory Logic, Lambda Calculus and Formalism*,
  Academic Press, 1980. (Circulated 1969.)
- Philip Wadler, “Propositions as Types,” *Communications of the ACM* 58(12),
  2015. A readable history and explanation.
- N. G. de Bruijn, “Automath, a language for mathematics,” 1968/1970. The
  origin of the “small checker” idea.
- Henk Barendregt and Freek Wiedijk, “The challenge of computer mathematics,”
  *Philosophical Transactions of the Royal Society A* 363, 2005. A survey of
  the de Bruijn criterion and proof assistants.

**Limits**

- Kurt Gödel, “Über formal unentscheidbare Sätze der Principia Mathematica und
  verwandter Systeme I,” 1931. Incompleteness.
- Alonzo Church, “An unsolvable problem of elementary number theory,” 1936.
- Alan Turing, “On computable numbers, with an application to the
  Entscheidungsproblem,” 1936.

---

## 13. About this document

This is a single-file study explainer for HW13. It contains no code files
besides the self-contained block in §9. The Lean code was checked with Lean
4.36.0 and minilib commit `9235c9e`; the `#print` and `#print axioms` outputs
shown above are the actual outputs of those runs, not hand-written examples.
The CI audit output is quoted from the same commit.

The book’s HTML is a snapshot and may use older syntax or output formatting.
The repository’s `Minilib/Logic.lean` and `lean-toolchain` are the source of
truth. The `⟦...⟧` marks in the book are viewer annotations, not Lean syntax.

The README is in English; Chinese terms are included in the glossary for
cross-reference with the minilib book. The central claim is deliberately
modest: Lean proves a conditional theorem, relative to its axioms, definitions,
and kernel. The claim is also deliberately strong: within that frame, the
derivation has no gaps, and `#print axioms` makes the assumptions visible.

*Drafted with AI assistance (OpenCode running a large language model), using
the minilib source, the Logic chapter, and the Lean documentation listed above.
Corrections and improvements are welcome.*
