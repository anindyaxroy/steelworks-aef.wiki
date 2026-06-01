# Assessment Framework

## Health Score Formula
healthScore = Σ (weight_i × adjustedScore_i) × 10
adjustedScore_i = raw_score_i              (positive dimensions)
adjustedScore_i = (11 − raw_score_i)       (inverse dimensions)

## 10 Dimensions

| Dimension | Weight | Inverse? |
|---|---|---|
| Business Criticality | 15% | No |
| Technical Debt | 12% | Yes |
| Integration Complexity | 10% | Yes |
| Security Posture | 12% | No |
| Data Quality | 10% | No |
| Supportability | 8% | No |
| Cloud Readiness | 8% | No |
| Cost Efficiency | 8% | No |
| Resilience | 9% | No |
| User Satisfaction | 8% | No |

## Recommendation Rules (first match wins)

| Priority | Outcome | Conditions |
|---|---|---|
| 1 | RETIRE | Criticality ≤ 2 AND TechDebt ≥ 7 |
| 2 | REPLACE | TechDebt ≥ 8 AND Security ≤ 3 |
| 3 | REPLACE | CloudReadiness ≤ 2 AND Supportability ≤ 3 |
| 4 | REPLATFORM | TechDebt ≥ 6 AND CloudReadiness ≤ 4 |
| 5 | OPTIMISE | Criticality ≥ 8 AND Health ≥ 65 |
| 6 | RETAIN | Health ≥ 70 |
| 7 | REVIEW | No other rule matches |

## Configuring Weights
Edit `data/seed/assessmentFramework.json` — no code changes needed.
Run `npm run validate-data` to verify integrity after changes.