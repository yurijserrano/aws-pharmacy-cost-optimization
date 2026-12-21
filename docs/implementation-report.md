# AWS Services Implementation Report

**Cost Optimization for Pharmaceutical Retail Operations**

| Project start date | Fictional company | Project owner | Document version |
| --- | --- | --- | --- |
| 2026-12-21 | Umbrella Corporation | Yuri Serrano | 1.0.1 |

[Português](implementation-report.pt-BR.md) · [Cost model](appendices/cost-model.md) · [Project](../README.md)

> Educational proposal for the DIO challenge. The name Umbrella Corporation is a fictional reference to Capcom’s Resident Evil. The pharmacy chain and its operations are invented independently of the franchise. No affiliation with Capcom or AWS. No deployment, customer data, bills or measured savings.

## 1. Executive Summary

Authorize a pilot only if the chain can isolate background processing from checkout and document searches from clinical workflows. Under the base assumptions, resizing four workers and moving half of a closed document collection to a less expensive storage class would cut monthly cost from USD 2450.68 to USD 1935.76 including review labor. That leaves USD 514.92 per month (21.01%) and USD 4568.53 over the first full year after setup.

## 2. Introduction

The decision is how to spend less while keeping stock information timely and stores able to sell. The proposal uses cost allocation to locate spend, performance evidence to test capacity and access history to choose storage. Finance would verify the outcome against comparable demand after each change.

## 3. Business Context

Assume 80 Brazilian pharmacies and one distribution center. Stores post sales to a dedicated transaction system. A durable queue feeds separate workers that reconcile inventory, synchronize stores, prepare replenishment orders and export administrative reports. Demand peaks after promotions and at month-end. Delayed updates could send stock to the wrong store even if checkout stays online.

A second workload holds sealed batches of historical stock movements and supplier reconciliation reports. Staff occasionally consult these records during audits. Prescriptions, active sales records and recovery copies stay on their existing paths. The business accepts retries for historical searches but requires timely access to operational records.

## 4. Problem Statement

Identical machines run around the clock despite uneven demand across queues. Meanwhile every document receives the same storage treatment regardless of access frequency. A combined bill hides which team could safely act. The first question is whether fewer resources per worker would still clear peak queues. The second is whether retrieval charges and lower storage availability are acceptable for each partition.

## 5. Scope and Assumptions

All operational figures, limits and costs of labor are planning assumptions. Public price evidence appears in the appendix.

- **Location and billing.** South America (São Paulo), `sa-east-1`, close to the assumed users. USD list prices as consulted on 2026-12-21. No discounts, taxes or currency conversion. Scope covers only the lines below and incremental work.
- **Compute.** Eight independent, stateless Linux On-Demand `m5.xlarge` instances, paired across two Availability Zones, 730 hours each per average month. Assume four candidates show peak-window p95 CPU of 15% and memory use of 2.5 GiB each. If load doubles in the surviving zone and usage scales linearly, the smaller worker would use about 60% CPU and 5 GiB. Only testing can confirm this assumption. Other workers may be busier. Existing monitoring includes memory, disk, network, queue age and application errors.
- **Storage.** Four dedicated 4096 GB partitions in S3 Standard with separate prefixes, all objects 8 MiB and older than 90 days. Assume approved retention for the full 36-month projection. Existing access records support attribution of 153600 full GETs/month. No ongoing ingestion into this cohort.
- **Continuity.** Preserve checkout availability of at least 99.95% per month and p95 stock update time of at most 5 minutes. Keep existing backup policies, recovery time objective of 2 hours and recovery point objective of 15 minutes for operational data. Historical lookups may be retried within one business day.

## 6. Current Cost Baseline

| Monthly driver | Quantity | USD/month |
| --- | ---: | ---: |
| Worker capacity | 5840 instance-hours | 1787.04 |
| S3 Standard | 16384 GB | 663.55 |
| GET Standard | 153600 | 0.09 |
| **Total** | | **2450.68** |

The unrounded monthly sum yields USD 29408.14 per year. Compute accounts for about 73% of the selected baseline, so validate worker capacity first. This subset excludes checkout, databases, disks, recovery infrastructure and other unchanged costs. Its reduction percentage cannot be applied to the entire AWS bill.

### Current and proposed architecture

Hypothetical base case. Gray marks unchanged operations, blue the assets under review and green the proposed changes. Dashed arrows indicate analysis only. In this illustration each eligible pair spans both zones. The document collection is separate from the sales path.

```mermaid
flowchart TB
    stores["80 pharmacies"] --> sales["Transaction system<br/>Outside scope"]
    sales --> queue["Durable queue<br/>Asynchronous inventory updates"]
    queue --> ec2["EC2 workers · 2 zones<br/>4 m5.xlarge per zone"]
    ec2 -->|Resize 4 workers| target["EC2 proposal · per zone<br/>2 m5.xlarge + 2 m5.large"]
    co["AWS Compute Optimizer<br/>Sizing advice"] -.-> target
    s3["Historical records today<br/>16384 GB in S3 Standard"] -->|Lifecycle| tier["S3 proposal<br/>8192 GB in Standard<br/>8192 GB in Standard-IA"]
    ce["AWS Cost Explorer<br/>Billing analysis"] -.-> ec2
    ce -.-> s3
    target --> guard["Preserve both zones, checkout and recovery targets"]
    tier --> guard
    classDef existing fill:#e0efff,stroke:#2563a6,color:#112e51
    classDef proposal fill:#d5f5e8,stroke:#047857,color:#073d30
    classDef advice fill:#f3e8ff,stroke:#8051ad,color:#45206b,stroke-dasharray:5 3
    classDef fixed fill:#f1f5f9,stroke:#64748b,color:#243548
    class stores,sales,guard,queue fixed
    class ec2,s3 existing
    class target,tier proposal
    class ce,co advice
```

## 7. AWS Service Selection

The first two stages use analysis and recommendations to guide decisions. Only a change to billable capacity or storage changes the modeled AWS spend.

| Role and option | Mechanism and cost | Operational trade-off and decision |
| --- | --- | --- |
| **1 · AWS Cost Explorer** · analysis | Daily console views at USD 0 help reconcile charges. No direct savings. | **Adopt.** Low setup effort with valid tags. Billing lag makes it unsuitable for live alerts. |
| AWS Budgets · complementary control | Threshold monitoring and notifications are free. A third action-enabled budget would add USD 0.10/day after the first two free budgets. | **Defer.** Simple alerts could flag overspend once thresholds stabilize. They cannot explain the usage mix. Automated actions need safeguards for checkout. |
| **2 · AWS Compute Optimizer** · recommendations | Standard analysis at USD 0 identifies candidates. A smaller instance would save USD 111.69 per full month. | **Adopt.** Peak replay and zone failure tests take engineering time. Keep On-Demand flexibility if capacity must be restored. |
| Compute Savings Plans · pricing model | Lower eligible rates in exchange for a USD/hour commitment for 1 or 3 years. Unused commitments still cost money. | **Defer.** Size the commitment against stable hourly usage after resizing. Monthly totals cannot establish that floor or a discount. |
| **3 · Amazon S3** · Lifecycle to S3 Standard-IA | Lower storage rate for eligible batches. Allow USD 10.49 once for transitions and USD 2.57/month in additional reads. | **Adopt for the pilot.** A narrow rule suits closed batches. Check minimum duration, read volume and availability before expansion. |
| S3 Intelligent-Tiering · alternative class within Amazon S3 | Automated placement adds per-object monitoring. Its three instant tiers have no retrieval fees. | **Revisit with access history.** Less manual tuning, but the cost depends on which objects are read repeatedly. |

**When could the storage choice change?** For the same 1048576 objects in São Paulo, a Lifecycle transition into either class costs USD 0.00001 per object. Intelligent-Tiering monitoring would cost `1048576 × 0.0025 / 1000 ≈ USD 2.62` per month. That almost matches the USD 2.57 in additional Standard-IA reads. Compare storage next.

After 30 and 90 days without access, eligible objects move to Infrequent Access and Archive Instant Access respectively. Relative to Standard-IA at USD 0.0221/GB-month, Infrequent Access costs the same, Frequent Access adds USD 0.0184 and Archive Instant Access saves USD 0.0138 per GB-month. Intelligent-Tiering could win if deep inactivity offsets the frequent tier premium and the small fee difference. Aggregate GET counts cannot establish time in each tier. Keep asynchronous archives and single-zone storage outside this proposal.

Regional comparison only, outside the CSV. The [São Paulo price list](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/20261214230727/sa-east-1/index.csv) identifies monitoring (`TMP2PFY8BCTKHVDQ`), transition (`6CMFWQ5MTPWE9CEG`), GET (`KN5M2KFZ66C3GWV3`) and the three tiers (`FV8B7M9MW6M3S9EQ`, `4KCK7UABT6NJNYAF`, `SAAHRFQRM7YXAM4W`).

## 8. Project Description and Implementation Roadmap

Proceed in sequence. The suggested weeks assume existing telemetry and approvals. Extend observation through a representative promotion and month-end if either is missing.

```mermaid
flowchart TD
    a["1 · AWS Cost Explorer<br/>Allocate and reconcile baseline costs"] --> b["2 · AWS Compute Optimizer<br/>Select and test at peak"]
    b --> c{"Peak and zone<br/>tests pass?"}
    c -->|No| stop["Reject resize<br/>Reassess scope and payback"]
    c -->|Yes| d["Approve a rolling resize<br/>Check health after each change"]
    d --> e["3 · Amazon S3<br/>Classify records and check retention"]
    e --> f{"Eligible for<br/>Standard-IA?"}
    f -->|No| hold["Keep Standard<br/>Revise forecast"]
    f -->|Yes| g["Pilot one subprefix<br/>Verify reads after transition"]
    g --> h{"Service and<br/>savings targets<br/>met at close?"}
    hold --> h
    h -->|No| rollback["Pause, restore if needed<br/>and reassess costs"]
    h -->|Yes| review["Expand approved changes<br/>Monitor spend and service monthly"]
    classDef stage fill:#e0efff,stroke:#2563a6,color:#112e51
    classDef gate fill:#fff4cf,stroke:#aa6909,color:#503400
    classDef pause fill:#ffe4e6,stroke:#b83c56,color:#65172c
    classDef proceed fill:#d5f5e8,stroke:#047857,color:#073d30
    class a,b,e stage
    class c,f,h gate
    class stop,hold,rollback pause
    class d,g,review proceed
```

Stop immediately on a service or integrity failure. Only financial reconciliation waits for billing close.

### Stage 1 — Allocate spend · week 1

- **Service name** — AWS Cost Explorer.
- **Service focus** — Establish an attributable cost baseline and detect drift.
- **Use case description** — Separate inventory processing from the document collection so that store traffic or unrelated backups cannot inflate the savings claim.

Finance would obtain billing access, confirm approval before enabling Cost Explorer because activation cannot be reversed, and activate `Workload`, `Environment` and `Owner` cost allocation tags for instances and dedicated buckets. Allow up to 24 hours for keys to appear and another 24 for activation. Verify coverage on billed usage. Reconcile earlier periods against inventory where tag history is missing.

Filter daily unblended costs by region, service and usage type for the last three closed months. Compare instance-hours, GB-months and requests separately. Use application logs for prefix reads because bucket tags cannot allocate those directly. Resolve unattributed charges before approval. Billing updates can lag by more than 24 hours. Standard console use costs USD 0 incrementally. Avoid hourly detail and the primary-view API at USD 0.01 per paginated request. Book USD 0 savings here.

### Stage 2 — Test capacity · weeks 2–3

- **Service name** — AWS Compute Optimizer.
- **Service focus** — Screen recommendations for performance risk and validate worker sizing.
- **Use case description** — Test whether inventory reconciliation can finish on smaller machines while another worker is unavailable.

Platform engineering would opt in with appropriate permissions and check at least 30 hours of metrics in the last 14 days for the standard window. Confirm `CWAgent/mem_used_percent` with `InstanceId` on Linux. Review the entire peak cycle separately. Standard recommendations carry no extra fee. Existing monitoring charges continue. Missing memory data or unrepresentative peaks block the change. Enhanced infrastructure metrics are excluded.

The proposed `m5.large` (2 vCPUs, 8 GiB) halves the `m5.xlarge` capacity (4 vCPUs, 16 GiB). It is a test hypothesis, with no actual recommendation available. Replay anonymized peak loads on existing test capacity, including loss of one zone. Check processor and memory headroom, disk throughput, network, retries and duplicate handling. Reject any option that fails section 12.

For eligible EBS-backed workers, check type compatibility and capacity, drain one queue consumer, stop it, change type and restart in a maintenance window. Confirm health and reconcile message counts before the next worker. Preserve both zones. Restore the former type if limits fail. The USD 446.76/month saving depends on billing the four workers at the new Amazon EC2 instance rate. Approval of a recommendation alone saves USD 0.

### Stage 3 — Change storage class · weeks 4–5

- **Service name** — Amazon Simple Storage Service (Amazon S3).
- **Service focus** — Match the cost of retained records to how often staff read them.
- **Use case description** — Keep historical supplier reconciliations available for immediate reads without paying the Standard rate for every batch.

The records owner would verify access history, retention, holds and object inventory. Exclude active files, noncurrent versions and recovery copies. Pilot a Lifecycle transition to S3 Standard-IA on an approved subprefix at age 90 days, with no expiration rule. Review already eligible objects before enabling. Validate sample checksums, decryption and retrieval timing before expanding to two partitions. Include the pilot in the total moved.

Standard-IA spans multiple zones and offers millisecond access, with lower designed availability (99.9% versus 99.99% for Standard). Its 128 KB billing floor and 30-day minimum duration fit these large, long-lived objects. The base saves USD 150.73/month in storage before USD 2.57 in retrieval and incremental GET charges, or USD 148.16/month net before shared labor. The one-time transition costs USD 10.49.

## 9. Cost-Benefit Analysis

| Base case, USD | Monthly | Annual |
| --- | ---: | ---: |
| Current | 2450.68 | 29408.14 |
| Optimized, including review | 1935.76 | 23229.12 |
| **Net recurring savings** | **514.92** | **6179.02** |

Gross savings of USD 597.49/month fall to USD 594.92 in AWS savings after read costs. The modeled AWS subtotal becomes USD 1855.76. Deduct USD 80.00 for monthly review once across both changes. With USD 1610.49 upfront including labor, simple payback is 3.13 months after cutover. The first full year would cost USD 24839.60 including setup. Cumulative net savings over 36 months could reach USD 16926.58 at fixed demand and prices.

```mermaid
flowchart TB
    base["Current monthly cost<br/>USD 2450.68"] --> cuts["Reductions<br/>− 446.76 · EC2 resizing<br/>− 150.73 · S3 storage"]
    base --> add["Added costs<br/>+ 2.57 · Retrieval and GETs<br/>+ 80.00 · Review labor"]
    cuts --> cost["Proposed monthly cost<br/>USD 1935.76"]
    add --> cost
    cost --> net["Estimated net savings<br/>USD 514.92 · 21.01%"]
    classDef total fill:#e0efff,stroke:#2563a6,color:#112e51
    classDef saving fill:#d5f5e8,stroke:#047857,color:#073d30
    classDef extra fill:#fff0d6,stroke:#ad5c00,color:#593000
    classDef result fill:#164e63,stroke:#0891b2,color:#ffffff,stroke-width:2px
    class base,cost total
    class cuts saving
    class add extra
    class net result
```

The [sensitivity analysis](appendices/cost-model.md) ranges from USD 208.45 to USD 815.60 net per month. It tests different eligibility and read patterns. Figures use unrounded inputs. The range is illustrative and losses remain possible.

## 10. Security, Privacy and Compliance Considerations

Under shared responsibility, AWS protects the underlying infrastructure. The chain remains responsible for permissions, data classification, application behavior, guest system updates and configuration. Separate read-only billing access from change authority. Require least privilege, multifactor authentication, peer approval, audit logs, encryption in transit and at rest, controlled key access and blocked public access to buckets. Keep identifiers and health details out of tags, logs used for analysis and test data.

Health data are sensitive under Brazil’s LGPD. Before any pilot, the privacy lead and counsel should map data flows, confirm purpose and applicable legal basis, minimize fields and validate retention, disposal, incident response and any international transfers. Quarantine unexpected personal records from the pilot. Respect legal holds. A Brazilian region and encryption alone do not establish compliance.

## 11. Risks and Mitigation

### Risk matrix

Score probability (P) and impact (I) before and after controls. Low (L) = 1, medium (M) = 2, high (H) = 3. A product of 1–2 is low, 3–4 medium and 6–9 high. Each cell shows `P × I → level`. These are judgments about the proposed pilot, with no historical frequencies.

An exceptional coincidence is less likely than a shift in demand. Lost records or stalled operations carry high impact. Recoverable delays or extra spend generally carry medium impact. The residual score assumes the controls pass. A smaller batch limits exposure even when it cannot change event probability.

| ID · component and exposure | Initial | Owner and prevention | Trigger and response | Residual |
| --- | --- | --- | --- | --- |
| R01 · EC2. Halving capacity may exhaust memory. | M × H → H | Platform tests individual workers under load. | p95 CPU or memory ≥ 75%. Drain the worker and restore its type. | L × H → M |
| R02 · Availability Zones. A promotion coincides with zone loss. | L × H → M | Continuity tests peak traffic on one zone before rollout. | Surviving workers throttle. Halt rollout and restore capacity in the available zone. | L × H → M |
| R03 · Inventory queue. Retries delay replenishment. | M × H → H | Store operations monitors message age and reconciles order counts. | p95 delay above 5 minutes. Restore consumers and check the ledger before replay. | L × M → L |
| R04 · S3 integrity. A copied batch fails validation. | L × H → M | Records team retains originals and verifies checksums. | Any mismatch. Freeze changes, preserve evidence and recover from a verified source. | L × M → L |
| R05 · S3 reads. Audits concentrate on older batches. | M × M → M | Finance reviews prefix reads each month. | IA reads exceed 256 GB/month in the base case. Pause expansion and compare classes again. | M × L → L |
| R06 · S3 availability. A lookup cannot tolerate retries. | L × H → M | Records team excludes urgent workflows and tests access. | Read failure or tighter deadline. Stop transitions, retry and plan a verified return to Standard when accessible. | L × M → L |
| R07 · Billing. Missing tags distort savings. | M × M → M | Finance matches inventory against billed usage. | Coverage below 100%. Suspend attribution and rebuild the baseline. | L × M → L |
| R08 · Retention. A prefix includes restricted records. | M × H → H | Privacy lead checks holds and eligibility with the records owner. | Unclear classification or hold. Isolate the batch, preserve versions and seek legal review. | L × H → M |
| R09 · Rollback. Copies or overlap exceed the contingency estimate. | M × M → M | Platform prices a small batch including retained versions. | Extra copies or capacity needed. Restore essential service first, then reprice remaining work. | L × M → L |
| R10 · Business case. Volume or rate changes erode payback. | M × M → M | Finance reviews demand and AWS prices quarterly. | Payback exceeds 12 months or net savings vanish. Pause expansion and reforecast at comparable demand. | M × L → L |

R02 stays medium because a successful drill cannot ensure capacity during an actual outage. R01, R02 and R08 require explicit owner review before expansion. A failed service or integrity check stops the pilot regardless of score.

### Rollback exposure

The USD 1610.49 setup allowance covers planned work. Reversing the base storage change could add USD 89.26 for retrieval and COPY requests alone. Restoring all four workers would separately forgo USD 446.76 per full month. See the [contingency calculation](appendices/cost-model.md) before authorizing expansion. Neither item is a recurring deduction in the approved model.

## 12. Success Metrics and Monitoring

These proposed thresholds would govern expansion. Any integrity or service failure overrides financial targets.

| Owner and cadence | Acceptance test |
| --- | --- |
| Finance, weekly then monthly | Attribute 100% of scoped charges. At each close compare observed cost plus review hours against the original configuration repriced for the same demand. Require positive net savings and payback within 12 months. |
| Platform, peak test and each rollout | Under peak and zone loss, require p95 CPU and memory each below 75%, no disk or network throttling and no lost or duplicate updates. Observe for 24 hours before expanding. |
| Store operations, continuous | Alert on checkout errors and p95 stock delay above 5 minutes. Check monthly availability ≥ 99.95% and review cost per 1000 updates against comparable periods. |
| Records, each batch and monthly | Require 100% of sampled reads to match checksums within one business day. Investigate IA reads over 256 GB/month in the base case and reprice before moving more. |
| Continuity lead, before rollout and quarterly | Demonstrate recovery within 2 hours with at most 15 minutes of operational data loss in a controlled exercise. |

## 13. Recommendations

Start with one candidate pair and one approved subprefix. Expand only after technical checks and a closed billing cycle confirm the economics. If no resize passes, the storage benefit alone would fail the 12-month payback test at full setup cost. Reassess the scope. Each quarter, Finance and Engineering should revisit price tiers, access patterns and peak forecasts together and record each accepted change once.

## 14. Conclusion

The base case supports a controlled pilot. Worker sizing contributes most of the projected benefit, making peak performance the decisive test. Only measured spending and service levels after an approved change could substantiate the estimate.

## 15. Appendices

[Rates and quantities](appendices/cost-model.csv) · [Calculations, scenarios and dated catalogs](appendices/cost-model.md)

## 16. References

Consulted 2026-12-21. The financial appendix identifies the model rates and SKUs. Section 7 lists the additional comparison SKUs.

- [AWS Well-Architected · Cost Optimization](https://docs.aws.amazon.com/wellarchitected/latest/framework/cost-optimization.html) · [FinOps Foundation](https://www.finops.org/framework/principles/)
- [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) · [Cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/activating-tags.html) · [Pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/)
- [AWS Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/requirements.html) · [Metrics](https://docs.aws.amazon.com/compute-optimizer/latest/ug/ec2-metrics-analyzed.html) · [Pricing](https://aws.amazon.com/compute-optimizer/pricing/)
- [Amazon EC2 M5](https://aws.amazon.com/ec2/instance-types/m5/) · [Changing instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/change-instance-type-of-ebs-backed-instance.html)
- [Amazon S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html) · [Storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) · [Pricing](https://aws.amazon.com/s3/pricing/)
- [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/) · [Savings Plans](https://aws.amazon.com/savingsplans/faqs/) · [AWS Budgets pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/) · [S3 Intelligent-Tiering](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) · [LGPD, arts. 5, 6, 11, 16, 33, 46, 48](https://www2.camara.leg.br/legin/fed/lei/2018/lei-13709-14-agosto-2018-787077-normaatualizada-pl.html)

## 17. Project Owner

**Yuri Serrano** · [GitHub](https://github.com/yurijserrano)
