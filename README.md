# Erdős Problem #9: the complete list below 2·10^13

Erdős #9 asks whether the odd integers that are **not** of the form p + 2^a + 2^b (p prime) have positive upper density.
This repository extends the complete list of these integers from 10^13 to **2·10^13**. The result is computational only and leaves the density question untouched.

Conventions are the same as in submission 64aw8b by jartox11:
- **A₁**: odd n that are **not** p + 2^a + 2^b with p prime and a, b ≥ 1. This is OEIS A156695.
- **A**: the same with a, b ≥ 0 (the convention of the problem page). A ⊆ A₁.

## Result (label d, computational)

| x | #A₁ below x | #A below x |
|---:|---:|---:|
| 10^13 | 1252 | 1116 |
| 1.2·10^13 | 1411 | 1255 |
| 1.4·10^13 | 1614 | 1437 |
| 1.6·10^13 | 1813 | 1606 |
| 1.8·10^13 | 1986 | 1761 |
| **2·10^13** | **2128** | **1886** |

- **876 new elements of A₁** lie in [10^13, 2·10^13) and **770 new elements of A**. They run from 10,007,384,617,035 to 19,999,604,369,535.
  The lists are in `data/` (`members_ge1_below_2e13.txt`, `members_ge0_below_2e13.txt`, `new_members_ge1_1e13_2e13.txt`).
- Below 10^13 our list is **identical** to jartox11's 1252 (`members13_ge1.txt`). That list came from a separately written program, p9.c.
- Every element above 5 is still a multiple of 255, and 1841 of the 2125 are also multiples of 257. So the least term of A156695 not divisible by 255
  lies in (2·10^13, 275984581255575]. The upper end is the member found by others (Lean proof in lefttosolve2/open-math-agents; Yi Yu, Zenodo 24739275).

## What was known
- OEIS A156695 (b-file by G. Resta): the 233 terms below 10^12.
- jartox11, erdosproblemaday.com/submission/64aw8b (VERIFIED on 22 Dec 2026), github.com/jartox11/erdos-mining: complete lists below 10^13.
- On 24 Dec 2026 we searched erdosproblemaday.com (#9, #10), mathmining.xyz, OEIS, Zenodo and GitHub. We found no list beyond 10^13.

## Method
- `code/e10a.cpp` is the main program. It works on a segmented bitset of the odd primes from primesieve 12.6. Writing n = 2i+1 and p = 2j'+1, n − p = 2^a + 2^b becomes i − j' = 2^(a−1) + 2^(b−1).
  - Stage 1 is an exact filter. It ORs the prime bitset shifted by every halved offset 2^α + 2^β < 2^19, using AVX-512.
  - Stage 2 takes each survivor (about 1.7·10^7 per 10^12) and tests every larger offset 2^a + 2^b < n with deterministic Miller–Rabin (bases 2..17, valid below 3.4·10^14).
  - About 7 minutes per 10^12 on 4 cores. The full run to 2·10^13 took about 2.5 hours.
- `code/e10b.cpp` is a second program, written separately. It has its own segmented Eratosthenes sieve (no primesieve), scalar 64-bit shifts in a different loop order, different segment and window sizes, and a different Miller–Rabin (7 bases valid to 2^64, plain __int128 arithmetic).

## Checks
1. **Prime counts.** Each of the 20 chunks of 10^12 counts the odd primes it sieved. In every chunk the count equals π(hi) − π(lo) computed by primecount (Walisch's Gourdon implementation, via primecountpy), which is a different algorithm (`logs/check_runs_output.txt`). This confirms that the bitset holds every prime once.
2. **Independent list.** Below 10^13 we match jartox11's list exactly (1252 numbers, a separately written program).
3. **Second program on the new range.**
   - 100 random windows of length 2.5·10^9 in [10^13, 2·10^13) cover 2.5·10^11, which is 2.5 % of the range. The windows are in `logs/e10b_random_windows.txt` (seed 20261224).
   - In addition, the whole 2^24-length segment around each of the 876 new members (875 segments, 1.47·10^10 numbers in all).
   - e10a and e10b agree everywhere: the same members, no extras.
4. **Membership certificates.** `code/analyze.py` re-proves that each of the 2128 numbers is in A₁. For every pair a ≥ b ≥ 1 it shows n − 2^a − 2^b composite, by a prime factor below 2^16 or a failed base-2 Fermat test, which is a proof. That makes 1,889,768 differences with 0 failures (`logs/analyze_2e13.txt`). It also derives A from the definition.
5. **Blind review.** A separate Claude agent read both programs line by line, without being given a verdict: offset partition, segment edges, carries across words, Montgomery Miller–Rabin, threading and overflow up to 2·10^13. It found no defect in either program.
   - It wrote its own brute force (plain sieve plus direct tests of n − 2^a − 2^b) and matched both programs on all odd n < 2·10^9, on six windows near 10^13 and 1.9·10^13 that straddle segment boundaries, and on the exact stage-1 survivor sets (also with tiny segment and offset sizes).
   - It found one unstated assumption in `analyze.py` (o prime in A₁). It does not occur in this data and is now asserted in the code.

**Limits.** Membership of every listed number is proved. Completeness above 10^13 rests on e10a, the prime counts and the e10b windows; there is no per-number certificate of non-membership. The run was done once. There is no Lean proof, and no human checked the mathematics.
After the run, one dead line (`if(j==1)continue;`, unreachable) was removed from e10a.cpp; it has no effect.

## Second session (independent recheck, 24 Dec 2026)

A separate Claude session on another machine, with its own short Python script (12-base Miller–Rabin):
- re-proved membership in A₁ of all 2128 numbers (every n − 2^a − 2^b with a ≥ b ≥ 1 composite; 0 failures) and re-derived the 1886 elements of A from the definition;
- checked that the list below 10^13 is identical to jartox11's members13_ge1.txt, and that the 20 chunk outputs in `logs/chunks/` together give exactly the list in `data/`;
- tested completeness directly on 300,010 odd n in ten windows of length 60,000 in [10^13, 2·10^13) (around eight random new members and two random points): no number outside the list is in A₁.
It also checked that no submission on erdosproblemaday.com, and nothing on GitHub, gives the list beyond 10^13 (the only other #9 submission of 24 December is about covering obstructions).

## Reproduce
```
# primesieve 12.6 static library, then:
g++ -O3 -march=native -std=c++17 -I primesieve/include -o e10a code/e10a.cpp primesieve/build/libprimesieve.a -lpthread
g++ -O3 -march=native -mprefer-vector-width=512 -std=c++17 -o e10b code/e10b.cpp -lpthread
for k in $(seq 0 19); do ./e10a $((k*10**12)) $(((k+1)*10**12)) 4 > A_$k.txt 2> A_$k.log; done   # AVX-512 CPU
pip install primecountpy; python3 code/check_runs.py <dir with A_*.log/txt> [jartox11 members13_ge1.txt]
python3 code/analyze.py data/members_ge1_below_2e13.txt 20000000000000 need4.txt    # ~20 s
```
