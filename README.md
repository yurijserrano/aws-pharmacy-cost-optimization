# AWS Pharmacy Cost Optimization

[Português](README.pt-BR.md) · [Implementation report](docs/implementation-report.md) · [Cost model](docs/appendices/cost-model.md)

Can a chain of 80 pharmacies reduce AWS spending while keeping checkout available and stock updates within five minutes at the 95th percentile? This educational FinOps case study for DIO examines the cost of synchronizing inventory and storing historical business records in the São Paulo region.

**Proposal only.** This repository provisions no AWS infrastructure. All workloads are hypothetical. No production results are claimed.

## Estimated impact

| Base case · USD | Estimate |
| --- | ---: |
| Current monthly cost | 2450.68 |
| Proposed monthly cost including review | 1935.76 |
| **Net monthly savings** | **514.92 (21.01%)** |
| Recurring annual savings | 6179.02 |
| One-time cost | 1610.49 |
| First full year net savings after setup | 4568.53 |

The estimate covers only the selected workloads. It uses public `sa-east-1` rates consulted on 2026-12-21 and assumes stable demand. Actual eligibility depends on peak load, recovery tests and document access. If no worker can be resized, the full investment would fail the first-year payback target.

**How the monthly savings add up** · Base case in USD, excluding setup.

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

## Three decisions

1. **AWS Cost Explorer** — Attribute spending to each workload and reconcile it before counting savings.
2. **AWS Compute Optimizer** — Screen eight workers and test smaller sizes for four. Only a successful resize would change the compute bill.
3. **Amazon S3** — Move 8192 GB of eligible records to Standard-IA through Lifecycle. Account for transitions, requests and retrieval while keeping recovery copies separate.

## Review the proposal

- [Full report](docs/implementation-report.md) — Alternatives, pilot stages, risks and acceptance criteria.
- [Financial appendix](docs/appendices/cost-model.md) · [CSV](docs/appendices/cost-model.csv) — Reproduce all three scenarios with dated AWS price lists and formulas.
- [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/cost-optimization.html) · [FinOps Foundation](https://www.finops.org/framework/principles/) · [Changelog](CHANGELOG.md)

## Author and license

[Yuri Serrano](https://github.com/yurijserrano) · [CC BY 4.0](LICENSE) applies only to original project content. Credit the author, link the [license](https://creativecommons.org/licenses/by/4.0/) and indicate changes. Third-party names, trademarks and materials are excluded.

Umbrella Corporation is a fictional reference to Capcom’s Resident Evil. The pharmacy business is invented for this study. No affiliation with Capcom or AWS.
