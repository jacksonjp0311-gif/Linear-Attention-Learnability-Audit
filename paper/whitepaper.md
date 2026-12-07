# An Independent Audit of the Sample Complexity Claim for Learning Linear Attention

**Linear Attention Learnability Audit v1.0.0**

**Author:** James Paul Jackson  
**Date:** 7 December 2026  
**Status:** Independent audit; for human review prior to public release  

## Abstract

We audit Theorem 2.2 of *Learning Linear Attention in Polynomial Time* (NeurIPS 2025). The theorem claims a distribution-independent sample complexity \(O((d^4 + \log(1/\delta))/\varepsilon)\) sufficient for excess population squared loss at most \(\varepsilon\).

For the scalar case \(d=n=H=1\), linear attention reduces exactly to \(f_c(z)=c z^3\). We construct two distributions \(D_0\) and \(D_1\) with bounded inputs and labels such that the sets of \(\varepsilon\)-optimal coefficients are disjoint. Letting \(e=(1-p)^N\), any randomized learner has unavoidable failure probability at least \(e/(1+e)\) on at least one of the two distributions. For \(N=100\) this is \(47.50\%\), against the claimed maximum of \(25\%\). As \(p\to 0\) the bound approaches \(50\%\). The exact optimal coefficient under \(D_1\) is \(c^*=(1-p)a^3/[(1-p)a^6+p]\).

The empirical least-squares reduction is valid. The population guarantee is not, because the hidden constants in the sample bound depend on the unrestricted scale of the predictor. Bounded data alone cannot repair the obstruction. A corrected statement requires an explicit bound on the predictor coefficient (or equivalent conditioning). No experimental results of the paper are implicated.

## 1. The Claim

Theorem 2.2 asserts that there is an algorithm which, given \(N\) i.i.d. samples, returns parameters such that with probability \(1-\delta\) the excess population squared loss is at most \(\varepsilon\), with
\[
N = O\Bigl(\frac{d^4 + \log(1/\delta)}{\varepsilon}\Bigr).
\]
The bound is presented as distribution-independent under the stated hypotheses (bounded inputs and labels are implicit in the setting).

## 2. Scalar Reduction

From Definition 2.1 / Equation (4):
\[
\mathrm{MHLA}_\Theta(Z) = \sum_h V_h Z (Z^\top Q_h Z).
\]
For \(d=n=H=1\), \(Z=z\), \(V,Q\in\mathbb{R}\), this is exactly \(c z^3\) with \(c=VQ\).

## 3. Counterexample and Information-Theoretic Lower Bound

Fix a positive integer \(N\). Set \(p=a=1/(10N)\).

- \(D_0\): \((z,y)=(a,1)\) with probability 1.
- \(D_1\): \((z,y)=(a,1)\) with probability \(1-p\), and \((1,0)\) with probability \(p\).

Both distributions have inputs and labels in \(\{0,1,a\}\subset[0,1]\).

Under \(D_0\) the optimal population loss is 0 (achieved at \(c=1/a^3\)). Any predictor with excess risk \(\le 1/4\) must satisfy \(c\ge 1/(2a^3)\).

Under \(D_1\) the exact optimal coefficient is
\[
c^* = \frac{(1-p)a^3}{(1-p)a^6 + p}.
\]
Its population loss is minimal. The excess risk of the zero predictor (or the gap between the two regimes) satisfies the exact identity that the minimal loss under \(D_1\) equals \(1-p - \frac{(1-p)^2 a^6}{(1-p)a^6 + p}\), while any coefficient that is \(\varepsilon\)-optimal for \(D_0\) incurs loss \(\Omega(1/p^5)\).

Let \(e=(1-p)^N\) be the probability that \(N\) samples from \(D_1\) never contain the rare observation. The sets of \(\varepsilon\)-optimal coefficients for \(D_0\) and \(D_1\) are disjoint. If a randomized learner selects a coefficient that succeeds on \(D_0\) with probability \(q\), then the failure probability on \(D_0\) is at least \(1-q\) and the failure probability on \(D_1\) is at least \(e q\). The worse of these two quantities is minimized at \(q=1/(1+e)\), yielding an unavoidable failure probability of
\[
\frac{e}{1+e}.
\]
For \(N=100\), \(e\approx 0.9048\) and the unavoidable failure probability is \(47.50\%\), against the theorem’s promised maximum of \(25\%\). As \(p\to 0\) with \(N\) fixed the lower bound approaches \(50\%\).

This is a clean information-theoretic obstruction arising from the unrestricted scale of the predictor coefficient. Bounded inputs and labels alone do not repair it. The argument relies on the classical technique of constructing distributions that are hard to distinguish from finite samples, but the quantitative form \(e/(1+e)\) and the exact \(c^*\) are specific to the cubic structure of scalar linear attention.

All inequalities and the exact optimum are verified symbolically and numerically.

## 4. Separation of Empirical and Population Claims

Algorithm 1 correctly reduces empirical risk minimization for multi-head linear attention to a convex least-squares problem in the feature map of dimension \(O(d^2)\). That reduction is valid and distribution-free for the training loss.

The passage from uniform empirical excess to uniform population excess relies on a standard generalization bound whose constants depend on the Lipschitz constant of the loss or on the norm of the optimal predictor. In the scalar case that norm is \(1/a^3 = (10N)^3\), which grows with the sample size and is not controlled by the stated hypotheses. The claimed \(O(1/\varepsilon)\) sample complexity therefore cannot be distribution-independent.

## 5. Corrected Statement

Under the additional hypothesis that the optimal predictor satisfies \(\|c\| \le B\) (or that the feature map is well-conditioned with \(\lambda_{\min}\) bounded away from zero independently of the distribution), standard statistical learning theory supplies a sample complexity of order
\[
O\Bigl(\frac{B^2(d^4 + \log(1/\delta))}{\varepsilon}\Bigr)
\]
(or the analogous bound with \(1/\lambda_{\min}\)). The original proof sketch in Appendix D does not establish the distribution-free claim as printed.

## 6. Downstream and Novelty

The empirical algorithm and the identifiability results are unaffected. The population sample-complexity claim in Theorem 2.2 is not valid as a uniform guarantee. No prior corrections were located. The observation is an application of standard agnostic learning lower-bound techniques to the specific cubic form of scalar linear attention.

## 7. Limitations

- The counterexample uses a scalar instance; higher-dimensional cases may require additional conditioning assumptions but are not disproved here.
- No claim is made about the paper’s experimental sections.

## 8. Conclusions

Theorem 2.2’s distribution-independent sample complexity is false. The obstruction is information-theoretic: the unrestricted scale of the cubic coefficient forces an unavoidable failure probability of \(e/(1+e)\) (approaching \(50\%\)) on a pair of bounded distributions that are hard to distinguish from finite samples. The empirical least-squares reduction is correct. A valid population guarantee requires an explicit bound on the predictor coefficient.

## Bibliography

- NeurIPS 2025: Learning Linear Attention in Polynomial Time.  
  https://proceedings.neurips.cc/paper_files/paper/2025/file/e033b7666615284bba1db00f4f029322-Paper-Conference.pdf  
  arXiv:2410.10101  
- Kearns & Vazirani, *An Introduction to Computational Learning Theory*.  
- Standard references on uniform convergence and fat-shattering dimension for squared loss.

## Appendix

Verification code and raw numeric results are in `code/` and `results/`.
