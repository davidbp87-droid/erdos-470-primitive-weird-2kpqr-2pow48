# Erdős #470 ($10) — complete census of primitive weird numbers of the form 2^k·p·q·r up to 2^48

Finite partial result only. Erdős #470 asks (i) whether an odd weird
number exists ($10 prize) and (ii) whether there are infinitely many
primitive weird numbers. Both remain open; nothing here is
prize-eligible. All numbers below are even.

## Claim

A weird number is abundant (σ(n) > 2n) but not semiperfect (no subset
of its distinct proper divisors sums to n); it is primitive if no
proper divisor is weird. Let Δ(n) = σ(n) − 2n.

`data/terms_2pow48.txt` lists, with factorisations and Δ values, ALL
primitive weird numbers of the form

    n = 2^k · p · q · r,   k ≥ 1,  p < q < r odd primes,

with n ≤ 2^48 = 281,474,976,710,656. There are 403 such numbers
(k = 1..10 with counts 2, 7, 12, 18, 41, 129, 133, 36, 22, 3;
no terms with k ≥ 11 in range), 342 of them exceeding
2^36 = 68,719,476,736, 282 exceeding 1,590,817,681,408 (the largest
term of the OEIS A002975 b-file, 1161 terms), and 43 exceeding 2^47.
The largest term is 278,753,217,890,176 = 2^7·257·38713·218887.
This is the OEIS A258883 form; its b-file has 121 terms.

## Novelty / prior work (checked 2026-12-28, before computing and again before publishing)

- OEIS A258883 b-file: 121 terms. OEIS A002975 (primitive weird)
  b-file: 1161 terms to 1,590,817,681,408. A258401/A258882/A258884
  also checked.
- sen-ltd/weird-numbers (GitHub, Dec 2026): complete census of all
  weird numbers below 2^36; 61 of them have the present form (all
  61 A258883 b-file terms below 2^36). Our enumeration reproduces
  exactly those 61 at X = 2^36 (see Verification).
- Amato–Hasler–Melfi–Parton (arXiv:1803.00324 and earlier Parma
  version): constructions of primitive weird numbers with several
  distinct prime factors, including hundreds of individual examples
  of the present 4-distinct-prime form. We therefore claim
  completeness of the census up to 2^48, not that every term is
  previously unknown.
- Dec-2026 #470 activity located: Yu (Zenodo 2026-12-01) bounds for
  the 2^k·p·q form and odd-weird cutoffs; Kawane criterion for
  2^k·p·q (EPAD submissions Dec 2026, incl. k = 12..14 verification
  reviewed 2026-12-27); excess-five odd-weird bound (Zenodo
  2026-12-10); Parton et al. conditional (RH) infinitude with
  prescribed number of distinct prime factors (Dec 2026).
  Zenodo/DataCite/EPAD/teorth-issues/GitHub searches on 2026-12-28
  located no census of the A258883 form beyond the ranges above;
  this is a negative search, not a priority proof. Our own earlier
  censuses (2026-12-27) were of the different forms 2^k·p·q·r·s
  (to 2^50) and 2^k·p·q·r·s·t (to 2^49).

## Method and completeness argument

`code/census470pqr.c` enumerates candidates and classifies each exactly:

1. If n is primitive weird, every proper divisor is deficient: a
   semiperfect proper divisor d would make n semiperfect (scale the
   subset by n/d), a weird proper divisor contradicts primitivity,
   and a perfect divisor is semiperfect. In particular
   m = n/r = 2^k·p·q is deficient.
2. The program loops over k ≥ 1 and odd primes p < q with m deficient
   (exact integer test σ(m) < 2m), subject only to necessary
   conditions for n ≤ X and σ(n) > 2n (size bounds n > 2^k p^3,
   n > 2^k p q^2, n ≥ m(q+2), and abundancy bounds using q, r ≥ p+2
   resp. r ≥ q+2, applied with a 1−10^-9 safety margin so
   floating-point error can only add candidates, never remove one;
   each break is valid because the bound is monotone decreasing in
   the loop variable). For each (k,p,q), r ranges over primes q < r
   with r ≤ X/m and Δ(n) = σ(m) − r·def(m) > 0, i.e.
   r ≤ (σ(m)−1)/def(m) exactly, where def(m) = 2m − σ(m) > 0.
   (def(m) is divisible by 4 — σ(m) = (2^{k+1}−1)(p+1)(q+1) and
   2m = 2^{k+1}pq are both 0 mod 4 — so def(m) ≥ 4, r < m/2 and
   r < sqrt(X/2); the prime sieve to 5·10^7 covers X = 2^48, and
   the program aborts if a bound ever exceeds it.)
3. An abundant n is weird iff Δ(n) is not a subset sum of distinct
   divisors of n (complement argument; Δ(n) < σ(m) < 2m = 2n/r < n).
   Candidates are certified semiperfect by exhibiting such a subset
   sum via greedy / randomized greedy (fixed seed; success is a
   proof, failure proves nothing; an interval-contiguity certificate
   is also attempted and certified 0 candidates in this run).
   Every candidate not certified that way is decided by an exact
   subset-sum test (bitset DP for Δ ≤ 3·10^7, meet-in-the-middle
   otherwise, with bitset fallback on MITM overflow).
4. A weird candidate is output iff all maximal proper divisors
   n/2, n/p, n/q, n/r are deficient (exact σ values). Since
   σ(d)/d is monotone under divisibility, all proper divisors are
   then deficient, so n is primitive.

Run statistics (X = 2^48, three k-shards k=1–8, 9, 10+ run in
parallel under `nice -n 10` on a shared machine; shard logs
concatenated in `data/census_2pow48.log`): 211,933,587 abundant
candidates with deficient m; 173,082,158 certified semiperfect by
greedy, 38,851,025 by randomized greedy, and the remaining 404
decided by the exact subset-sum test (403 weird, 1 semiperfect,
none non-primitive); 253.7 s total shard CPU time. Intermediate
censuses by the same program gave 61 terms to 2^36, 218 to 2^46
and 360 to 2^47, all reproduced as subsets of the 2^48 list.

## Verification

- `./run.sh` compiles `code/census470pqr.c`, re-runs the census at
  X = 2^36 and checks it reproduces exactly the 61 known terms of
  this form below 2^36 (sen-ltd's census / A258883 b-file terms in
  range), then runs the independent Python verifier and its
  negative controls.
- `code/verify_terms.py` is a second implementation: for every term
  in `data/terms_2pow48.txt` it rechecks primality (deterministic
  Miller–Rabin), the product, Δ, exact non-representability of Δ
  as a divisor subset sum (Python-integer bitset DP), and
  deficiency of every proper divisor by enumeration. Negative
  controls (Δ off by one, mutated prime, semiperfect/wrong-form
  inputs) are correctly rejected.
- `code/reenumerate.py` is a third, independent enumeration in
  Python (exact integer bounds only, no floating-point pruning),
  run at X = 2^36 (`data/reenumerate_2pow36.log`): cand=774,831
  (same candidate count as the C program), 774,768 certified
  semiperfect by greedy/randomized-greedy certificates, 2 more by
  exact bitset subset-sum, and the 61 unresolved are exactly the
  61 terms at 2^36. It agrees with the C census.
- SHA256SUMS included. To reproduce the full census:
  `gcc -O2 -o census470pqr code/census470pqr.c -lm &&`
  `nice -n 10 ./census470pqr 281474976710656 terms.txt`
  (211,933,587 abundant candidates; 253.7 s total shard CPU time
  under `nice -n 10` on a shared machine; the program also accepts
  optional k-range arguments `kmin kmax` for sharding, as used for
  the run reported here — shard RNG streams differ from a single
  run, but every candidate is classified exactly either way).

## Authorship / disclosure

Signed: David Balsa <davidbp87@gmail.com>. Consent: yes.
AI disclosure: produced with Muse (Meta) Spark 1.3; David authorised
the work and did not personally check the mathematics/code.
No peer review.
