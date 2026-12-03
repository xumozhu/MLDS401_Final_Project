# Question 6: Final Conclusions, Conceptual Framework & Recommendations

Synthesis of Questions 1–5 (`n = 9,535` subscriber-months, `1,731` digital subscribers, `4.02%` monthly churn).

---

## 1. Summary of Findings

All specifications — single-group models (Q2–Q4), the 15-predictor full model (Q5 F2), group LR tests, subscriber-clustered SEs, and 10-fold subscriber-grouped Lasso CV — point to the same four drivers:

| Category | Factors | Key Evidence |
| --- | --- | --- |
| **Retains customers** | **Tenure (`t`)**<br>**Regularity** (reading days/mo) | **Tenure:** −13% churn odds/mo (`p < 0.001`; Lasso `−0.285`).<br>**Regularity:** −2.6% odds/day (`p < 0.001`; −24%/SD in F2; Lasso `−0.192`). |
| **Drives churn** | **Next-month price (`nextprice`)**<br>**Trial-to-paid shock (`trial = 1`)** | **Price:** +9% odds/\$1 (`p < 0.001`; +37%/SD in F2; Lasso `+0.244`).<br>**Trial:** +43% odds (`p = 0.021`; 6.4% vs. 3.7% churn; 98% last 1 month). |
| **Indirect only (via habit)** | **Sports & News PVs**<br>**Desktop sessions** | Significant alone (sports −17%, news −27%, desktop −27%/SD), but **non-significant once regularity is added** (content LR `p = 0.77`, device LR `p = 0.64`). They retain readers only by driving repeat reading days (`r = 0.54–0.59`). |
| **No substantial direct effect** | **Intensity** (PVs/day)<br>**Crime, Life, Obits, Business, Opinion**<br>**Mobile & Tablet** | **Intensity:** `p = 0.14` with regularity (`p = 0.27` clustered; LR `p = 0.11`).<br>**5 sections, Mobile, Tablet:** `p > 0.15` in all models; dropped to `0` by Lasso. Device-mix shares also null (`p = 0.16`, `0.44`). |

**Model scope:** The 4-predictor model (`t + trial + nextprice + regularity`, AIC `3144`) beats the 15-predictor model (AIC `3158`). Pseudo-R² is `~0.027` (and Lasso `λ.1se` picks the null, though `λ.min` beats null in 9/10 folds, `t = 5.0`), so these results should guide *where to invest*, not individual churn scoring.

---

## 2. Conceptual Framework (DAG)

![Conceptual Framework DAG](figures/q6_conceptual_dag.png)

- **Pipes (mediators):** `Content (Sports, News) → Regularity → Churn` and `Device (Desktop) → Regularity → Churn`. Omitting regularity estimates total effects; controlling for it blocks the pipe and leaves ~0 direct effect.
- **Forks (confounders):**
  - *Unobserved Reader Interest (`U`):* Drives higher content use, regularity, intensity, and lower churn (and trial self-selection). Because `U` is unobserved, observational regularity effects are an upper bound — habit interventions must be **A/B tested**.
  - *Tenure (`t`):* Correlates with trial (`r = −0.48`, 98% of trials are at `t = 1`) and lowers churn via loyalty/survivor selection. Controlling for `t` isolates the post-trial bill shock.
- **Colliders:** Predicting Month `t+1` churn from Month `t` behavior prevents reverse causality and post-outcome colliders (e.g., `Price → Churn ← Regularity`). Note that `Regularity` is also a mild collider between `Content/Device` and `U`, which can nudge controlled direct effects slightly positive (consistent with `Mobile` flipping −7% → +4% and `Crime` +12% → +15%).

---

## 3. Managerial Recommendations

### 1. Hold base prices; use targeted discounts only
Model 1 revenue trade-off for a typical paid subscriber (`t = 4`, `trial = 0`, `8.3` reading days, `$19.99` base):

| Monthly Price | Pred. Monthly Churn | 1-Mo Expected Rev | 12-Mo Cumulative Rev |
| --- | --- | --- | --- |
| **\$19.99 (base)** | **4.19%** | **\$19.15** | **\$191.60** |
| **\$18.99 (−\$1)** | **3.86%** (−0.33 pp) | **\$18.26** (−\$0.89) | **\$185.26** (−\$6.34 / −3.3%) |
| **\$17.99 (−\$2)** | **3.54%** (−0.65 pp) | **\$17.35** (−\$1.80) | **\$178.40** (−\$13.20 / −6.9%) |

A blanket \$1 cut saves only ~3.3 subscribers per 1,000/month while forfeiting \$1/month on the ~96% who stay (and observational price effects likely overstate true elasticity).
- **Action:** Keep standard pricing (\$17.29–\$19.99) for tenured readers. Test a **step-up trial ramp** (\$1 Mo 1 → \$9.99 Mo 2–3 → \$19.99) and reserve **save-offers** strictly for the cancellation flow.

### 2. Win the first 30 days (trial-to-paid conversion)
Trialists read *more* during Month 1 (`13.5` vs. `8.3` days), then churn spikes to `6.4%` when full billing hits.
- **Action:** In Week 1, prompt beat selection (defaulting to **Sports** and **News**) and daily newsletter opt-in. Send a Day 21–25 value and billing preview so the first full-price bill isn't a shock.

### 3. Shift KPIs from page views to reading days — and A/B test
At the same 40 PVs/month, a habit reader (20 days × 2 PVs) has `3.3%` predicted churn vs. `4.6%` for a binge reader (2 days × 20 PVs).
- **Action:** Track `% reading ≥10 days/month` as the core retention KPI. Fund daily habit touchpoints (morning briefings, personalized digests, sports/news alerts) and run randomized holdouts measuring 60-day churn before scaling.

### 4. Reallocate away from low-return areas
- **No retention spend on new sections or device redesigns:** 5 sections, mobile, and tablet have zero direct effect (churn across main devices spans only 0.8 pp: 3.5%–4.3%). Keep devices working well as hygiene, not a retention lever.
- **No individual churn-scoring yet:** At pseudo-R² ≈ `0.027`, clickstream counts alone can't target individual cancelers. Focus on structural levers first; add billing/email/support signals if individual targeting is needed later.
