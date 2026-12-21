# Relatório de Implementação de Serviços AWS

**Otimização de Custos em Operações do Varejo Farmacêutico**

| Data de início | Empresa fictícia | Responsável pelo projeto | Versão do documento |
| --- | --- | --- | --- |
| 2026-12-21 | Umbrella Corporation | Yuri Serrano | 1.0.1 |

[English](implementation-report.md) · [Modelo de custos](appendices/cost-model.pt-BR.md) · [Projeto](../README.pt-BR.md)

> Proposta educacional para o desafio da DIO. O nome Umbrella Corporation é uma referência fictícia a Resident Evil, da Capcom. A rede de farmácias e suas operações foram inventadas sem vínculo com a história da franquia. Não há afiliação com a Capcom ou a AWS. Não houve implantação, uso de dados de clientes ou faturas, nem medição de economia.

## 1. Resumo executivo

Recomenda-se autorizar um piloto apenas se a rede puder isolar o processamento em segundo plano das vendas no caixa e as consultas documentais dos fluxos clínicos. No cenário-base, reduzir a capacidade de quatro servidores e mudar a classe de metade de um acervo fechado diminuiria o custo mensal de USD 2450.68 para USD 1935.76, já incluído o trabalho de revisão. A economia seria de USD 514.92 ao mês (21.01%) e USD 4568.53 no primeiro ano completo, descontada a implantação.

## 2. Introdução

A decisão é como gastar menos mantendo o estoque atualizado e as lojas em condições de vender. A proposta usa a alocação de custos para localizar gastos, métricas de desempenho para testar a capacidade e o histórico de acesso para escolher a classe de armazenamento. A área financeira verificaria o resultado de cada mudança sob demanda comparável.

## 3. Contexto empresarial

Considere 80 farmácias brasileiras e um centro de distribuição. As lojas registram vendas em um sistema transacional dedicado. Uma fila persistente alimenta servidores separados que conciliam estoques, sincronizam unidades, preparam pedidos de reposição e exportam relatórios administrativos. Há picos após promoções e no fechamento mensal. Atrasos podem direcionar mercadorias à loja errada mesmo com os caixas disponíveis.

Uma segunda carga reúne lotes fechados de movimentações históricas de estoque e relatórios de conciliação com fornecedores. A equipe consulta esses registros em auditorias ocasionais. Receitas, registros de vendas em uso e cópias de recuperação mantêm seus fluxos atuais. A empresa admite novas tentativas nas consultas históricas, mas exige acesso oportuno aos registros operacionais.

## 4. Definição do problema

Máquinas idênticas operam continuamente apesar da demanda desigual entre filas. Todos os documentos recebem o mesmo tratamento, independentemente da frequência de acesso. A fatura agregada dificulta identificar qual equipe pode agir com segurança. É preciso testar se servidores menores ainda dariam vazão às filas nos picos e avaliar se as tarifas de recuperação e a menor disponibilidade do armazenamento são aceitáveis em cada partição.

## 5. Escopo e premissas

Todos os dados operacionais, limites e custos de trabalho são premissas de planejamento. Os preços públicos estão documentados no anexo.

- **Local e cobrança.** South America (São Paulo), `sa-east-1`, próxima dos usuários previstos. Preços de tabela em USD consultados em 2026-12-21. Sem descontos, impostos ou conversão cambial. O escopo inclui apenas os itens abaixo e o trabalho adicional.
- **Computação.** Oito instâncias Linux On-Demand `m5.xlarge` independentes e sem estado local, em pares distribuídos entre duas zonas de disponibilidade, com 730 horas cada por mês médio. Para quatro candidatas, estima-se que, no pico, cada instância use 15% de CPU no percentil 95 e 2.5 GiB de memória. Se a carga dobrar na zona sobrevivente e o consumo variar linearmente, o servidor menor usaria cerca de 60% de CPU e 5 GiB. Só o teste pode confirmar essa hipótese. As demais instâncias podem ter maior demanda. O monitoramento existente cobre memória, disco, rede, idade das mensagens e erros da aplicação.
- **Armazenamento.** Quatro partições dedicadas de 4096 GB em S3 Standard com prefixos separados, objetos de 8 MiB e idade superior a 90 dias. Supõe-se retenção autorizada durante toda a projeção de 36 meses. Os registros de acesso existentes permitem atribuir 153600 GETs integrais/mês. Não há entrada contínua nesse conjunto.
- **Continuidade.** Preservar disponibilidade mensal dos caixas de pelo menos 99.95% e tempo de atualização de estoque de até 5 minutos no percentil 95. Manter as políticas de backup e os objetivos de recuperação dos dados operacionais de 2 horas para restabelecimento e 15 minutos de perda máxima de dados. Consultas históricas admitem novas tentativas em até um dia útil.

## 6. Custo atual de referência

| Fator mensal | Quantidade | USD/mês |
| --- | ---: | ---: |
| Capacidade dos servidores | 5840 horas de instância | 1787.04 |
| S3 Standard | 16384 GB | 663.55 |
| GET Standard | 153600 | 0.09 |
| **Total** | | **2450.68** |

A soma mensal antes do arredondamento resulta em USD 29408.14 por ano. A computação responde por cerca de 73% da base selecionada, por isso a capacidade dos servidores deve ser validada primeiro. Esse recorte exclui caixas, bancos de dados, discos, infraestrutura de recuperação e outros custos constantes. Seu percentual de redução não pode ser aplicado à fatura AWS inteira.

### Arquitetura atual e proposta

Cenário-base hipotético. O cinza indica operações preservadas, o azul identifica os recursos em análise e o verde mostra as mudanças propostas. Setas tracejadas representam apenas análise. Nesta ilustração, cada par elegível abrange as duas zonas. O acervo documental é separado do fluxo de vendas.

```mermaid
flowchart TB
    stores["80 farmácias"] --> sales["Sistema transacional<br/>Fora do escopo"]
    sales --> queue["Fila persistente<br/>Atualizações assíncronas de estoque"]
    queue --> ec2["Servidores EC2 · 2 zonas<br/>4 m5.xlarge por zona"]
    ec2 -->|Redimensionar 4| target["Proposta EC2 · por zona<br/>2 m5.xlarge + 2 m5.large"]
    co["AWS Compute Optimizer<br/>Recomendações de capacidade"] -.-> target
    s3["Acervo histórico atual<br/>16384 GB em S3 Standard"] -->|Lifecycle| tier["Proposta S3<br/>8192 GB em Standard<br/>8192 GB em Standard-IA"]
    ce["AWS Cost Explorer<br/>Análise de gastos"] -.-> ec2
    ce -.-> s3
    target --> guard["Preservar as duas zonas, os caixas e as metas de recuperação"]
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

## 7. Seleção dos serviços AWS

As duas primeiras etapas usam ferramentas de análise e recomendação. Apenas mudanças na capacidade ou no armazenamento faturado alteram o gasto AWS projetado.

| Papel e opção | Mecanismo e custo | Contrapartida operacional e decisão |
| --- | --- | --- |
| **1 · AWS Cost Explorer** · análise | Consultas diárias no console a USD 0 ajudam a conciliar gastos. Sem economia direta. | **Adotar.** Pouco esforço com etiquetas válidas. O atraso do faturamento impede alertas em tempo real. |
| AWS Budgets · controle complementar | Monitoramento de limites e notificações são gratuitos. Um terceiro orçamento com ações custaria USD 0.10/dia após os dois primeiros gratuitos. | **Adiar.** Alertas simples podem sinalizar excessos após estabilizar os limites. Não explicam a composição do consumo. Ações automáticas exigem proteção dos caixas. |
| **2 · AWS Compute Optimizer** · recomendações | A análise padrão a USD 0 identifica candidatas. Uma instância menor economizaria USD 111.69 por mês completo. | **Adotar.** Reproduzir picos e testar falhas de zona exige trabalho de engenharia. Manter a flexibilidade On-Demand para restaurar capacidade. |
| Compute Savings Plans · modalidade de preço | Tarifas menores para uso elegível em troca de compromisso em USD/hora por 1 ou 3 anos. A parcela não utilizada continua a gerar custo. | **Adiar.** Dimensionar o compromisso pelo uso horário estável após o redimensionamento. Totais mensais não determinam esse piso nem o desconto. |
| **3 · Amazon S3** · Lifecycle para S3 Standard-IA | Tarifa menor de armazenamento nos lotes elegíveis. Prever USD 10.49 de transição única e USD 2.57/mês de custo adicional de leitura. | **Adotar no piloto.** Uma regra restrita atende aos lotes fechados. Verificar prazo mínimo, leituras e disponibilidade antes de ampliar. |
| S3 Intelligent-Tiering · classe alternativa do Amazon S3 | A movimentação automática acrescenta monitoramento por objeto. As três camadas de acesso imediato não cobram recuperação. | **Reavaliar com o histórico de acessos.** Exige menos ajustes manuais, mas o custo depende de quais objetos são lidos repetidamente. |

**Quando a escolha de classe poderia mudar?** Para os mesmos 1048576 objetos em São Paulo, a transição por Lifecycle para qualquer das duas classes custa USD 0.00001 por objeto. O monitoramento da Intelligent-Tiering custaria `1048576 × 0.0025 / 1000 ≈ USD 2.62` por mês. O valor é próximo dos USD 2.57 adicionais de leitura na Standard-IA. Resta comparar o armazenamento.

Após 30 e 90 dias sem acesso, objetos elegíveis passam, respectivamente, a Infrequent Access e Archive Instant Access. Em relação à Standard-IA a USD 0.0221/GB-mês, Infrequent Access custa o mesmo, Frequent Access acrescenta USD 0.0184 e Archive Instant Access economiza USD 0.0138 por GB-mês. A Intelligent-Tiering pode custar menos se a inatividade prolongada compensar o adicional da camada frequente e a pequena diferença de tarifas. O total de GETs não revela o tempo em cada camada. Manter fora da proposta arquivos de acesso assíncrono e armazenamento em zona única.

Comparação regional à parte do CSV. O [catálogo de São Paulo](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/20261214230727/sa-east-1/index.csv) identifica monitoramento (`TMP2PFY8BCTKHVDQ`), transição (`6CMFWQ5MTPWE9CEG`), GET (`KN5M2KFZ66C3GWV3`) e as três camadas (`FV8B7M9MW6M3S9EQ`, `4KCK7UABT6NJNYAF`, `SAAHRFQRM7YXAM4W`).

## 8. Descrição do Projeto e Plano de Implementação

Avançar em sequência. As semanas sugeridas pressupõem telemetria e aprovações existentes. Estender a observação até cobrir uma promoção representativa e um fechamento mensal se faltar algum deles.

```mermaid
flowchart TD
    a["1 · AWS Cost Explorer<br/>Alocar e conciliar gastos"] --> b["2 · AWS Compute Optimizer<br/>Selecionar e testar no pico"]
    b --> c{"Pico e falha de<br/>zona tolerados?"}
    c -->|Não| stop["Rejeitar redução<br/>Reavaliar escopo e retorno"]
    c -->|Sim| d["Aprovar redução gradual<br/>Checar cada servidor"]
    d --> e["3 · Amazon S3<br/>Classificar acervo e verificar retenção"]
    e --> f{"Elegível para<br/>Standard-IA?"}
    f -->|Não| hold["Manter Standard<br/>Revisar projeção"]
    f -->|Sim| g["Testar um subprefixo<br/>Ler após a transição"]
    g --> h{"Serviço e economia<br/>validados no<br/>fechamento?"}
    hold --> h
    h -->|Não| rollback["Pausar, reverter se necessário<br/>e reavaliar custos"]
    h -->|Sim| review["Ampliar mudanças aprovadas<br/>Monitorar serviço e gastos"]
    classDef stage fill:#e0efff,stroke:#2563a6,color:#112e51
    classDef gate fill:#fff4cf,stroke:#aa6909,color:#503400
    classDef pause fill:#ffe4e6,stroke:#b83c56,color:#65172c
    classDef proceed fill:#d5f5e8,stroke:#047857,color:#073d30
    class a,b,e stage
    class c,f,h gate
    class stop,hold,rollback pause
    class d,g,review proceed
```

Interromper imediatamente se houver falha de serviço ou integridade. Aguardar o fechamento apenas para a conciliação financeira.

### Etapa 1 — Alocar gastos · semana 1

- **Nome da ferramenta** — AWS Cost Explorer.
- **Foco da ferramenta** — Estabelecer uma base de custos atribuível e detectar desvios.
- **Descrição do caso de uso** — Separar o processamento de estoque do acervo documental para evitar que o tráfego das lojas ou backups fora do escopo inflem a economia atribuída.

A área financeira obteria acesso ao faturamento, confirmaria a aprovação antes de habilitar o Cost Explorer, cuja ativação é irreversível, e ativaria as etiquetas de alocação `Workload`, `Environment` e `Owner` para instâncias e buckets dedicados. Prever até 24 horas para as chaves aparecerem e outras 24 para ativação. Verificar a cobertura no consumo faturado. Conciliar períodos anteriores com o inventário quando faltar histórico de etiquetas.

Filtrar custos diários sem combinação de tarifas entre contas (*Unblended cost*) por região, serviço e tipo de uso nos últimos três meses fechados. Comparar separadamente horas de instância, GB-mês e solicitações. Usar registros da aplicação para leituras por prefixo, pois as etiquetas do bucket não fornecem essa divisão. Resolver gastos sem atribuição antes da aprovação. Pode haver atraso superior a 24 horas no faturamento. O console padrão tem custo adicional de USD 0. Evitar detalhamento horário e a API da visão principal a USD 0.01 por solicitação paginada. Atribuir USD 0 de economia a esta etapa.

### Etapa 2 — Testar capacidade · semanas 2–3

- **Nome da ferramenta** — AWS Compute Optimizer.
- **Foco da ferramenta** — Avaliar o risco de desempenho das recomendações e validar o tamanho dos servidores.
- **Descrição do caso de uso** — Testar se a conciliação de estoque termina em máquinas menores mesmo com outro servidor indisponível.

A equipe de plataforma habilitaria o AWS Compute Optimizer com as permissões necessárias e verificaria pelo menos 30 horas de métricas nos últimos 14 dias para a janela padrão. Confirmar `CWAgent/mem_used_percent` com `InstanceId` no Linux. Revisar separadamente o ciclo completo de picos. Recomendações padrão não têm tarifa adicional. O monitoramento existente continua a ser cobrado. Falta de dados de memória ou picos pouco representativos impedem a mudança. Métricas aprimoradas de infraestrutura estão fora do escopo.

A proposta de `m5.large` (2 vCPUs, 8 GiB) reduz à metade a capacidade da `m5.xlarge` (4 vCPUs, 16 GiB). É uma hipótese de teste, sem recomendação real emitida. Reproduzir cargas anonimizadas de pico no ambiente de testes existente, incluindo perda de uma zona. Verificar folga de CPU e memória, vazão de disco, rede, novas tentativas e tratamento de duplicidades. Rejeitar opções que descumpram a seção 12.

Para servidores elegíveis com volumes EBS, verificar compatibilidade e capacidade, retirar um consumidor da fila após concluir o trabalho pendente, parar a instância, alterar o tipo e reiniciar em janela de manutenção. Verificar o funcionamento da instância e conciliar as contagens de mensagens antes de avançar. Preservar ambas as zonas. Restaurar o tipo anterior se os limites forem violados. A economia de USD 446.76/mês depende de que as horas dos quatro servidores sejam faturadas pelo novo tipo de instância do Amazon EC2. A mera aprovação de uma recomendação economiza USD 0.

### Etapa 3 — Alterar a classe de armazenamento · semanas 4–5

- **Nome da ferramenta** — Amazon Simple Storage Service (Amazon S3).
- **Foco da ferramenta** — Adequar o custo de retenção à frequência de consulta dos registros.
- **Descrição do caso de uso** — Manter conciliações históricas de fornecedores disponíveis para leitura imediata sem pagar a tarifa Standard em todos os lotes.

O responsável pelo acervo verificaria histórico de acessos, retenção, bloqueios legais e inventário de objetos. Excluir arquivos ativos, versões não atuais e cópias de recuperação. Testar em um subprefixo aprovado a transição por Lifecycle para S3 Standard-IA aos 90 dias, sem regra de expiração. Revisar os objetos já elegíveis antes da ativação. Validar somas de verificação, descriptografia e tempo de leitura de amostras antes de ampliar para duas partições. Incluir o piloto no volume total movido.

A Standard-IA abrange múltiplas zonas e permite acesso em milissegundos, com disponibilidade projetada menor (99.9% contra 99.99% da Standard). O mínimo faturável de 128 KB e a permanência mínima de 30 dias são compatíveis com objetos grandes e duradouros. Na base, a economia de armazenamento é de USD 150.73/mês antes de USD 2.57 em recuperação e acréscimo de GETs, ou USD 148.16/mês líquidos antes do trabalho compartilhado. A transição única custa USD 10.49.

## 9. Análise de custo-benefício

| Cenário-base, USD | Mensal | Anual |
| --- | ---: | ---: |
| Atual | 2450.68 | 29408.14 |
| Otimizado, com revisão | 1935.76 | 23229.12 |
| **Economia recorrente líquida** | **514.92** | **6179.02** |

A economia bruta de USD 597.49/mês cai para USD 594.92 na AWS após os custos de leitura. O subtotal AWS projetado passa a USD 1855.76. Descontar USD 80.00 de revisão mensal uma única vez para as duas mudanças. Com USD 1610.49 iniciais incluindo trabalho, o retorno simples ocorre em 3.13 meses após a mudança. O primeiro ano completo custaria USD 24839.60 com implantação. A economia líquida acumulada em 36 meses poderia atingir USD 16926.58 com demanda e preços constantes.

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

A [análise de sensibilidade](appendices/cost-model.pt-BR.md) varia de USD 208.45 a USD 815.60 líquidos por mês. Ela testa diferentes condições de elegibilidade e leitura. Os cálculos usam valores sem arredondamento intermediário. A faixa é ilustrativa e ainda pode haver prejuízo.

## 10. Segurança, privacidade e conformidade

Pelo modelo de responsabilidade compartilhada, a AWS protege a infraestrutura subjacente. A rede continua responsável por permissões, classificação de dados, comportamento das aplicações, atualizações do sistema operacional das instâncias e configurações. Separar a consulta de faturamento da autorização para mudanças. Exigir privilégio mínimo, autenticação multifator, aprovação por outro responsável, registros de auditoria, criptografia em trânsito e em repouso, acesso controlado às chaves e bloqueio de acesso público aos buckets. Manter identificadores e informações de saúde fora das etiquetas, dos registros usados na análise e dos dados de teste.

Dados de saúde são sensíveis segundo a LGPD. Antes do piloto, o responsável por privacidade e a assessoria jurídica devem mapear fluxos, confirmar finalidade e base legal aplicável, minimizar campos e validar retenção, descarte, resposta a incidentes e eventuais transferências internacionais. Isolar do piloto registros pessoais imprevistos. Respeitar determinações de preservação. A região brasileira e a criptografia, por si sós, não asseguram conformidade.

## 11. Riscos e mitigação

### Matriz de riscos

Avaliar probabilidade (P) e impacto (I) antes e depois dos controles. Baixo (B) = 1, médio (M) = 2, alto (A) = 3. Produto de 1–2 indica risco baixo, 3–4 médio e 6–9 alto. Cada célula mostra `P × I → nível`. São avaliações do piloto proposto, sem frequências históricas.

Uma coincidência excepcional é menos provável que uma mudança de demanda. Perda de registros ou paralisação das operações têm impacto alto. Atrasos recuperáveis ou gastos extras em geral têm impacto médio. O risco residual pressupõe controles eficazes. Um lote menor limita a exposição mesmo quando não altera a probabilidade do evento.

| ID · componente e exposição | Inicial | Responsável e prevenção | Gatilho e resposta | Residual |
| --- | --- | --- | --- | --- |
| R01 · EC2. Reduzir a capacidade à metade pode esgotar a memória. | M × A → A | Plataforma testa cada servidor sob carga. | CPU ou memória ≥ 75% no percentil 95. Concluir tarefas pendentes e restaurar o tipo. | B × A → M |
| R02 · Zonas de disponibilidade. Uma promoção coincide com a perda de zona. | B × A → M | Continuidade testa o pico em uma zona antes da mudança. | Limitação nos servidores remanescentes. Suspender a mudança e recompor capacidade na zona disponível. | B × A → M |
| R03 · Fila de estoque. Novas tentativas atrasam a reposição. | M × A → A | A equipe de operações de loja monitora a idade das mensagens e confere pedidos. | Atraso acima de 5 minutos no percentil 95. Restaurar consumidores e conferir o registro antes de reprocessar. | B × M → B |
| R04 · Integridade no S3. Um lote copiado falha na validação. | B × A → M | Equipe do acervo preserva originais e verifica a integridade. | Qualquer divergência. Suspender mudanças, preservar evidências e recuperar de fonte verificada. | B × M → B |
| R05 · Leituras no S3. Auditorias se concentram em lotes antigos. | M × M → M | Financeiro revisa leituras por prefixo todo mês. | Leituras em IA acima de 256 GB/mês na base. Pausar expansão e comparar classes novamente. | M × B → B |
| R06 · Disponibilidade do S3. Uma consulta não admite novas tentativas. | B × A → M | Equipe do acervo exclui fluxos urgentes e testa acessos. | Falha de leitura ou prazo menor. Suspender transições, repetir a leitura e planejar retorno verificado à Standard quando houver acesso. | B × M → B |
| R07 · Faturamento. Etiquetas ausentes distorcem a economia. | M × M → M | Financeiro cruza inventário e consumo faturado. | Cobertura abaixo de 100%. Suspender atribuição e refazer a base. | B × M → B |
| R08 · Retenção. Um prefixo inclui registros restritos. | M × A → A | Responsável por privacidade confere restrições e elegibilidade com o gestor do acervo. | Classificação incerta ou bloqueio legal. Isolar lote, preservar versões e consultar o jurídico. | B × A → M |
| R09 · Reversão. Cópias ou sobreposição excedem a previsão de contingência. | M × M → M | Plataforma orça um lote pequeno com versões retidas. | Necessidade de cópias ou capacidade extra. Restaurar primeiro o serviço essencial e recalcular o restante. | B × M → B |
| R10 · Viabilidade. Mudanças de volume ou preço comprometem o retorno. | M × M → M | Financeiro revisa demanda e preços AWS trimestralmente. | Retorno acima de 12 meses ou economia líquida nula ou negativa. Pausar expansão e refazer projeções com demanda comparável. | M × B → B |

R02 permanece médio porque um teste bem-sucedido não assegura capacidade durante uma indisponibilidade real. R01, R02 e R08 exigem revisão explícita dos responsáveis antes da expansão. Falhas de serviço ou integridade interrompem o piloto independentemente da classificação.

### Exposição financeira da reversão

A previsão inicial de USD 1610.49 cobre o trabalho planejado. Reverter a mudança de armazenamento da base poderia acrescentar USD 89.26 só em recuperação e solicitações COPY. Restaurar os quatro servidores, por sua vez, eliminaria USD 446.76 de economia por mês completo. Consultar o [cálculo de contingência](appendices/cost-model.pt-BR.md) antes de autorizar a expansão. Esses itens não são deduções recorrentes no modelo aprovado.

## 12. Indicadores de sucesso e monitoramento

Os limites propostos orientariam a expansão. Qualquer falha de integridade ou de serviço prevalece sobre as metas financeiras.

| Responsável e frequência | Critério de aceitação |
| --- | --- |
| Financeiro, semanal e depois mensal | Atribuir 100% dos gastos no escopo. A cada fechamento comparar custo observado mais trabalho de revisão com a configuração original recalculada para a mesma demanda. Exigir economia líquida positiva e retorno em até 12 meses. |
| Plataforma, no teste de pico e a cada mudança | Sob pico e perda de zona, exigir CPU e memória abaixo de 75% cada no percentil 95, sem limitação de disco ou rede nem perda ou duplicação de atualizações. Observar por 24 horas antes de expandir. |
| Operações de loja, continuamente | Alertar sobre erros no caixa e atraso de estoque acima de 5 minutos no percentil 95. Conferir disponibilidade mensal ≥ 99.95% e comparar custo por 1000 atualizações em períodos equivalentes. |
| Acervo, a cada lote e mensalmente | Exigir que 100% das leituras amostradas confiram com as somas de verificação em até um dia útil. Investigar leituras em IA acima de 256 GB/mês na base e recalcular antes de ampliar. |
| Responsável pela continuidade, antes da mudança e trimestralmente | Demonstrar recuperação em até 2 horas com perda de até 15 minutos de dados operacionais em exercício controlado. |

## 13. Recomendações

Começar com um par candidato e um subprefixo aprovado. Ampliar somente depois que os testes técnicos e um ciclo de faturamento fechado confirmarem a viabilidade. Se nenhum redimensionamento passar, o benefício isolado do armazenamento não atenderia ao prazo de retorno de 12 meses com o custo integral de implantação. Reavaliar o escopo. A cada trimestre, Financeiro e Engenharia devem rever em conjunto faixas de preço, padrões de acesso e previsões de pico e registrar cada mudança aceita uma única vez.

## 14. Conclusão

O cenário-base sustenta um piloto controlado. O tamanho dos servidores responde pela maior parte do benefício projetado, o que torna decisivo o teste de desempenho no pico. Só medições de gastos e níveis de serviço após uma mudança aprovada poderiam comprovar a estimativa.

## 15. Anexos

[Tarifas e quantidades](appendices/cost-model.csv) · [Cálculos, cenários e catálogos datados](appendices/cost-model.pt-BR.md)

## 16. Referências

Consulta em 2026-12-21. O anexo financeiro documenta as tarifas e os identificadores SKU do modelo. A seção 7 identifica os SKUs adicionais da comparação.

- [AWS Well-Architected · Cost Optimization](https://docs.aws.amazon.com/wellarchitected/latest/framework/cost-optimization.html) · [FinOps Foundation](https://www.finops.org/framework/principles/)
- [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html) · [Cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/activating-tags.html) · [Pricing](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/pricing/)
- [AWS Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/latest/ug/requirements.html) · [Metrics](https://docs.aws.amazon.com/compute-optimizer/latest/ug/ec2-metrics-analyzed.html) · [Pricing](https://aws.amazon.com/compute-optimizer/pricing/)
- [Amazon EC2 M5](https://aws.amazon.com/ec2/instance-types/m5/) · [Changing instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/change-instance-type-of-ebs-backed-instance.html)
- [Amazon S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html) · [Storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) · [Pricing](https://aws.amazon.com/s3/pricing/)
- [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/) · [Savings Plans](https://aws.amazon.com/savingsplans/faqs/) · [AWS Budgets pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/) · [S3 Intelligent-Tiering](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) · [LGPD, arts. 5, 6, 11, 16, 33, 46, 48](https://www2.camara.leg.br/legin/fed/lei/2018/lei-13709-14-agosto-2018-787077-normaatualizada-pl.html)

## 17. Responsável pelo Projeto

**Yuri Serrano** · [GitHub](https://github.com/yurijserrano)
