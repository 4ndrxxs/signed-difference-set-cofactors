# Signed difference sets with norm cofactor at most 30

This work is preserved in the [supporting research archive](https://github.com/4ndrxxs/formal-combinatorics/blob/main/archive/README.md#signed-difference-sets).

Which finite abelian groups admit a signed difference set of weight $k$ and off-peak correlation $\lambda$ when $k-\lambda=ps$, $p$ divides the group order, $p$ does not divide $s$, and $1\le s\le30$?

## Theorem

Existence is equivalent to $s=1$, an odd prime group order $p$, $k=p-1$ and $\lambda=-1$. The quadratic character realizes these parameters. A separate sieve also rules out $s=33$ and $s=66$.

### Bounds on signed difference set orders and their prime divisors

For positive nonsquare $n$, the group order $v$ is at most $n^2+n+1$. If $v=pm$ with $m>1$, $n=ps$ and $p$ divides $n$ exactly once, then $m>p$ and $p<2s$.

### A multiplier for signed difference sets with a common prime divisor

Suppose $s$ is coprime to the group order. A unit $t$ acts up to translation if it is 1 modulo $p$, a power of $p$ modulo the order of $H$, and a power of each prime divisor of $s$ modulo the full group order.

### Row correlations as obstructions to signed difference sets

In a split group $C_p\times H$ of norm $ps$ with $p$ prime to $s$ and to the order of $H$, the proof gives a variance bound for every row and a total bound for all pairs of row masses. It converts violations of row-moment, displacement and mixed-correlation bounds into nonexistence certificates.

### Nonexistence of signed difference sets at specific catalogue parameters

The proofs rule out the cyclic $(39,20,8)$ case, both $(95,54,9)$ and $(95,61,6)$, and numerous further entries. These include $(399,206,31)$, $(413,372,1)$ and $(473,265,12)$. Each source states its group hypotheses explicitly.

## Proof

The main Lean files are listed in reading order.

- [SignedThroughThirty](designs/SignedThroughThirty.lean)
- [SignedAbsoluteBound](designs/SignedAbsoluteBound.lean)
- [SignedLinearPrimeBound](designs/SignedLinearPrimeBound.lean)
- [SignedCofactor](designs/SignedCofactor.lean)
- [SignedFibreFactorization](designs/SignedFibreFactorization.lean)
- [SignedMixedVariance](designs/SignedMixedVariance.lean)
- [SignedMixedCertificate](designs/SignedMixedCertificate.lean)
- [SignedDisplacement](designs/SignedDisplacement.lean)
- [Signed39Analytic](designs/Signed39Analytic.lean)
- [Signed95Analytic](designs/Signed95Analytic.lean)
- [Signed95SixtyOne](designs/Signed95SixtyOne.lean)
- [Signed473](designs/Signed473.lean)
- [SignedLong413](designs/SignedLong413.lean)
- [SignedAlmostBinary](designs/SignedAlmostBinary.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources

- [Reference 1](https://doi.org/10.1007/s10623-022-01171-8)
- [Reference 2](https://doi.org/10.1002/jcd.3180030403)
- [Reference 3](https://github.com/dmgordo/signed-difference-sets/blob/0363d5b81eeab023ecb48e4a18facce0423ba45b/sds.json)

The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
