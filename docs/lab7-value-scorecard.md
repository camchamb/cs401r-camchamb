# Lab 7 — Metrics, Economics, and Business Value

## 1. Metric Pyramid

The second system is **Track B, Offer Generation**. I built and evaluated its policy-grounded RAG path in staging; I did not promote it as a separately hosted production service. Churn is the deployed system. “Validated” below uses the lab's strict definition: both endpoints of the link must already be measured for the same population and window.

### Churn prediction

| Layer | Metric | Calculation | Owner | Update frequency | Threshold and decision |
|---|---|---|---|---|---|
| Model / system | Top-decile capture rate | Later churners in the highest-risk 10% / all later churners, using the 90-day label | CDO | Weekly after labels mature | If <0.25, freeze promotion and rerun evaluation; current measured value is 0.3136. |
| Model / system | p95 inference latency | 95th percentile of `ModelLatency`, converted from µs to ms | VP Technology | Five-minute telemetry; monthly SLO | If >20 ms for three consecutive periods, freeze deployment and investigate; measured steady state is about 4.1 ms. |
| Model output | Contactable queue coverage | Unique customers in daily top-decile queue / 2.1M active customers | VP Marketing | Daily | If outside 9.5–10.5%, stop campaign export and inspect scoring/deduplication. |
| Model output | High-risk score stability | PSI of current score distribution against approved baseline | CDO | Weekly | If PSI >0.20, hold new campaign selections pending data/model review. |
| User experience | Offer delivery rate | Delivered retention messages / messages sent to the selected queue | VP Marketing | Per campaign | If <98%, pause the next send and repair consent/address/channel failures. |
| User experience | Offer redemption rate | Customers redeeming within offer validity / delivered offers | VP Marketing | Weekly, finalized at 45 days | If <6% (generic-offer baseline), hold spend and test message/incentive variants. |
| Business outcome | 90-day incremental retention | Retention in randomized treatment minus retention in no-offer holdout, evaluated after 90 days | CDO | Quarterly cohort readout | If the 95% interval includes zero after the powered pilot, do not expand. |
| Business outcome | Incremental retained LTV | Incrementally retained customers × $340 less offer and delivery cost | CFO | Quarterly | Expand only if lower confidence bound is positive and benefit/cost is ≥3.0. |

**Adjacent causal links**

- Model/system → model output — **Assumed:** top-decile capture is known only after the 90-day outcome matures, whereas queue coverage is calculated when the daily list is exported, so the existing measurements do not share a window. Validate prospectively by freezing twelve weekly scored cohorts, recording each cohort's exported top-decile queue, waiting 90 days, and then joining matured outcomes to the original queue; the link is supported if every complete cohort has 9.5–10.5% queue coverage and at least 0.25 top-decile capture. **Assumed:** low p95 latency causes on-time queue delivery. Validate with a four-week operational study joining inference completion timestamps to Monday 6 a.m. export success.
- Model output → user experience — **Assumed:** selection into the high-risk queue improves redemption rather than merely finding customers who accept discounts. Validate by randomizing eligible high-risk customers between outreach and no outreach, stratified by loyalty tier.
- User experience → business outcome — **Assumed:** redemption causes 90-day retention and incremental LTV. Validate with an intent-to-treat randomized holdout that includes non-redeemers and observes the full 90-day outcome.

### Track B — offer generation

| Layer | Metric | Calculation | Owner | Update frequency | Threshold and decision |
|---|---|---|---|---|---|
| Model / system | Grounded-claim rate | Generated factual/policy claims supported by cited retrieved text / all factual/policy claims | Chief Privacy Officer | Every release; weekly sample | If <95%, block release and add claim validation/retrieval fixes; current small offline evaluation shows uneven faithfulness. |
| Model / system | End-to-end latency | p95 from request receipt through retrieval and generation | VP Technology | Five-minute telemetry | If p95 >2 seconds for three periods, fall back to approved templates and investigate. |
| Model output | Policy-valid offer rate | Offers passing automated tier, expiry, stacking, discount, and entitlement rules / generated offers | Chief Privacy Officer | Continuous; daily report | If <99.5%, suppress failed offers and block the release after two daily breaches. |
| Model output | Personalization completeness | Offers correctly naming an approved category and current loyalty benefit / evaluated offers | VP Marketing | Daily sample | If <95%, use the generic approved template and retrain prompts/retrieval. |
| User experience | Offer redemption rate | Unique recipients redeeming / delivered personalized offers | VP Marketing | Weekly; finalized at 45 days | If not above the 6% generic baseline after the powered test, hold expansion. |
| User experience | Complaint/opt-out rate | Complaints plus opt-outs attributable to an offer / delivered offers | VP Customer Experience | Daily | If >1%, stop the affected variant and review claims, frequency, and consent. |
| Business outcome | Incremental revenue per offer | Treatment revenue minus holdout revenue, divided by assigned recipients | CFO | 90-day cohort readout | Expand only if the lower 95% confidence bound exceeds offer and inference cost. |
| Business outcome | Incremental contribution margin | Treatment margin minus holdout margin minus incentive and AI cost | CFO | 90-day cohort readout | If ≤$0 per assigned recipient, redesign incentive depth before further rollout. |

**Adjacent causal links**

- Model/system → model output — **Validated:** grounded claims, policy validity, and personalization are evaluated on the same generated examples in the Track B harness. **Assumed:** meeting the two-second target preserves output quality under production load. Validate with a load test that scores latency and policy validity on the same 10,000 requests.
- Model output → user experience — **Assumed:** policy-valid personalization increases redemption over the generic 20% offer. Validate with a customer-level A/B/n test: generic control, personalized copy only, and personalized offer/copy.
- User experience → business outcome — **Assumed:** redemption is incremental rather than subsidizing customers who would buy anyway. Validate with a 90-day randomized no-offer holdout and intent-to-treat revenue/margin analysis.

## 2. Unit Economics

### 2a. Rate card pulled December 3, 2026

`ml.t3.large` is the only SageMaker resource in this rate-card sample. The other four entries price separate platform services actually used by NorthStar. The Pricing API endpoint is `us-east-1`, while each `regionCode=us-east-1` filter selects North Virginia pricing.

#### SageMaker Processing `ml.t3.large`

```powershell
aws pricing get-products --service-code AmazonSageMaker --region us-east-1 `
  --filters 'Type=TERM_MATCH,Field=instanceName,Value=ml.t3.large' `
            'Type=TERM_MATCH,Field=regionCode,Value=us-east-1' `
            'Type=TERM_MATCH,Field=usagetype,Value=USE1-Processing:ml.t3.large' `
  --max-results 100 --output json
```

Returned price dimension:

```json
{"usageType":"USE1-Processing:ml.t3.large","description":"$0.1 per Processing ml.t3.large hour in US East (N. Virginia)","beginRange":"0","endRange":"Inf","unit":"Hrs","pricePerUnit":{"USD":"0.1000000000"}}
```

#### AWS Glue ETL

```powershell
aws pricing get-products --service-code AWSGlue --region us-east-1 `
  --filters 'Type=TERM_MATCH,Field=regionCode,Value=us-east-1' `
            'Type=TERM_MATCH,Field=usagetype,Value=USE1-ETL-DPU-Hour' `
  --max-results 100 --output json
```

Returned price dimension:

```json
{"usageType":"USE1-ETL-DPU-Hour","description":"$0.44 per Data Processing Unit-Hour for AWS Glue ETL job","beginRange":"0","endRange":"Inf","unit":"DPU-Hour","pricePerUnit":{"USD":"0.4400000000"}}
```

#### AWS Glue crawler

```powershell
aws pricing get-products --service-code AWSGlue --region us-east-1 `
  --filters 'Type=TERM_MATCH,Field=regionCode,Value=us-east-1' `
            'Type=TERM_MATCH,Field=usagetype,Value=USE1-Crawler-DPU-Hour' `
  --max-results 100 --output json
```

Returned price dimension:

```json
{"usageType":"USE1-Crawler-DPU-Hour","description":"$0.44 per Data Processing Unit-Hour for AWS Glue crawler","beginRange":"0","endRange":"Inf","unit":"DPU-Hour","pricePerUnit":{"USD":"0.4400000000"}}
```

#### Amazon S3 Standard storage

```powershell
aws pricing get-products --service-code AmazonS3 --region us-east-1 `
  --filters 'Type=TERM_MATCH,Field=regionCode,Value=us-east-1' `
            'Type=TERM_MATCH,Field=volumeType,Value=Standard' `
  --max-results 100 --output json
```

Returned first-tier price dimension (the response also returned the lower next-450-TB and over-500-TB tiers):

```json
{"usageType":"TimedStorage-ByteHrs","volumeType":"Standard","description":"$0.023 per GB - first 50 TB / month of storage used","beginRange":"0","endRange":"51200","unit":"GB-Mo","pricePerUnit":{"USD":"0.0230000000"}}
```

#### Amazon CloudWatch standard-resolution alarm

```powershell
aws pricing get-products --service-code AmazonCloudWatch --region us-east-1 `
  --filters 'Type=TERM_MATCH,Field=regionCode,Value=us-east-1' `
            'Type=TERM_MATCH,Field=usagetype,Value=CW:AlarmMonitorUsage' `
  --max-results 100 --output json
```

Returned price dimension:

```json
{"usageType":"CW:AlarmMonitorUsage","description":"$0.10 per alarm metric month (standard resolution) - US East (Northern Virginia)","beginRange":"0","endRange":"Inf","unit":"Alarms","pricePerUnit":{"USD":"0.1000000000"}}
```

| Resource actually used | Returned usage type | Returned description | Rate |
|---|---|---|---:|
| SageMaker Processing `ml.t3.large` | `USE1-Processing:ml.t3.large` | `$0.1 per Processing ml.t3.large hour in US East (N. Virginia)` | $0.100/hr |
| AWS Glue ETL | `USE1-ETL-DPU-Hour` | `$0.44 per Data Processing Unit-Hour for AWS Glue ETL job` | $0.440/DPU-hr |
| AWS Glue crawler | `USE1-Crawler-DPU-Hour` | `$0.44 per Data Processing Unit-Hour for AWS Glue crawler` | $0.440/DPU-hr |
| Amazon S3 Standard storage, first 50 TB | `TimedStorage-ByteHrs` | `$0.023 per GB - first 50 TB / month of storage used` | $0.023/GB-mo |
| Amazon CloudWatch standard-resolution alarm | `CW:AlarmMonitorUsage` | `$0.10 per alarm metric month (standard resolution) - US East (Northern Virginia)` | $0.100/alarm-mo |

As a usage cross-check, November Cost Explorer reported 0.641111 Glue ETL DPU-hours, 0.036611 crawler DPU-hours, and 39,996 Feature Store writes. These are cumulative lab activity rather than one-pass measurements, so the production model below uses the four measured single-pass Glue runs instead.

### 2b. Churn cost per 1,000 predictions

Production volume is 2.1M customers × 30 daily scores = **63M predictions/month**.

The pipeline scale factor comes from the case rather than customer count alone:

- Store: $3.2B × 72% / $87 = 26.483M transactions/year.
- Online: $3.2B × 28% / $112 = 8.000M transactions/year.
- Total: 34.483M / 19,500 lab rows = **1,768.35×**.

The lab specifies 19,500 rows as the calibration input for the measured Glue usage. That denominator is transaction-grain: the raw schema has one `transaction_id` per row, and Glue's transform deduplicates transactions before producing customer features. The current jobs are full refreshes, not incremental loads: `transform.py` reads the entire `raw/customers/` prefix and overwrites `processed/customers/`; `feature_engineer.py` then reads the entire processed prefix and overwrites the feature output. The cost model therefore assumes NorthStar preserves that architecture and processes a full annual transaction snapshot nightly. If production changes to daily incremental ingestion, the appropriate scale factor becomes approximately **(34.483M / 365) / 19,500 = 4.84×**, and this line must be recalculated rather than reusing the full-refresh estimate.

The four identical-input passes measured 430, 400, 380, and 502 DPU-seconds; I use the 428-second mean and preserve the 380–502 range as uncertainty. A full-refresh production nightly pass is 428 / 3,600 × 1,768.35 = 210.25 DPU-hours. Thirty passes use 6,307.10 DPU-hours. The result changes by about ±15% across the observed run-to-run range, but the architecture conclusion does not change.

| Component | Monthly arithmetic | Cost / 1,000 |
|---|---:|---:|
| Persistent inference | 730 hr × 0.115 = 83.95; then / 63,000 thousand-prediction units | $0.001333 |
| Amortized training | 0.13611111 measured `ml.m5.large` hr × $0.115/hr = $0.015653 per weekly model; $0.015653 / 14,700 thousand-prediction units in its seven-day life | $0.000001 |
| Feature Store reads | 63M / 1M × 0.25 = 15.75; then / 63,000 | $0.000250 |
| Churn allocation of pipeline | (6,307.10 × 0.44) / 3 systems = 925.04; then / 63,000 | $0.014683 |
| **Allocated infrastructure cost** | Sum | **$0.016267 per 1,000 predictions** |

This unit metric intentionally contains the four components required for churn unit economics: training, inference, Feature Store reads, and allocated Glue ETL/crawler cost. It is not a fully loaded business cost: human labor, campaign delivery, incentives, offer-generation inference, and shared tooling remain in the platform budget below. Glue is allocated equally across the three AI systems because workload-specific DPU consumption is not instrumented; this is a planning assumption, not a measured usage split. Of the $27.14 beyond Glue in the $2,802.27 data-platform category, $15.75 is already included as churn Feature Store reads; the remaining $11.39 of writes and storage stays as shared platform overhead rather than being double counted in this four-component unit metric.

### 2c. Monthly platform cost for all three systems

| Category | Monthly cost $ | Stated assumption |
|---|---:|---|
| Compute (training) | 0.07 | Weekly SageMaker managed-spot `ml.m5.large` retraining: 0.13611111 measured hr/run × 52/12 runs × $0.115/hr. |
| Compute (inference) | 83.95 | One persistent `ml.m5.large` churn endpoint, 730 hr/month. |
| Data pipeline, storage, transfer | 2,802.27 | Nightly production-scaled Glue plus Feature Store reads/writes and planning allowances for 10 GB online and 100 GB S3 storage. Glue appears here exactly once. |
| Third-party APIs and services (Bedrock) | 4,828.67 | Track B: 910,000 weekly-decile offers/month at 2,000 input + 250 output tokens. Track C: 260,400 routine contacts/month at 3,000 + 500 tokens. Claude Haiku 4.5 US-profile assumption is 1.10/5.50 per million input/output tokens. |
| Human labor | 12,800.00 | 160 hr/month shared platform/campaign operations × required 80/hr. |
| Platform and tooling | 4.98 | Ten custom metrics, six alarms, 100k API calls, 65 build-minutes, daily Evidently, and the free serverless MLflow App. |
| **Total** | **20,519.93** | Sum of machine-checkable current-state rows in [`lab7-cost-model.csv`](lab7-cost-model.csv). |

This is **24.1% of the $85,000/month budget**, leaving about 75.9% uncommitted. Human operating capacity and Bedrock usage assumptions matter far more than prediction compute. The token rates were checked against the [AWS Bedrock pricing page](https://aws.amazon.com/bedrock/pricing/) on 2026-12-02 because the Price List API is incomplete for Bedrock output tokens.

### 2d. Optimization: replace the always-on churn endpoint with Batch Transform

Current persistent inference is 730 × 0.115 = **83.95/month**. A conservative daily three-hour `ml.m5.large` Batch Transform job is 3 × 30 × 0.115 = **10.35/month**. Savings are **73.60/month, or 87.7%**. This is modest beside labor but removes waste without reducing scoring volume.

The tradeoff is operational: there is no synchronous prediction API between batches. Lab 6 availability and p95 request-latency SLOs therefore do **not** survive and must be replaced with “daily batch complete before campaign cutoff” and batch-runtime SLOs. The prediction-quality (top-decile capture ≥0.25) and loyalty-tier fairness-gap (≤10 percentage points) SLOs survive unchanged. The case requires weekly scores by Monday 6 a.m.; a scheduled batch satisfies that business requirement, with a daily schedule providing additional margin.

## 3. Executive Value Scorecard

## NorthStar AI Platform — Q4 2026 Value Scorecard

### Platform Summary

NorthStar built a shared platform to identify customers likely to leave and produce policy-grounded, personalized retention offers. It addresses a $128.5M annual churn problem, but value has not yet been causally demonstrated; the next investment should fund a controlled business trial, not an unmeasured broad rollout.

### Systems in Production

| System | Business Metric | Current Performance | vs. Target | Status |
|---|---|---|---|---|
| Churn Prediction | Annual customers retained by outreach | Not yet measured; projected at about 118,541 reachable would-be leavers if held-out performance transfers to production | The four-point churn reduction requires 84,000 saves | Action Required |
| Offer Generation (staging) | Incremental 90-day margin per assigned customer | Not yet measured; only policy/quality tests exist | Must beat generic-offer control after incentive and AI cost | Watch |

### Can We Hit the Stated Target?

Reducing annual churn from 18% to 14% requires retaining **2.1M × 4% = 84,000 customers/year**. The contact list is limited to 210,000 customers. Using my measured Recall@10% of **0.3136 (31.36%)** from the Lab 3 held-out test set projects **2.1M × 18% × 31.36% = 118,541 customers who would otherwise leave** into that list. This is a conditional projection, not a confirmed production count: it assumes the held-out sample represents production, the same leakage-controlled 90-day label and top-decile procedure are used, and performance transfers without degradation. Under those assumptions, the offer must save **84,000 / 118,541 = 70.9% of the true would-be leavers reached**, equivalent to 40.0% of every contacted customer.

That should not be represented as on track. A 2024 Fiserv/Javelin buyer survey reported a **9 percentage-point** retention improvement for organizations above $500M after incentive programs, based on respondents' estimated before/after rates—not randomized causal estimates ([source](https://www.carat.fiserv.com/content/dam/carat/us/en/pdf/gift-solutions-buyer-insights-survey.pdf#page=28), accessed 2026-12-02). NorthStar needs a 70.9% save rate inside an unusually difficult at-risk group. A large randomized field experiment also found that proactive plan recommendations increased three-month churn from 6.4% to 10.0%, showing why NorthStar must measure rather than assume offer impact ([Ascarza, Iyengar & Schleicher](https://www.hbs.edu/ris/download.aspx?name=ascarza_iyengar_schleicher_jmr_16.pdf), 2016).

At a planning **20% incremental save rate among true would-be leavers**, the current list would retain about 23,708 customers, reduce annual churn by **1.13 percentage points** to roughly **16.87%**, and preserve about **$8.06M** in lifetime value before incentives. To reach 14%, NorthStar must expand contact coverage, substantially improve who appears in the contactable group, raise proven offer conversion, or combine all three. Even perfect ranking within a 10% contact cap places only 210,000 people in reach; the offer would still need to save 40% of them.

### Attribution

Run a customer-level randomized holdout among eligible top-decile customers, stratified by loyalty tier and channel. The counterfactual is business-as-usual: customers receive no AI-triggered retention offer and remain eligible for ordinary non-retention marketing. Measure assigned cohorts by intent to treat after the full 90-day outcome window, including recipients who ignore or reject the offer. Confidence is **low today** because no production business outcome or randomized counterfactual has been observed; it can become high after a powered, pre-registered trial with stable assignment and complete 90-day purchase data.

### Investment Recommendation

| System | Recommendation | Rationale |
|---|---|---|
| Churn Prediction | Hold | Keep operating the list, but do not claim the 14% target until a randomized trial measures the save rate; revise the target to the measured treatment effect. |
| Offer Generation | Hold | Finish policy validation and test incremental 90-day margin against the generic offer before promotion. |

### Open Questions

What fraction of true would-be leavers can an offer actually save? Does personalized content outperform generic content after discount cost? Which customers are persuadable rather than merely high-risk? Close these gaps with the randomized holdout, a generic-versus-personalized treatment arm, and joined assignment/delivery/redemption/purchase records observed for 90 days.

## 4. Value Methodology Note

## Value Methodology Note: Churn Prediction

| Field | Value |
|---|---|
| 1. System name | NorthStar Churn Prediction |
| 2. Business objective | Rank active customers by 90-day churn risk so a fixed contact budget reaches more customers who would otherwise leave than the current recency-based selection rule. |
| 3. Value dimension (efficiency / revenue / risk / experience) | Revenue, with experience and margin guardrails. |
| 4. Primary metric | Incremental 90-day retained customers per 1,000 eligible customers assigned to model-based selection versus recency-rule selection. |
| 5. Guardrail metrics (>=2) | Incremental contribution margin per assigned customer >0; complaint/opt-out rate ≤1%; loyalty-tier treatment-effect gap ≤10 percentage points where adequately powered. |
| 6. Attribution method | Pre-registered customer-level randomized policy test, stratified by loyalty tier and preferred channel. Within equal-sized assignment arms, the treatment arm fills its fixed contact quota by model rank and the control arm fills the same quota using the existing recency rule; both receive the identical generic offer. Analyze all eligible customers by their assigned selection policy. |
| 7. Counterfactual | Without Churn Prediction, the retention team selects marketable customers whose `days_since_last_purchase` exceeds 60, excludes customers without channel consent or already contacted in the campaign period, and sends the same generic 20% discount until the contact quota is full. The control arm follows that exact rule and receives no model rank. |
| 8. Measurement window | Rolling quarterly cohorts, with assignments frozen at scoring and each cohort held open until its 90-day label matures; no final result is issued from an incomplete cohort. |
| 9. Time to observe outcome | 90 days after assignment, matching the forward-looking churn label. Delivery and redemption are early indicators only, never substitutes for the outcome. |
| 10. Confidence level (Low / Medium / High) | Low now because only ranking performance is measured; Medium after one powered 90-day cohort; High after replication across two seasons. |
| 11. Known confounders | Seasonality, concurrent promotions, store closures, inventory shortages, channel deliverability, customer contact preferences, loyalty-tier changes, and spillover from ordinary campaigns. Random assignment balances expected confounders; campaign suppression prevents contamination. |
| 12. Financial conversion logic | Additional retained customers under model-based selection versus recency selection × $340 LTV, less the churn system's inference, allocated data-pipeline, delivery, incentive, and incremental service costs. Report intent-to-treat net value and its confidence interval; do not multiply the 22% sampled 90-day rate by the annual population. |
| 13. Metric owner and review cadence | Maya Chen owns the Churn Prediction value metric and quarterly 90-day outcome review; David Park operates both equal-budget campaign arms; Robert Hess approves expansion after quarterly net-value review. |

## 5. Measurement Reflection

The weakest churn-pyramid assumption is **offer redemption → 90-day incremental retention**. Redemption can subsidize a purchase that would have happened anyway, and self-selecting redeemers are not a valid counterfactual. I would randomize **25,000** eligible top-decile customers 1:1 between the current offer and no retention offer, stratifying by loyalty tier and channel, and follow everyone for 90 days. With a 22% control outcome rate and a two-sided 5% test, 10,000 per arm provides only about 72% power for a 1.5-percentage-point absolute difference; approximately 12,260 per arm is required for 80%, so 12,500 per arm provides a small buffer. The 22% input is the observed positive rate in the selected 3,000-customer Lab 3 test sample over a 90-day label window—not a population estimate and not the same quantity as NorthStar's 18% annual business-case churn. The final pre-registered calculation must replace it with a pilot estimate from the eligible production population. Success requires a positive intent-to-treat retention effect whose 95% interval excludes zero and positive contribution margin after incentives.

The weakest Track B assumption is **policy-valid personalization → higher redemption than the generic offer without margin loss**. I would assign 30,000 eligible customers equally to generic control, personalized copy with the same incentive, and personalized copy plus a policy-approved tailored incentive. Observe delivery, redemption, purchase margin, complaints, and 90-day retention. Success requires the personalized-copy arm to improve redemption by at least two percentage points versus generic while keeping complaint rate ≤1% and incremental contribution margin positive; the tailored-incentive arm must also beat personalized copy on net margin, not merely redemption.

The **business-outcome layer is least observed**. The platform has scores, latency, drift, generated responses, and offline evaluations, but it lacks durable treatment assignment, suppression, delivery, redemption, incentive-cost, and 90-day outcome joins. Add a campaign-assignment table with immutable experiment/variant IDs, instrument channel events, join loyalty/POS/e-commerce transactions, and schedule a 90-day cohort-finalization job and dashboard. Engineering should take roughly two two-week sprints; the first valid outcome still arrives 90 days after the first clean assignment.
