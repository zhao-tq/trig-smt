# Exact and Approximate Satisfiability of Univariate Trigonometric Constraints

**Tianqi Zhao** · Zhongguancun Laboratory, Beijing, China<br>
**Yuxiang Zhao** and **Ting Gan** · School of Computer Science, Wuhan University, Wuhan, China

[Read the paper (PDF)](paper/main.pdf) · [LaTeX source](paper/main.tex) · [Main results](#main-results) · [Build the PDF](#build-the-pdf) · [Citation](CITATION.cff)

> **Research draft.** The authors developed this work with AI assistance.

Can a polynomial in one real variable and several sine and cosine values ever be negative? Can it equal zero?

> **At degree two, exact and approximate decisions separate.** There is a fixed list of powers of $x$ for which both exact questions are undecidable, even with sines alone. Yet both admit a $\delta$-complete procedure at every positive rational tolerance.

Here **degree** counts only explicit powers of $x$ in the polynomial, before substituting the trigonometric values. For example, $x^2\sin(x^5)$ has explicit degree two.

## Main results

The paper considers one constraint at a time, $f(x)<0$ or $f(x)=0$, on the real line or the nonnegative ray. All polynomials have rational coefficients.

A [$\delta$-complete procedure](paper/main.tex#L293-L316) can certify that the original constraint has no solution or report that a relaxed constraint has one. The relaxed tests are $f(x)<\delta$ and $\lvert f(x)\rvert\le\delta$, respectively. When both answers are valid, the procedure may return either.

| Trigonometric arguments | Exact decisions | Approximate decisions |
| --- | --- | --- |
| [One common polynomial phase](paper/main.tex#L115-L124), as in $P(x,\sin q(x),\cos q(x))$ | Both decidable at any degree | Both decidable |
| [Monomial phases](paper/main.tex#L138-L152) $x^j$ with explicit degree at most two | Strict negativity is $\Sigma^0_1$-complete and root existence is $\Sigma^0_1$-hard | Both decidable |
| [Monomial phases with unrestricted degree](paper/main.tex#L1504-L1523) | Both undecidable in general | Both undecidable in general |

For strict negativity on the full real line, degree two is sharp. Degree one is decidable. The lower bounds use 38 distinct powers, and whether two powers suffice remains open.

The [approximate decision procedure](paper/main.tex#L167-L181) also covers higher degrees when the powers are farther apart. If the smallest gap between distinct exponents is $h$, the procedure works through explicit degree $2h$. For instance, powers $1,3,5$ allow degree four.

## Why the tolerance matters

Consider the equation $g(x)=0$, where

$$
g(x)=(x\sin x-1)^2+\sin^2 x.
$$

The two squares cannot vanish together. But there are arbitrarily large positive solutions of $x\sin x=1$, and at each of them $g(x)=1/x^2$. So $g$ gets arbitrarily close to zero.

Multiplying by a positive factor preserves every root but changes the distance to zero.

$$
(1+x^2)g(x)=1+\big((1+x^2)\sin x-x\big)^2 \ge 1.
$$

For any $0<\delta<1$, both answers are valid for the first equation. For the rescaled equation, only unsatisfiability is correct.

## Guide to the proofs

- **[Exact decisions (§3)](paper/main.tex#L363) and [integer encoding (§4)](paper/main.tex#L609).** A single polynomial angle eventually reaches any continuously moving bounded target angle modulo $2\pi$. Several monomial angles can instead encode an integer tuple. The proof shows how to reject spurious readings caused by the reflection symmetry of sine.
- **[Approximate decisions (§5)](paper/main.tex#L1202).** The algorithm bounds the distance to the target on a finite interval. Farther out, it optimizes over independent angles. A [simultaneous approximation estimate](paper/main.tex#L1265) explains why this relaxation works up to degree $2h$.
- **[Output margins (§6)](paper/main.tex#L1524) and [inductive certificates (§7)](paper/main.tex#L1619).** At unrestricted degree, the distance to the target can be any limit in $[0,1]$ of a computable nonincreasing sequence of rationals. On the nonnegative ray, the supremum of margins provable by semialgebraic inductive invariants remains computable. [Section 7.2](paper/main.tex#L1766) transfers the results to time-varying linear systems.

The [conclusion](paper/main.tex#L1874) lists open questions. The reductions establish the existence of fixed cutoffs without giving numerical values.

## Build the PDF

Run the following command from the repository root with [Tectonic](https://tectonic-typesetting.github.io/) installed.

~~~sh
tectonic paper/main.tex
~~~

The first build may download LaTeX packages. The command writes [paper/main.pdf](paper/main.pdf). The source includes the bibliography.
