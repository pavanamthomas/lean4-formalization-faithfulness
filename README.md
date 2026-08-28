# lean4-formalization-faithfulness

When a compiled Lean theorem still does not mean the mathematics you thought you wrote.

Kernel correctness is not the same as statement faithfulness. `∀ x : ℝ, x / x = 1` type-checks as a proposition and is false, because field division is total and the `x = 0` case fails. The repaired theorem requires `x ≠ 0`. Most of the files are that kind of pair: an informal intent, a tempting but unfaithful formalization, a diagnosis, a repaired statement, a proof, and a regression test.

No `sorry` / `admit` in project sources. This is a study of theorem design, not a claim about applications.

## Recurring traps

- hidden assumptions
- division by zero
- inverse / domain restrictions
- square-root and logarithm domains
- natural-number subtraction
- coercion placement
- quantifier inversion
- vacuous truth
- existence versus unique existence
- empty domains
- open versus closed intervals
- maximum versus upper bound
- dropped predicates
- statement-strength drift
- canonical mathlib representations

## Representative cases

**Division by zero.** `∀ x : ℝ, x / x = 1` is false. The repaired theorem requires `x ≠ 0`.

**Square root of a square.** `Real.sqrt (x ^ 2) = x` silently assumes nonnegativity. The canonical identity is `Real.sqrt (x ^ 2) = |x|`.

**Logarithm and exponential.** `Real.exp (Real.log x) = x` is the ordinary inverse law only for `0 < x`.

**Natural subtraction and coercion.** On `ℕ`, `2 - 5 = 0`. Casting after subtraction is not the same as subtracting after the cast to `ℤ`.

**Open versus closed intervals.** The identity function attains a maximum on `[0, 1]` and has none on `(0, 1)`. Boundedness does not imply attainment.

**Quantifier inversion.** `∀ y ∈ s, ∃ x ∈ s, f y ≤ f x` is true for every function on every set by taking `x := y`. A maximum requires one common witness.

**Existence versus uniqueness.** `∃ x, x^2 = 1` is true; `∃! x, x^2 = 1` is false. Compactness does not by itself give a unique maximizer.

**Dropped predicates.** Removing primality from a Goldbach-style witness makes the claim true for every `n` by `0 + n`.

**Infinitude of primes.** `∀ n, ∃ p, Nat.Prime p` can reuse the same prime. The faithful claim is that the set of primes is infinite. Here that statement is `Nat.infinite_setOfPred_prime`; Euclid's construction is not reconstructed.

See `CASE_INDEX.md` for the full list.

## Layout

```text
FormalizationFaithfulness.lean
FormalizationFaithfulness/
  Core.lean              reusable predicates and review vocabulary
  DomainTraps.lean       cases 01–07
  LogicTraps.lean        cases 08–13 plus implication-scope
  ReviewerCases.lean     cases 14–15, Irrational, review records
  TrustAudit.lean        #print axioms
AUDIT_CHECKLIST.md
CASE_INDEX.md
scripts/check_no_sorry.sh
scripts/build_and_check.sh
```

## Toolchain and build

Pinned to **Lean 4.33.0** and **mathlib v4.33.0**. See `lean-toolchain` and `lakefile.toml`. mathlib revision is in `lake-manifest.json`.

Install [elan](https://github.com/leanprover/elan), then:

```bash
lake update
lake exe cache get
lake build
```

Placeholder rejection: `./scripts/build_and_check.sh`. CI runs `scripts/check_no_sorry.sh` and then `leanprover/lean-action@v1` with `build: true` and `use-mathlib-cache: true` (same as `lake exe cache get` locally). `nanoda` is not enabled.

`TrustAudit.lean` prints axioms of a few theorems (`selfDivision_repaired`, `sqrtTwo_isIrrational`, `primes_areInfinite`). That is inspection, not a machine-checked inventory of mathlib's axiom surface.

Compilation is the beginning of a review, not the end. The questions I actually ask are in `AUDIT_CHECKLIST.md`: meaning, types, assumptions, quantifiers, domain conditions, canonical Lean representation, then the proof.
