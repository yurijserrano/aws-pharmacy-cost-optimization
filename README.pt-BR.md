# AWS Pharmacy Cost Optimization

[English](README.md) · [Relatório de implementação](docs/implementation-report.pt-BR.md) · [Modelo de custos](docs/appendices/cost-model.pt-BR.md)

Uma rede de 80 farmácias pode reduzir gastos na AWS mantendo os caixas disponíveis e as atualizações de estoque em até cinco minutos no percentil 95? Este estudo educacional de FinOps para a DIO examina quanto custa sincronizar estoques e armazenar registros históricos na região de São Paulo.

**Apenas proposta.** Este repositório não provisiona infraestrutura AWS. Todas as cargas são hipotéticas. Não há resultados medidos em produção.

## Impacto estimado

| Cenário-base · USD | Estimativa |
| --- | ---: |
| Custo mensal atual | 2450.68 |
| Custo mensal proposto com revisão | 1935.76 |
| **Economia líquida mensal** | **514.92 (21.01%)** |
| Economia recorrente anual | 6179.02 |
| Custo inicial | 1610.49 |
| Economia líquida no primeiro ano completo após descontar a implantação | 4568.53 |

A estimativa cobre apenas as cargas selecionadas. Usa tarifas públicas de `sa-east-1` consultadas em 2026-12-21 e pressupõe demanda estável. A elegibilidade depende dos picos, dos testes de recuperação e do acesso aos documentos. Se nenhum servidor puder ser redimensionado, o investimento integral não se pagaria no primeiro ano.

**Como se chega à economia mensal** · Cenário-base em USD, sem o custo inicial.

```mermaid
flowchart TB
    base["Custo mensal atual<br/>USD 2450.68"] --> cuts["Reduções<br/>− 446.76 · Ajuste EC2<br/>− 150.73 · Espaço no S3"]
    base --> add["Acréscimos<br/>+ 2.57 · Leitura e GETs<br/>+ 80.00 · Revisão mensal"]
    cuts --> cost["Custo mensal proposto<br/>USD 1935.76"]
    add --> cost
    cost --> net["Economia líquida estimada<br/>USD 514.92 · 21.01%"]
    classDef total fill:#e0efff,stroke:#2563a6,color:#112e51
    classDef saving fill:#d5f5e8,stroke:#047857,color:#073d30
    classDef extra fill:#fff0d6,stroke:#ad5c00,color:#593000
    classDef result fill:#164e63,stroke:#0891b2,color:#ffffff,stroke-width:2px
    class base,cost total
    class cuts saving
    class add extra
    class net result
```

## Três decisões

1. **AWS Cost Explorer** — Atribuir gastos a cada carga e conciliar os valores antes de contabilizar a economia.
2. **AWS Compute Optimizer** — Avaliar oito servidores e testar tamanhos menores em quatro. Só um redimensionamento bem-sucedido alteraria a cobrança de computação.
3. **Amazon S3** — Mover 8192 GB de registros elegíveis para Standard-IA via Lifecycle. Considerar transições, solicitações e recuperação, mantendo as cópias de segurança separadas.

## Como revisar a proposta

- [Relatório completo](docs/implementation-report.pt-BR.md) — Alternativas, etapas do piloto, riscos e critérios de aceitação.
- [Anexo financeiro](docs/appendices/cost-model.pt-BR.md) · [CSV](docs/appendices/cost-model.csv) — Reproduza os três cenários com os catálogos datados da AWS e as fórmulas.
- [AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/cost-optimization.html) · [FinOps Foundation](https://www.finops.org/framework/principles/) · [Changelog](CHANGELOG.md)

## Autor e licença

[Yuri Serrano](https://github.com/yurijserrano) · A [CC BY 4.0](LICENSE) abrange apenas o conteúdo original do projeto. Atribua a autoria, inclua o link da [licença](https://creativecommons.org/licenses/by/4.0/) e indique alterações. Nomes, marcas e materiais de terceiros ficam excluídos.

Umbrella Corporation é uma referência fictícia a Resident Evil, da Capcom. A rede de farmácias foi criada para este estudo. Não há afiliação com a Capcom ou a AWS.
