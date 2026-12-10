# 006 · Explainers: the math behind HealthBot's locks

**Date:** 2026-12-10 · written for Todd (stronger in math + CS than chemistry). Terms are
defined on first use. Citations from background knowledge; verify before external use.

## Classic McEliece (code-based encryption, 1978)
- **Origin:** Valery Goppa (USSR, 1970) invented Goppa codes, error-correcting codes built
  from polynomials over finite fields. Robert McEliece (NASA JPL, deep-space comms, the
  Voyager-era coding world) turned them into a lock in a 1978 JPL progress report.
- **Private key:** a binary Goppa code with a fast (polynomial-time) decoder.
- **Public key:** the code's generator matrix disguised: G′ = S·G·P (S random invertible
  matrix, P random permutation). Looks like a random binary matrix, ~0.25–1.3 MB.
- **Encrypt:** c = m·G′ + e, where e flips exactly t random bits (deliberate noise).
- **Decrypt:** undo P, Goppa-decode to strip e, undo S.
- **Attacker's problem:** decoding a general random linear code, proven NP-hard
  (Berlekamp, McEliece, van Tilborg, 1978). Best attacks (information-set decoding) are
  still exponential after 48 years.
- **Why unused:** the 1 MB key is too heavy to send at the start of every web
  connection; NIST passed on it for size, not weakness. Germany's and the Netherlands'
  cyber agencies recommend it. **HealthBot preloads it at the factory, so size is free.**

## Terms
- **NP = Nondeterministic Polynomial time.** *Polynomial time*: running time grows like a
  power of the input size (n², n³), tractable. *Nondeterministic*: an imaginary computer
  that always guesses right and only has to **check** the answer. So NP = problems whose
  answers are quick to check (maybe slow to find). **P** = problems quick to *solve*.
- **NP-hard:** at least as hard as every problem in NP. A fast algorithm for one would
  solve all of NP (the open P vs NP question). Worst-case guarantee only, so McEliece
  also leans on 48 years of failed attacks on its specific instances.
- **Exponential time:** grows like 2ⁿ; a few more key bits double the work repeatedly.
- **Shor's algorithm (1994):** quantum algorithm that breaks RSA and elliptic curves in
  polynomial time by finding a hidden period (quantum Fourier transform).
- **Grover's algorithm (1996):** quantum square-root speedup for brute force
  (2¹²⁸ → 2⁶⁴); countered by doubling key size.
- **GF(2):** arithmetic of 0 and 1, where 1 + 1 = 0 (computer bits).
- **Lattice / LWE (Learning With Errors):** solve linear equations with small random
  noise added, over integers mod q. Basis of ML-KEM (Module-Lattice Key Encapsulation
  Mechanism, US standard 2024). Module-LWE = structured, smaller-key version.
- **Galactic algorithm:** faster in theory only at sizes too large to ever matter.
- **LLM (Large Language Model):** AI trained on huge amounts of text and code.
- **Lean:** a proof assistant that mechanically checks every step of a proof.

## Developments that bear on McEliece
1. **Generic attacks (information-set decoding):** Prange 1962 → Stern 1989 → MMT 2011 →
   BJMM 2012 → May–Ozerov 2015 → Both–May 2018: each shaves the exponent, none changes
   the class. Esser–May–Zweydinger 2022 ("McEliece needs a Break") solved record toy
   instances on GPUs, calibrating the safety margin. Quantum versions (Bernstein 2010,
   Kachigar–Tillich 2017, Kirshanova 2018) give ~square-root gains, absorbed by size.
2. **Structural attacks (seeing through the disguise):** Faugère et al. 2011 distinguish
   very high-rate Goppa codes; Couvreur–Mora–Tillich 2023 recover keys at some very
   high rates; Randriambololona 2024–25 "syzygy distinguisher" widens that range. **None
   reach Classic McEliece's real parameters.** This is the front to watch.
3. **Variants that broke** all added structure to shrink the key: Reed–Solomon
   (Sidelnikov–Shestakov 1992), Reed–Muller (Minder–Shokrollahi 2007), quasi-cyclic and
   rank-metric shortcuts (2010s). Original binary Goppa stands: the big key IS the safety.

## What happened in 2026: four separate threads
| Thread | Who | New math? | Practical threat now? |
|---|---|---|---|
| Shor hardware estimates falling (Gidney 2025 < 1M qubits; vendor claims ~100K, ~23K) | Google, quantum vendors | No, engineering | Not yet; machine doesn't exist |
| Lattice attacks (quantum Module-LWE; HAWK-512 2¹⁵⁰ → 2¹⁰⁸) | Anthropic, Nov 30 | Yes | No ("galactic"); ML-KEM holds per review group + UK NCSC |
| Elliptic-curve attack (reported, details withheld) | OpenAI + Anthropic | Yes | Possibly, on ordinary computers; why NSA moved Dec 2 |
| RSA-896 factored | AI-assisted engineering | No | Only RSA-1024 and below |

Same AI capability (LLMs doing original math, checked in Lean), aimed at different
targets; results are independent.

## Speed vs smarter algorithms (the key idea)
AI being "fast at lattice math" does **not** by itself make encryption easier to crack.
2¹²⁸ ≈ 3.4 × 10³⁸ steps; at 10¹⁸ ops/second that is ~10¹³ years (~1,000 × the age of the
universe). Speed-ups of 10× or 1,000× don't matter against exponential work. Only a
**smarter algorithm that shrinks the exponent** (2¹²⁸ → 2⁶⁰) cracks anything, and that is
what AI is now finding. AI's skill is pattern-finding in ideas (trained on decades of
math papers), not arithmetic or data format. Hence the triple lock: an attacker needs
three independent breakthroughs at once.
