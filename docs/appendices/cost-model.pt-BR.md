# Modelo de custos · 1.0.1

[Relatório](../implementation-report.pt-BR.md) · [Dados em CSV](cost-model.csv) · [English](cost-model.md)

## Como reproduzir a estimativa

O [CSV](cost-model.csv) é a fonte única das tarifas e quantidades dos três cenários. Importe com vírgula como delimitador e ponto decimal. A coluna D traz USD por unidade. As colunas F a I representam os cenários atual, conservador, base e favorável. Cada cenário substitui o atual de forma independente. Quantidades e custos de trabalho são hipotéticos. Para facilitar a conferência, as tabelas usam USD, ponto decimal e nenhum separador de milhar.

1. Em uma célula vazia, calcule `B = SOMARPRODUTO($D$2:$D$11;F2:F11)` para o custo mensal atual. Troque F por G, H ou I para obter o custo mensal otimizado `M`. Use `K = SOMARPRODUTO($D$12:$D$13;H12:H13)` para a implantação no cenário-base, trocando H nos demais.
2. A economia bruta mensal `G` compara apenas as linhas 2–5 antes e depois. O adicional mensal `A` é a variação das linhas 6–11, descontando os GETs que saem da Standard. Economia líquida `N = G − A = B − M`. Redução de `100 × N / B`. Apenas a linha 11 representa custo recorrente fora da AWS.
3. Custos anuais de `12B` e `12M`. Economia recorrente anual de `12N`. Benefícios líquidos em 12 e 36 meses de `12N − K` e `36N − K`. Prazo de retorno simples de `K / N` meses se `N > 0`. Arredonde apenas os resultados finais para centavos e os percentuais e meses para duas casas. A precisão facilita a conferência e não expressa certeza da projeção.

## Evidências de preços

Consulta em 2026-12-21. South America (São Paulo), `sa-east-1`, USD. Os dois arquivos do AWS Price List abaixo são versões datadas. Cruze `source` com `SKU`, `TermType=OnDemand`, `StartingRange=0`, `EffectiveDate=2026-12-01`. Use `PricePerUnit` por solicitação individual mesmo quando a descrição indicar lotes. Os arquivos públicos permitem conferir os preços sem conta AWS ou simulação salva na calculadora.

- [AmazonEC2 · 20261219005551](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/20261219005551/sa-east-1/index.csv) (204 MB). Linux, locação compartilhada, Used, sem software pré-instalado, `RunInstances`. Sem compromissos ou créditos. O nome do endpoint identifica o servidor de distribuição. A região do produto é São Paulo.
- [AmazonS3 · 20261214230727](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/20261214230727/sa-east-1/index.csv) · [Regras de cobrança](https://aws.amazon.com/s3/pricing/). Buckets de uso geral. Supõe-se que o uso total aplicável da Standard permaneça na primeira faixa de 51200 GB. Selecione `S3-SIATransition` para Lifecycle. Aqui, GB equivale a 2³⁰ bytes.
- [CE](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/) · [Console](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) · [CO](https://aws.amazon.com/compute-optimizer/pricing/). Consultas diárias padrão no console e recomendações padrão têm custo incremental zero. Sem visões de faturamento personalizadas, dados horários, chamadas de API ou métricas aprimoradas de infraestrutura. Mantém-se o monitoramento existente. Recalcule antes de ampliar os recursos.
- LAB é uma premissa interna de USD 40 por hora de trabalho, incluindo overhead (encargos e custos indiretos). A implantação prevê 8 horas para alocação, 20 para testes e redimensionamento e 12 para revisão e transição dos dados. Duas horas adicionais por mês cobrem conciliação e revisão. Valide com a empresa antes de aprovar o orçamento.

## Cálculo do cenário-base

| Item | Quantidade atual × tarifa | Quantidade proposta × tarifa | USD propostos |
| --- | ---: | ---: | ---: |
| m5.xlarge | 5840 × 0.306 | 2920 × 0.306 | 893.52 |
| m5.large | 0 × 0.153 | 2920 × 0.153 | 446.76 |
| Standard | 16384 × 0.0405 | 8192 × 0.0405 | 331.78 |
| Standard-IA | 0 × 0.0221 | 8192 × 0.0221 | 181.04 |
| GET Standard | 153600 × 0.00000056 | 120832 × 0.00000056 | 0.07 |
| GET Standard-IA | 0 × 0.000001 | 32768 × 0.000001 | 0.03 |
| Recuperação | 0 × 0.01 | 256 × 0.01 | 2.56 |
| CE / CO | 0 | 1 × 0 + 8 × 0 | 0.00 |
| Revisão mensal | 0 | 2 × 40 | 80.00 |
| **Mensal** | **2450.68** | | **1935.76** |
| Transição única | 0 | 1048576 × 0.00001 | 10.49 |
| Trabalho inicial | 0 | 40 × 40 | 1600.00 |

`G = 2920 × (0.306 − 0.153) + 8192 × (0.0405 − 0.0221) = 597.4928`

`A = 32768 × (0.000001 − 0.00000056) + 256 × 0.01 + 2 × 40 = 82.57441792`

`N = 597.4928 − 82.57441792 = 514.91838208`

## Apenas para contingência · custos de reversão

Os USD 1610.49 previstos cobrem a implantação. As exposições a seguir ficam separadas desse valor e dos três cenários do CSV. Não se presume probabilidade de reversão nem reserva de contingência.

**EC2.** Em janela de manutenção, concluir o trabalho pendente, parar, restaurar o tipo anterior e reiniciar um servidor por vez. Quatro servidores de volta à `m5.xlarge` por um mês completo eliminariam `4 × 730 × (0.306 − 0.153) = USD 446.76` de economia frente à proposta. A perda de economia dura enquanto o tamanho maior estiver em uso. O cálculo não inclui tarifa separada de redimensionamento. Capacidade adicional, interrupção e tempo de engenharia dependem da janela de recuperação e da folga disponível.

**S3.** Suspender transições futuras e excluir da regra as chaves restauradas. Desativar a regra mantém em Standard-IA os objetos já movidos. Considerar a cópia de todos os 8192 GB para Standard na mesma região após pelo menos 30 dias em IA, com um `CopyObject` bem-sucedido por objeto de 8 MiB. A origem gera cobrança por recuperação e o destino determina o preço da solicitação. Não se pressupõe GET separado pelo cliente.

| Possível custo pontual | Cálculo | USD |
| --- | ---: | ---: |
| Recuperação da Standard-IA | 8192 × 0.01 | 81.92 |
| COPY para Standard | 1048576 × 0.000007 | 7.34 |
| **Subtotal estimado** | | **89.26** |

O subtotal exclui verificação, novas tentativas e armazenamento duplicado. Com versionamento ativo, copiar para a mesma chave mantém a versão anterior como não atual e faturável. Outra chave também cria sobreposição. Conferir bloqueios legais e validar a nova cópia antes de qualquer limpeza autorizada. Remoção ou sobrescrita antecipada pode gerar cobrança pelo saldo do mínimo de 30 dias. Conferir o tempo de retenção de cada versão para evitar contar os mesmos dias duas vezes. O retorno à Standard também elimina a economia de classe nos meses seguintes.

Em ambas as mudanças, considerar trabalho adicional a USD 40 por hora conforme LAB. Horas, capacidade temporária, duração da sobreposição e interrupção das operações são incertas. Dimensionar e orçar esses itens na data do incidente. USD 89.26 não representa teto nem orçamento completo de recuperação.

Fontes consultadas em 2026-12-21. Usar o SKU de COPY para Standard em São Paulo `EFD42GHQBGKAPBHU` no catálogo regional acima e a tarifa de recuperação do CSV. Consultar [cobrança de CopyObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_CopyObject.html), [versionamento](https://docs.aws.amazon.com/AmazonS3/latest/userguide/versioning-workflows.html), [mínimos de armazenamento](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) e [mudança de tipo de instância](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/change-instance-type-of-ebs-backed-instance.html).

## Sensibilidade e limites

Cada cenário preserva 8 × 730 horas de instância (8760 horas anuais por servidor), 16384 GB e 153600 leituras integrais por mês. Cada objeto de 8 MiB exige um GET, portanto 128 GETs recuperam 1 GB. Cada objeto elegível passa por uma única transição. As leituras incluem amostras de teste. O acervo é fechado, sem novas gravações, rotinas de listagem, mudanças de replicação ou exclusões antecipadas. As leituras seguem uma rota na mesma região sem custo incremental de rede. Recalcule se houver mudanças em rotas, tráfego de saída, solicitações de criptografia, versões ou retenção.

| Premissa ou resultado | Conservador | Base | Favorável |
| --- | ---: | ---: | ---: |
| Servidores redimensionados | 2 | 4 | 6 |
| GB transferidos de classe | 4096 | 8192 | 12288 |
| GB lidos em IA/mês | 1024 | 256 | 64 |
| Economia bruta/mês | 298.75 | 597.49 | 896.24 |
| Adicional/mês | 90.30 | 82.57 | 80.64 |
| Custo AWS/mês | 2162.23 | 1855.76 | 1555.08 |
| Total/mês | 2242.23 | 1935.76 | 1635.08 |
| Custo recorrente/ano | 26906.75 | 23229.12 | 19620.99 |
| Economia líquida/mês | 208.45 | 514.92 | 815.60 |
| Redução | 8.51% | 21.01% | 33.28% |
| Economia recorrente líquida/ano | 2501.38 | 6179.02 | 9787.15 |
| Implantação | 1605.24 | 1610.49 | 1615.73 |
| Benefício líquido, ano 1 | 896.14 | 4568.53 | 8171.42 |
| Benefício líquido, 36 meses | 5898.91 | 16926.58 | 27745.71 |
| Retorno, meses | 7.70 | 3.13 | 1.98 |

Considere quatro pares de servidores e quatro partições de 4096 GB. A demanda de pico pode limitar a redução a um par, permitir dois ou deixar três elegíveis. Auditorias frequentes podem concentrar 1024 GB de leituras em uma partição movida. A base supõe conciliações ocasionais em duas partições. No caso favorável, a maioria das consultas acessa registros mais recentes mantidos na Standard. São combinações para testar a sensibilidade, sem probabilidades atribuídas.

Cada servidor a menos aprovado para redução diminui a economia mensal em `730 × 0.153 = 111.69`. Deslocar mais 100 GB de leituras integrais da Standard para IA custa `100 × (0.01 + 128 × 0.00000044) ≈ 1.01`. Se nenhum servidor passar nos testes, apenas o armazenamento da base, descontada toda a revisão, economiza cerca de USD 68.16/mês. Mantido todo o custo inicial, o ano 1 fica negativo. Nesse caso, reavalie a proposta.

A contagem começa na conclusão da mudança, com implantação cobrada no início. Um mês de atraso dentro de um primeiro ano fixo elimina um mês de economia. Supõem-se tarifas e demanda constantes, sem desconto a valor presente, impostos, crescimento ou custos de reversão. Discos existentes, monitoramento, rede, backups, suporte e demais sistemas ficam fora da comparação. Não há orçamento para capacidade adicional de testes. Se a capacidade de teste existente ou a retenção autorizada for insuficiente, interrompa e refaça a estimativa.
