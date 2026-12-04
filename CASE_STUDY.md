# Engineering case study

## Problem and design
Pharmaceutical inventory decisions require reliable calculations and accountable approvals. Use deterministic structured parameters for business tools rather than relying on a small LLM to generate valid arguments. Keep forecasting separate from policy retrieval and keep AI read-only.

## Evaluation-driven improvement
V10: 131 regression tests passed; 13/14 live scenarios passed. The unknown-policy case failed `policy_source_relevance`. V10.1 excluded generic terms and introduced topical matching and a conservative 60% coverage heuristic. Fifteen targeted tests were added. The same live suite subsequently passed 14/14; 146 regression tests passed. This is a fixed-suite improvement of 7.14 percentage points, not a population accuracy estimate. The filter can reject valid unfamiliar wording; semantic retrieval is not covered by this improvement except its lexical fallback.

## Deployment engineering
Three local containers: FastAPI, Streamlit and read-only enterprise connector. The API initially returned HTTP 500 because of a telemetry compatibility failure. A working combination was verified: FastAPI 0.165.0, Starlette 1.10.0, OpenTelemetry API 1.45.3. Two versions changed, so the individual root dependency was not isolated. V10.1 uses a read-only source mount rather than a new immutable image. Review dependency security before external deployment.

## Business value illustration
Assume 15 minutes manual review, 5 minutes assisted review including human review, 10 tasks/week, 48 weeks/year and EUR 25/hour. (15−5) × 10 × 48 / 60 = 80 hours/year; gross time value EUR 2,000/year. Not observed savings, net ROI or a company-specific estimate. Validate with timed user studies and include deployment and operating costs before business adoption.

## Next validation
Expand holdout prompts with independently authored paraphrases and out-of-domain topics; measure false abstentions, repeated cold/warm latency, concurrent load, clean-install reproducibility and role separation. Production adoption would require approved real data, validated SOPs, security review, monitoring, recovery testing and stakeholder acceptance.
