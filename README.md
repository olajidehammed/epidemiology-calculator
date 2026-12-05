# Epidemiology Calculator

A browser-based educational tool for calculating epidemiological measures from aggregate counts. The static interface and pure JavaScript calculation engine work offline after extraction. No backend, dependencies, tracking or patient records are required.

## Quick start

Open `docs/index.html` in a browser, choose an analysis, enter aggregate counts, and select Calculate. Export the resulting estimates, input counts and interval methods as CSV. Examples are fictional. For online deployment, enable GitHub Pages from `main` → `/docs`.

## Measures and methods

| Analysis | Measures | 95% confidence interval |
|---|---|---|
| Association | Risks, risk ratio, odds ratio, risk difference, attributable fraction among exposed | Wilson for risks; log-Wald for ratios; unpooled Wald for difference; no interval for attributable fraction |
| Diagnostic accuracy | Sensitivity, specificity, PPV, NPV, accuracy, positive and negative likelihood ratios | Wilson for proportions; log-Wald for likelihood ratios |
| Incidence | Rates per selectable person-time denominator and rate ratio | Approximate Poisson log-Wald |

For exposed outcome counts a,b and unexposed outcome counts c,d, risk ratio = [a/(a+b)]/[c/(c+d)], odds ratio = ad/(bc), and risk difference = a/(a+b) - c/(c+d). Log-RR SE is sqrt(1/a - 1/(a+b) + 1/c - 1/(c+d)); log-OR SE is sqrt(1/a+1/b+1/c+1/d). Intervals use z=1.959963984540054. Diagnostic likelihood ratios use sensitivity/(1-specificity) and (1-sensitivity)/specificity with log-ratio variances from the corresponding independent binomial proportions. Incidence log-SE is 1/sqrt(events); log-rate-ratio SE is sqrt(1/events_A+1/events_B). Wilson score intervals remain available for nonempty denominators with zero successes or failures.

## Example

40 exposed events and 160 exposed non-events versus 20 unexposed events and 180 unexposed non-events give RR=2, OR=2.25 and risk difference=10 percentage points.

## Test

Node.js 20 or newer; no npm dependencies.

```sh
node --test tests/epi.test.js
```

17 local tests cover hand calculations, confidence intervals, equal risks, zero cells, invalid inputs, diagnostic measures and rate scaling. GitHub Actions tests Node 22 and 24. The browser UI has not undergone automated browser interaction testing.

## Limitations

Unadjusted independent aggregate observations only. Approximate intervals can be unreliable with sparse counts. Zero-cell ratio intervals and boundary risk-difference intervals are withheld; no continuity correction or exact test is implemented. Undefined estimates are distinct from infinity. Risks are not valid population risk estimates from conventional case-control samples. Cross-sectional comparisons are prevalence measures. Predictive values depend on sampling and prevalence. Attributable fraction requires causal assumptions for causal interpretation. No stratification, clustering, weighting, adjustment or clinical decisions. Never enter identifiable data. AI coding assistance was used; review the calculations before applying them to real research.

## References

- UK public health technical guidance: https://fingertips.phe.org.uk/static-reports/public-health-technical-guidance/Basic_statistics/Odds_ratios_relative_risk.html
- Diagnostic accuracy definitions: https://www.ncbi.nlm.nih.gov/books/NBK557491/
- FDA statistical guidance: https://www.fda.gov/regulatory-information/search-fda-guidance-documents/statistical-guidance-reporting-results-studies-evaluating-diagnostic-tests-guidance-industry-and-fda
