# Prime order and position bounds for the greedy permutation A400792

**十光南晓** · 15 December 2026 · Preprint v1 · Number theory

[English paper](A400792-en.pdf) · [中文论文](A400792-zh.pdf) · [Lean proof](A400792.lean) · [Replication guide](REPRODUCE.md) · [Research archive](https://github.com/TenLights-Nanxiao/A400792-prime-order/raw/refs/heads/main/A400792-research.zip)

## What is proved

In [OEIS A400792](https://oeis.org/A400792), the prime 3 divides the fourth term 6. It appears as a term at position five. This distinction between divisibility and occurrence is essential.

Write $\tau(k)$ for the one-based position of $k$. **Every prime $q$ comes after every positive integer smaller than $q$.** Also, each composite number comes after its least prime factor. These statements hold for the entire sequence.

If $\ell(k)$ is the least prime factor of $k>1$, the elementary bounds are $\tau(k)\le 5k-8$ for even $k$ and $\tau(k)\le 8k\ell(k)-3$ for odd $k$. For prime $q$ and an integer $m\ge16$ such that $2^{m-1}<q\le2^m$,

$$
1+\frac{(q-1)(q-2)}{8m}\ \le\ \tau(q)\ \le\ 8q^2-3 .
$$

Consequently $\log\tau(q)/\log q$ tends to two through the primes. No fixed smaller exponent gives a uniform polynomial upper bound. No Riemann hypothesis is used.

**What remains open here.** For consecutive primes $p<q$ with $p\ge3$, the larger primorial $q\#$ precedes $p\#$ if and only if $q$ precedes $p\#$. The absence of such inversions in the first 25,000,000 terms is a finite observation. The general primorial question remains unresolved in this work.

## How to check

With Lean 4.36.0, run the following command in a directory containing the [single-file proof](A400792.lean).

~~~sh
lean A400792.lean
~~~

No Mathlib, external dataset or Python environment is required for this command. The final section prints 39 named statements and their axiom dependencies. The sharper bounds using Landau's inequality take that assertion as a hypothesis. The finite elementary bounds stand independently. See the [replication guide](REPRODUCE.md) for the modular proof, finite computations and exact scope.

## Relation to previous work

The permutation property was established in [Peter Master's note with OpenAI Codex](https://github.com/pmaster/math-notes/blob/main/notes/greedy-coprime-permutation/README.md). See also [Open Math Agents PR 30649](https://github.com/lefttosolve2/open-math-agents/pull/30649). A [1 December 2026 manuscript](https://github.com/globalskymail-ctrl/oeis-proofs/blob/5c42042e6f5d6d9b2df3e22c099203029978213e/proofs/A400000-A409999/A400792.pdf) proves an order theorem for the introduction of prime divisors and gives iterated factorial bounds. Its Section 4 leaves the order of prime terms outside its proof. The comparison here is limited to identified sources. We make no claim of worldwide priority.

## 中文摘要

[贪心排列 A400792 中的素数次序与位置界](A400792-zh.pdf)

每个素数都晚于所有比它小的正整数出现。偶数的位置有线性上界，合数有 $O(k^{3/2})$ 上界。沿素数取值，位置的对数与素数的对数之比趋于 2。文中给出了相邻素数阶乘逆序的充要条件。前 2500 万项中没有观察到逆序，是否永远如此仍未解决。

[复现说明](REPRODUCE.md)列出一条命令核验 Lean 证明的方法，以及如何从头生成数表和核查六个等待区间。归档包包含论文、排版源文件、证明源码、计算程序、短表和可复核的证书，不含 2500 万项原始长表。

## Credit and scope

十光南晓 is the human initiator and director of this investigation. OpenAI Codex generated the arguments, proofs, text and programs and performed the computations. This is an AI-generated preprint. It has not been peer reviewed, and no independent human verification is claimed.

署名为十光南晓。研究由人类发起并指导，数学论证、写作、形式化证明和计算由 OpenAI Codex 完成。本文未经同行评议，未声称经过人类独立复核。

The [English preprint](A400792-en.pdf) is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). No separate license is granted here for the code or the Chinese translation.
