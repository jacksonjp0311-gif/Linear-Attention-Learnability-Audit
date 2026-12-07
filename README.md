# Linear-Attention-Learnability-Audit-v1.0.0

**Author:** James Paul Jackson  
**Date:** 7 December 2026  

Independent audit of Theorem 2.2 in *Learning Linear Attention in Polynomial Time* (NeurIPS 2025).

## Separate Verdicts

- **Mathematical correctness:** The distribution-independent sample complexity \(O((d^4+\log(1/\delta))/\varepsilon)\) is false. Scalar linear attention is \(c z^3\). For the pair \(D_0,D_1\) with \(p=a=1/(10N)\), the unavoidable failure probability is \(e/(1+e)\) where \(e=(1-p)^N\). At \(N=100\) this is \(47.50\%\) (approaches \(50\%\) as \(p\to 0\)). Exact \(D_1\) optimum is \(c^*=(1-p)a^3/[(1-p)a^6+p]\). Bounded data alone do not repair it when coefficients remain unrestricted.
- **Downstream implications:** Empirical least-squares reduction remains valid. Population guarantee requires an explicit predictor-coefficient bound. No experimental results are implicated.
- **Novelty:** Quantitative information-theoretic form \(e/(1+e)\) and exact \(c^*\) specific to the cubic scalar case, building on classical hard-distribution techniques. No prior corrections located.
- **Publication readiness:** Ready for human review.

## Reproduction

```bash
python3 code/verify_audit.py
```

## Limitations

See white paper Section 7. The obstruction is information-theoretic, not an optimizer defect.
