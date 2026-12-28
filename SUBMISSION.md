# Submission — Erdős #470 finite partial (not complete, not prize-eligible)

Claim: complete census of primitive weird numbers of the form
n = 2^k·p·q·r (k ≥ 1, p < q < r odd primes; OEIS A258883 form)
for n ≤ 2^48 = 281,474,976,710,656: 403 terms, listed with
factorisations and Δ(n) = σ(n) − 2n in data/terms_2pow48.txt,
342 of them above 2^36 and 282 above 1,590,817,681,408 (largest
A002975 b-file term); largest term 278,753,217,890,176.
Erdős #470 (odd weird number, $10; infinitude of primitive weird
numbers) remains open; nothing here is prize-eligible.

Prior work declared: OEIS A258883 b-file 121 terms; A002975 b-file
1161 terms to 1,590,817,681,408; sen-ltd/weird-numbers complete
census below 2^36 (61 terms of this form, reproduced exactly by
our code); Amato–Hasler–Melfi–Parton arXiv:1803.00324 individual
examples of this form — completeness to 2^48 is claimed, not
novelty of every term. Dec-2026 #470 work (Yu Zenodo 2026-12-01;
Kawane 2^k·p·q criterion, EPAD Dec 2026; excess-five Zenodo
2026-12-10; Parton et al. RH-conditional infinitude, Dec 2026)
does not contain this census; our own 2026-12-27 censuses were of
the different forms 2^k·p·q·r·s (to 2^50) and 2^k·p·q·r·s·t
(to 2^49). Novelty checked 2026-12-28 before computing and again
before publishing (OEIS incl. b-files/Links, Zenodo/DataCite,
EPAD, teorth issues, literature): negative search, no priority proof.

Verification: exact enumeration/classification in
code/census470pqr.c (211,933,587 candidates; greedy/randomized
certificates + exact subset-sum residue test on 404); independent
Python verifier code/verify_terms.py with negative controls;
independent Python re-enumeration code/reenumerate.py at 2^36
agreeing with the C census (cand=774,831) and with sen-ltd's 61
terms; ./run.sh PASS from a clean copy; SHA256SUMS included.

Signed: David Balsa <davidbp87@gmail.com>
Consent to submit: yes.
AI disclosure: Muse (Meta) Spark 1.3 produced this work; David
authorised it and did not personally check it. No peer review.
