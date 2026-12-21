# Cost model · 1.0.1

[Report](../implementation-report.md) · [CSV inputs](cost-model.csv) · [Português](cost-model.pt-BR.md)

## Reproduce the estimate

The [CSV](cost-model.csv) is the single source for rates and quantities in the three scenarios. Import with comma delimiters and decimal points. Column D holds USD per unit. Columns F through I represent the current, conservative, base and favorable cases. Each scenario replaces the current case independently. Quantities and labor rates are hypothetical. All tables use USD, decimal points and no thousands separators for direct comparison.

1. In a blank cell calculate `B = SUMPRODUCT($D$2:$D$11,F2:F11)` for the monthly baseline. Replace F with G, H or I for optimized monthly cost `M`. Use `K = SUMPRODUCT($D$12:$D$13,H12:H13)` for base setup, changing H for other cases.
2. Gross monthly savings `G` compare only rows 2–5 before and after. Additional monthly cost `A` is the change in rows 6–11, including the credit for displaced Standard GETs. Net `N = G − A = B − M`. Reduction is `100 × N / B`. Only row 11 is non-AWS recurring spend.
3. Annual costs are `12B` and `12M`. Annual recurring savings are `12N`. Net benefits over 12 and 36 months are `12N − K` and `36N − K`. Simple payback is `K / N` months if `N > 0`. Round only final outputs to cents, percentages and months to two decimals. Display precision supports reconciliation, not forecast certainty.

## Price evidence

Consulted 2026-12-21. South America (São Paulo), `sa-east-1`, USD. The two AWS Price List files below are dated snapshots. Match `source` to `SKU`, `TermType=OnDemand`, `StartingRange=0`, `EffectiveDate=2026-12-01`. Use `PricePerUnit` per individual request even when descriptions quote batches. The public files allow direct verification without an AWS account or a saved calculator estimate.

- [AmazonEC2 · 20261219005551](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/20261219005551/sa-east-1/index.csv) (204 MB). Linux, shared tenancy, Used, no preinstalled software, `RunInstances`. No commitments or credits. The endpoint name identifies the distribution host. The product region is São Paulo.
- [AmazonS3 · 20261214230727](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/20261214230727/sa-east-1/index.csv) · [Billing rules](https://aws.amazon.com/s3/pricing/). General purpose buckets. Assume total applicable Standard usage stays within the first 51200 GB. Select `S3-SIATransition` for Lifecycle. GB denotes 2³⁰ bytes here.
- [CE](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/) · [Console](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) · [CO](https://aws.amazon.com/compute-optimizer/pricing/). Standard daily console views and standard recommendations have zero incremental fee. No custom billing views, hourly data, API calls or enhanced infrastructure metrics. Existing monitoring is held constant. Reprice before extending features.
- LAB is an internal planning assumption of USD 40 per person-hour including overhead. Setup allows 8 hours for allocation, 20 for testing and resizing, 12 for data review and transition. Two extra hours per month cover reconciliation and review. Validate with the employer before budgeting.

## Base calculation

| Item | Current quantity × rate | Proposed quantity × rate | Proposed USD |
| --- | ---: | ---: | ---: |
| m5.xlarge | 5840 × 0.306 | 2920 × 0.306 | 893.52 |
| m5.large | 0 × 0.153 | 2920 × 0.153 | 446.76 |
| Standard | 16384 × 0.0405 | 8192 × 0.0405 | 331.78 |
| Standard-IA | 0 × 0.0221 | 8192 × 0.0221 | 181.04 |
| GET Standard | 153600 × 0.00000056 | 120832 × 0.00000056 | 0.07 |
| GET Standard-IA | 0 × 0.000001 | 32768 × 0.000001 | 0.03 |
| Retrieval | 0 × 0.01 | 256 × 0.01 | 2.56 |
| CE / CO | 0 | 1 × 0 + 8 × 0 | 0.00 |
| Monthly review | 0 | 2 × 40 | 80.00 |
| **Monthly** | **2450.68** | | **1935.76** |
| Transition, once | 0 | 1048576 × 0.00001 | 10.49 |
| Setup labor, once | 0 | 40 × 40 | 1600.00 |

`G = 2920 × (0.306 − 0.153) + 8192 × (0.0405 − 0.0221) = 597.4928`

`A = 32768 × (0.000001 − 0.00000056) + 256 × 0.01 + 2 × 40 = 82.57441792`

`N = 597.4928 − 82.57441792 = 514.91838208`

## Contingency only · rollback costs

The planned USD 1610.49 covers implementation. The following exposures are separate from setup and the three CSV scenarios. No probability or contingency reserve is assumed.

**EC2.** Drain, stop, restore the former type and restart one worker at a time in a maintenance window. Four workers back on `m5.xlarge` for a full month would give up `4 × 730 × (0.306 − 0.153) = USD 446.76` versus the proposal. This is lost savings while the larger size runs. There is no separate resize fee in this calculation. Additional capacity, interruption and engineering time depend on the recovery window and available headroom.

**S3.** Stop future transitions and exclude restored keys from the rule. Disabling the rule leaves existing objects in Standard-IA. Assume a same-region copy of all 8192 GB to Standard after at least 30 days in IA, with one successful `CopyObject` per 8 MiB object. The source incurs retrieval and the destination determines request pricing. No separate client GET is assumed.

| Potential one-time charge | Calculation | USD |
| --- | ---: | ---: |
| Standard-IA retrieval | 8192 × 0.01 | 81.92 |
| COPY to Standard | 1048576 × 0.000007 | 7.34 |
| **Estimated subtotal** | | **89.26** |

This subtotal excludes verification, retries and duplicate storage. With versioning enabled, copying to the same key retains the previous version as noncurrent and billable. A separate key also creates overlap. Check holds and verify the new copy before any authorized cleanup. Early removal or overwrite can incur the remaining 30-day minimum. Check actual version lifetimes to avoid counting the same days twice. Returning to Standard also reverses the class savings for future months.

For either change, value extra labor at USD 40 per person-hour under LAB. Hours, temporary capacity, overlap duration and business interruption are unknown. Scope and price those items at the incident date. USD 89.26 is neither a ceiling nor a complete recovery budget.

Sources checked 2026-12-21. Use São Paulo Standard COPY SKU `EFD42GHQBGKAPBHU` in the regional catalog above and the CSV rate for retrieval. See [CopyObject charges](https://docs.aws.amazon.com/AmazonS3/latest/API/API_CopyObject.html), [versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/versioning-workflows.html), [storage minima](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) and [instance type changes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/change-instance-type-of-ebs-backed-instance.html).

## Sensitivity and limits

Each case preserves 8 × 730 instance-hours (8760 hours per year per worker), 16384 GB and 153600 whole-object reads per month. Each 8 MiB object takes one GET, so 128 GETs retrieve 1 GB. One transition per eligible object occurs once. Total reads include test samples. The cohort is closed, with no new writes, listing jobs, replication changes or early deletions. Reads stay within the region on a path with no incremental network charge. Recalculate if routing, egress, encryption requests, versions or retention change.

| Assumption or result | Conservative | Base | Favorable |
| --- | ---: | ---: | ---: |
| Workers resized | 2 | 4 | 6 |
| GB moved | 4096 | 8192 | 12288 |
| IA GB read/month | 1024 | 256 | 64 |
| Gross/month | 298.75 | 597.49 | 896.24 |
| Added/month | 90.30 | 82.57 | 80.64 |
| AWS cost/month | 2162.23 | 1855.76 | 1555.08 |
| Total/month | 2242.23 | 1935.76 | 1635.08 |
| Recurring cost/year | 26906.75 | 23229.12 | 19620.99 |
| Net savings/month | 208.45 | 514.92 | 815.60 |
| Reduction | 8.51% | 21.01% | 33.28% |
| Net recurring savings/year | 2501.38 | 6179.02 | 9787.15 |
| Setup | 1605.24 | 1610.49 | 1615.73 |
| Net benefit, year 1 | 896.14 | 4568.53 | 8171.42 |
| Net benefit, 36 months | 5898.91 | 16926.58 | 27745.71 |
| Payback, months | 7.70 | 3.13 | 1.98 |

Assume four worker pairs and four 4096 GB partitions. Peak demand could limit resizing to one pair, allow two or leave three eligible. Frequent audit searches could concentrate 1024 GB of reads on one moved partition. The base assumes occasional reconciliation across two partitions. In the favorable case most queries hit recent records left in Standard. These are joint stress cases without assigned probabilities.

One fewer approved worker reduces monthly savings by `730 × 0.153 = 111.69`. Another 100 GB of full reads shifted from Standard to IA costs `100 × (0.01 + 128 × 0.00000044) ≈ 1.01`. If no resize passes, base storage alone after all review labor saves about USD 68.16/month. Keeping full setup cost then makes year 1 negative. Require a new decision in that case.

Time starts at full cutover with setup charged upfront. A month of delay within a fixed first year removes one month of savings. Assume flat rates and demand, no discounting, taxes, growth or rollback charges. Existing disks, monitoring, networking, backups, support and unrelated systems are outside the comparison. No new capacity is budgeted for tests. If existing test capacity or approved retention is insufficient, stop and rebuild the estimate.
