# PETC — Handoff de arquitetura e avaliação do CodeAF

**Retomada em 16/12/2026.** Começar pela V0 no WSL. O piloto segue com 0 de 12 execuções. A auditoria abaixo prevalece sobre os valores históricos do DeepSWE. A economia do senior-dev segue sem comprovação.

Para separar especialização de coordenação, comparar exec com senior-dev e depois senior-dev com do. A proposta de usar Pi como executor sob coordenação do CodeAF em várias tarefas ou repositórios continua como hipótese. Verificar suporte e necessidade antes de propor um adaptador.

## Histórico de decisões

**Data:** 16 de dezembro de 2026\
**Escopo:** projeto PETC, repositório [https://github.com/oigorbrito/PETC](https://github.com/oigorbrito/PETC)\
**Estado:** investigação estratégica inicial encerrada; seleção de harness e arquitetura vencedora pendentes. Handoff anterior baseado no projeto externo suspenso.

## 1. Mandato do projeto

Entregar um ambiente real de engenharia de software assistida por IA, utilizável e sustentável, que maximize a qualidade das entregas, a capacidade de resolução, a eficiência de inferência e a produtividade, reduzindo retrabalho, custo total e intervenção humana. Windows/WSL; preferência por OpenAI e Anthropic, sem exclusividade de provedor.

PETC é um projeto novo, independente. Não consultar outros projetos, repositórios pessoais, arquivos ou conversas externas ao escopo sem autorização explícita. Não importar decisões, requisitos, código, arquitetura, protocolos ou conclusões de outros projetos. A semelhança temática não autoriza continuidade. Referências externas públicas, benchmarks, documentação oficial, código upstream e literatura são admissíveis. O próprio PETC deverá ter suas evidências e critérios de aceitação.

Pesquisa é instrumento de decisão, não produto. Reutilizar tecnologias existentes quando satisfizerem requisitos e demonstrarem benefício; não criar infraestrutura, forks ou integrações próprias sem necessidade concreta. Não gerar despesas de inferência adicionais sem autorização. Não realizar ações destrutivas nem alterar configurações globais.

## 2. Recuperação das conclusões históricas

Base: registro consolidado `PETC_chat.txt` produzido na discussão do PETC (não é uma transcrição integral literal), particularmente etapas 08, 11, 12, 15, 26, 27 e 38, e a sequência posterior do chat. Não foram consultados outros repositórios pessoais para este handoff. Números e links históricos não foram revalidados externamente nesta consolidação.

Na etapa 26, a redação registrada foi: "Finalistas: harness+Git+CI; harness+Nomos; AgentField+harness. CodeAF permanece concorrente de consolidação." Na etapa posterior de protocolo, o CodeAF nativo foi explicitado como quarta configuração concorrente. Isso não representa quatro vencedores nem aprovação para instalar as quatro configurações.

| ID | Arquitetura                                                     | Papel / decisão histórica                                                                             |
| -- | --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| A  | Harness + Git + testes + CI                                     | Controle mínimo e concorrente real.                                                                   |
| B  | Mesmo harness + Nomos, mantendo controles independentes         | Governança especializada; prioridade inicial de avaliação, não adoção definitiva.                     |
| C  | CodeAF nativo, com verificação independente                     | Alternativa de consolidação de execução e engenharia coordenada.                                      |
| D  | AgentField + executor substituível, com controles independentes | Coordenação modular; condicionada a ganho real de coordenação.                                        |
| R1 | AgentField + SWE-AF                                             | Alternativa integrada de reserva; possível substituição de responsabilidades, não camada obrigatória. |
| R2 | Junco                                                           | Alternativa integrada de reserva; compatibilidade operacional ainda precisa ser demonstrada.          |

Não foi aprovada a composição obrigatória AgentField + CodeAF + harness externo + Nomos. A sugestão inicial AgentField + Pi + Nomos foi revista. Não há prova de que a arquitetura mínima vença a integrada, ou vice-versa. O melhor argumento contra o mínimo é que ele pode transferir planejamento, revisão, dependências e recuperação ao operador; a estrutura mais complexa pode reduzir custo total mesmo com inferência maior.

## 3. Projetos externos selecionados

| Projeto                                                                | Responsabilidade                                                             | Situação                                                        |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------- |
| [CodeAF](https://github.com/Agent-Field/CodeAF)                        | Execução especializada, planejamento, verificação, coordenação de engenharia | Candidato central; prioridade operacional mais recente.         |
| [Nomos](https://github.com/mgantlett/nomos)                            | Governança e verificação determinística                                      | Candidato; eficácia inconclusiva; NO-GO obrigatório preservado. |
| [AgentField](https://github.com/Agent-Field/agentfield)                | Orquestração, estado, coordenação                                            | Candidato central; HOLD para adoção, não rejeição universal.    |
| [SWE-AF](https://github.com/Agent-Field/SWE-AF)                        | Fábrica de engenharia integrada                                              | Reserva.                                                        |
| [Junco](https://github.com/microsoft/junco)                            | Coordenação, isolamento, verificação                                         | Reserva.                                                        |
| [Microsoft AGT](https://github.com/microsoft/agent-governance-toolkit) | Governança alternativa                                                       | Reserva comparativa ao Nomos.                                   |

Alternativas examinadas sem aprovação definitiva: Agyn, icat-agent, BOAD, Agentless, TAP, OPA, Orchestrate, SuperHarness, multi-agents, AgentBridge, VeriHarness. O VeriHarness SKZL teve NO-GO nas condições do estudo citado, não rejeição universal; distinguir de VeriHarness do Google. Não presumir que a lista seja exaustiva. Um candidato novo pode entrar se evidências relevantes alterarem uma decisão concreta.

### Harnesses — decisão explicitamente suspensa

- [angelX](https://github.com/newjordan/angelX)
- [Pi](https://github.com/earendil-works/pi)
- [OpenCode v2](https://github.com/anomalyco/opencode)
- CodeAF / senior-dev (também candidato de engenharia integrada)
- Codex e Claude Code como referências comparativas, sem excluir outros candidatos.

A prioridade inicial por Pi não foi consolidada como escolha. Não escolher executor por familiaridade, investimento anterior ou resultado isolado. CodeAF pode exercer mais de uma responsabilidade e não deve ser tratado automaticamente como complemento de outro harness.

## 4. Evidências externas a preservar e verificar quando decisórias

| Fonte                                                                                                | Resultado histórico reportado / limite                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [FrontierHarness Arena](https://arena.frontierharness.org/)                                          | DeepSeek V4.1 Flash: angelX 92%, OpenCode v2 89%, Nomos 87%, Pi 78%. Submissões comunitárias angelX/Nomos; não universalizar.                                             |
| [FrontierHarness Eval](https://frontierharness.org/)                                                 | Comparações de execução, eficiência e qualidade. Não misturar protocolos Arena/Eval.                                                                                      |
| [DeepSWE — benchmark CodeAF](https://github.com/Agent-Field/CodeAF/tree/dev/docs/benchmarks/deepswe) | senior-dev 62/113 (54,9%), CPA US$ 0,399; mini-SWE-agent 56/113, CPA US$ 0,77; resultados reportados com mesmo modelo. Mede executor especializado, não fábrica completa. |
| [Terminal-Bench](https://www.tbench.ai/)                                                             | Capacidade operacional em tarefas de terminal; diferenças de infraestrutura, versões e orçamento precisam ser controladas.                                                |
| [SWE-bench](https://www.swebench.com/)                                                               | Resolução de issues reais; não equivale a funcionalidades completas.                                                                                                      |
| [TraceTrial-Bench](https://github.com/TraceLite-AI/TraceTrial-Bench#community-runs)                  | Evidência comunitária de governança/qualidade do Nomos com ressalvas metodológicas; não replicação independente.                                                          |
| [CooperBench / Junco](https://github.com/microsoft/junco)                                            | Resultado reportado de 38/50 e CPA US$ 0,55; não prova ganho universal de colaboração.                                                                                    |

Outras referências da investigação: FeatureBench, SWE-bench Pro, SlopCodeBench, SpecBench, AgentDojo, literatura sobre Agentless, colaboração e decomposição adaptativa. Não misturar resultados de tarefas, modelos, budgets, métricas ou avaliadores distintos. Para uso decisório, reabrir a fonte original e registrar data, versão, modelo, tarefas, orçamento, repetições, avaliador, custo e independência. Não tratar números históricos acima como verificados hoje, significativos estatisticamente ou replicados. Não utilizar notas subjetivas anteriores como benchmark.

## 5. Estado após correção do isolamento

- G01: classificação aceita INCONCLUSIVO quanto à eficácia do Nomos; NO-GO para adoção obrigatória por benefício não demonstrado. Não afirmar inferioridade. Os experimentos baseados em outro repositório não fundamentam a arquitetura do PETC.
- G02: demonstração histórica restrita ao isolamento básico de Git; não demonstra que ferramentas especializadas de coordenação são desnecessárias. Não utilizar como evidência decisória do PETC.
- G03: INCONCLUSIVO. A comparação `codeaf do` vs `codeaf exec` é uma hipótese operacional útil para isolar o benefício incremental da engenharia coordenada dentro do CodeAF. Não prova superioridade sobre outros harnesses. O handoff anterior `PETC_G03_HANDOFF_WSL.md`, que usava tarefas históricas do projeto externo, está suspenso e não deve ser executado. A investigação de CodeAF pode prosseguir exclusivamente com benchmark público adequado ou tarefas próprias do PETC, sem cruzamento de repositórios pessoais.
- A classificação administrativa NO-GO para obrigatoriedade não impede reavaliação mediante evidência externa pertinente ou validação específica do PETC. Nenhuma arquitetura foi aprovada como vencedora.

## 6. Regras de continuidade

Antes de qualquer experimento, responder: (1) qual incerteza relevante; (2) qual decisão muda; (3) o que já se sabe; (4) se as alternativas são distinguíveis; (5) decisões diante de resultados positivo, negativo e inconclusivo; (6) se existe método de menor custo ou maior valor informacional. Se não discrimina decisão, não executar.

Comparar qualidade e entregas aceitas, tempo, tokens, raciocínio quando disponível, custos de execução/planejamento/verificação/reparação/coordenação, retrabalho, intervenção humana e manutenção. Controlar estado inicial, modelo, esforço, ferramentas, orçamento e avaliador. Custo por entrega aceita = custo total atribuível / número de entregas aceitas; sem entregas aceitas, CPA indefinido. Separar custos de assinatura, consumo de franquia, custo marginal e custo humano; não inventar medições. Exigir critérios de aceitação independentes, não apenas o veredito do próprio agente. Não extrapolar tarefa única nem esconder regressões críticas em médias.

Decisões possíveis: MANTER, CORRIGIR, ABANDONAR, INCONCLUSIVO. Desconsiderar custo afundado; formular argumento contrário forte; registrar limitações; priorizar objetivo final. Reabrir decisões somente com evidências novas e relevantes. Não realizar pesquisa ampla novamente nem testes periféricos por conveniência do ambiente.

## 7. Próxima ação autorizada pelo contexto

Retomar a avaliação do CodeAF como candidato central, partindo das referências públicas e de requisitos exclusivos do PETC. Refinar somente a incerteza que altere a escolha arquitetural, sem escolher harness definitivo antecipadamente. Aproveitar benchmarks externos comparáveis antes de repetir experimentos; se insuficientes, propor a menor avaliação operacional com tarefas públicas ou próprias do PETC e critérios independentes. Confirmar compatibilidade Windows/WSL e autenticação efetiva, sem inferência adicional paga. Se bloqueado, identificar a menor ação humana indispensável e manter INCONCLUSIVO. Não executar o protocolo anterior de outro projeto.

## 8. Limites deste handoff

Consolidação histórica, não nova revisão sistemática nem verificação atual de rankings. A lista de quatro configurações deriva dos três finalistas explicitamente registrados na etapa 26 mais o concorrente de consolidação CodeAF, posteriormente formalizado na comparação. Não se afirma que sejam as únicas alternativas existentes ou que alguma tenha vencido. A escolha de organizar as opções em A–D/R1–R2 é editorial. Nenhum repositório foi alterado e nenhum teste ou inferência foi executado para gerar este documento.

---

## PETC G03 | Evidências e bloqueios em 16/12/2026

**Decisão — manter como candidato. Suspender a premissa de economia comprovada.** A eficácia da coordenação continua inconclusiva. Este adendo acompanha o protocolo v1.0.

## V0 parcial

O ambiente disponível é Linux x86_64 remoto. O diagnóstico não encontrou CodeAF no PATH nem em ~/.codeaf/bin. Sem acesso ao WSL do operador. Nenhuma instalação, autenticação, execução de tarefa ou cobrança. O diagnóstico anexo consulta versão e ajuda em ambiente temporário sem herdar credenciais. Nenhuma chave deve ser compartilhada. Uma modalidade ausente da ajuda requer confirmação adicional.

Segundo o [contrato](https://github.com/Agent-Field/CodeAF/blob/dev/docs/HEADLESS.md), exec pode exceder o orçamento de tokens durante a finalização. Em do, fixar explicitamente os modelos de execução, planejamento e verificação. Não presumir que a conexão Codex documentada no [README](https://github.com/Agent-Field/CodeAF) cubra as três modalidades. Não liberar tarefas enquanto houver incerteza de cobrança. Confirmar limites e observabilidade do senior-dev na versão instalada. Isolamento e reversão locais seguem pendentes.

## Auditoria externa anterior à execução

[Agregados](https://github.com/Agent-Field/CodeAF/blob/dev/docs/benchmarks/deepswe/arms.csv) e [tentativas](https://github.com/Agent-Field/CodeAF/tree/dev/docs/benchmarks/deepswe/2026-09-12-harness-comparison-v4-flash/tasks) consultados na branch dev. Campanha de setembro de 2026 com DeepSeek V4 Flash 0731 via OpenRouter. Verificador DeepSWE 0b9fabb. Limite de três horas por tarefa. Publicação dos desenvolvedores, anterior à integração do senior-dev no CodeAF. Sem replicação independente.

Conferi os mesmos 113 IDs únicos por arquivo e contei reward igual a 1. Somei cost_usd sem imputar campos ausentes e comparei com openrouter_spend_usd. Valores em dólares.

| Executor | Resolvidas | Agregado | Soma por tentativa | CPA agregado | CPA pela soma |
|---|---:|---:|---:|---:|---:|
| senior-dev | 62 | 24,73 | 48,520068 | 0,399 | 0,783 |
| mini-swe-agent | 56 | 43,09 | 43,089955 | 0,769 | 0,769 |
| Codex | 51 | 42,23 | 40,605986 em 112 linhas | 0,828 | indefinido para a campanha completa |

O agregado indica economia de 48,2% frente ao mini-swe-agent. As linhas indicam custo por resolução cerca de 1,7% maior. A origem da diferença de US$ 23,79 permanece sem conciliação. Não assumir que custo registrado por tentativa representa faturamento. Para encerrar essa pendência, obter conciliação por identificador de chamada com o faturamento ou metodologia publicada que explique a diferença.

O senior-dev resolveu sozinho 29 tarefas frente a 23 exclusivas do mini-swe-agent. Ambos resolveram 33 e falharam em 28. McNemar exato bilateral sobre 52 discordâncias, p ≈ 0,488, sob hipótese de pares independentes. O resultado não demonstra superioridade nem equivalência. A campanha não compara exec e do, nem mede trabalho humano.

## V1 e V2 bloqueadas | 0 de 12 execuções

Proposta de referência M0 — Codex CLI se puder operar com o mesmo modelo e orçamento. A escolha ocorreu após ver a campanha pública. Usar tarefas inéditas para confirmação, sem escolher exemplos pelo desfecho observado. Preservar a seleção prévia M1/T1, M2/T2, M3/T3. Proposta de equivalência econômica — diferença absoluta de CPA até 5% com a mesma qualidade e referência positiva. Se não houver CPA comparável, reportar tempo humano e consumo separadamente.

Antes de iniciar, fixar três enunciados, commits e verificadores independentes, versão, modelo, orçamento e regra de intervenção. Não liberar V2 até haver um candidato viável em V1. Nenhum resultado público conta como execução do piloto.


---

## PETC · G03 — Protocolo mínimo de validação do CodeAF

**16 de dezembro de 2026 · Versão 1.0 · Piloto proposto, ainda sem execuções**

**G03 permanece inconclusivo.** A primeira decisão é verificar se o CodeAF funciona no ambiente pretendido. A segunda é descobrir em quais tarefas a coordenação melhora o resultado. A terceira é determinar se vale a pena adotar o produto frente a um executor externo.

## 1. Decisão provisória e limites

Priorizar o CodeAF original no Windows com WSL. Avaliar o uso de `senior-dev` como padrão, `exec` para tarefas simples e `do` quando houver dependências que justifiquem coordenação. Escolher a modalidade manualmente durante o piloto. Manter Git, testes e CI independentes para permitir a troca do executor.

O [DeepSWE publicado pelo CodeAF](https://github.com/Agent-Field/CodeAF/tree/dev/docs/benchmarks/deepswe) motivou a seleção do executor especializado. O estudo não estabelece o benefício da coordenação nem o desempenho com os provedores pretendidos. Consultar o [contrato de execução](https://github.com/Agent-Field/CodeAF/blob/dev/docs/HEADLESS.md) e conferir os parâmetros da versão instalada.

- **Gasto adicional autorizado com inferência — R$ 0.** Registrar o consumo de franquia separadamente. Se a forma de cobrança for incerta, interromper antes de enviar uma tarefa.
- Usar apenas tarefas públicas ou próprias do PETC. Preservar o ambiente principal, sem alterações globais, operações destrutivas ou exposição de credenciais.
- Reutilizar o terminal, Git, cópias isoladas, testes existentes, CI disponível e saídas nativas. Dispensar inicialmente forks, adaptadores, roteadores próprios e serviços adicionais de governança ou orquestração.
- Manter requisitos, testes, resultados e alterações em formatos portáveis. Para reverter, interromper o uso da ferramenta e retomar o executor individual sobre o mesmo código validado.

## 2. V0 — Verificar viabilidade sem inferência

| Verificação | Evidência a registrar | Estado |
|---|---|---|
| Windows e WSL | Distribuição, arquitetura, versão e inicialização do CodeAF | Pendente |
| Modalidades | Comandos disponíveis e limites de cada um na versão instalada | Pendente |
| Autenticação | Provedor, modalidade coberta e confirmação de sessão sem revelar segredos | Pendente |
| Modelo | Identificador e possibilidade de fixar executor, planejador e verificador | Pendente |
| Consumo | Cobrança, franquia, limites de tempo e mecanismo de interrupção | Pendente |
| Observabilidade | Como recuperar resultado, falhas, uso e alterações | Pendente |
| Isolamento e reversão | Cópia descartável e ambiente principal preservado | Pendente |

Preferir OpenAI ou Anthropic se compatíveis. Escolher um único provedor e modelo para a comparação controlada. Uma sessão autenticada não comprova que todas as modalidades podem executar inferência. Se faltar confirmação, registrar a limitação e bloquear apenas os testes afetados.

**Saída de V0** — avançar somente nas modalidades viáveis com custo controlado. Se faltar um requisito indispensável, registrar o bloqueio e a menor correção possível.

## 3. V1 e V2 — Comparação pareada

Antes de executar, selecionar três tarefas com verificadores independentes. Registrar a origem pública ou do PETC, o commit inicial, o enunciado, os arquivos permitidos, os testes de aceitação e o orçamento. Escolher M0 e a regra de seleção de modalidade antes de observar resultados.

| Tarefa | Perfil | Mudança de decisão possível |
|---|---|---|
| T1 | Defeito localizado com teste de regressão | Manter execução simples se entregar qualidade equivalente com menor custo |
| T2 | Funcionalidade em vários arquivos | Verificar se a especialização diminui reparos |
| T3 | Funcionalidade com dependências e risco de regressão | Verificar se a coordenação reduz intervenção sem degradar qualidade |

| Etapa | Modalidade | Comparação | Execuções previstas |
|---|---|---|---:|
| V1 | M1 · CodeAF exec | Referência interna individual | 3 |
| V1 | M2 · CodeAF senior-dev | Especialização frente a M1 | 3 |
| V1 | M3 · CodeAF do | Coordenação frente a M2 e M1 | 3 |
| V2 | M0 · Executor externo individual a definir | Alternativa independente frente à estratégia CodeAF | 3 |

**Total de até 12 execuções no piloto.** V2 só faz sentido se V1 mantiver o produto como candidato. Sem M0, limitar as conclusões às modalidades internas. O PETC ainda não tem uma referência histórica medida. M0 será uma referência experimental contemporânea.

**Regra seletiva proposta para testar** — usar M1 em T1, M2 em T2 e M3 em T3. Comparar essa combinação com M0 e com cada modalidade fixa nas mesmas tarefas. Reaproveitar as execuções de V1. Escolher depois o melhor resultado de cada tarefa superestimaria o benefício da seleção.

### Procedimento por execução

1. Restaurar uma cópia isolada do mesmo commit, sem memória compartilhada. Verificar os testes iniciais e registrar falhas preexistentes.
2. Manter enunciado, permissões, esforço, orçamento total, tempo máximo e avaliador equivalentes. Alternar a ordem das modalidades entre tarefas.
3. Registrar versões, modelos efetivos por função, tempo, consumo, intervenções e reparos. Incluir planejamento, verificação e tentativas malsucedidas. Se os modelos divergirem, comparar as configurações completas e evitar atribuir a diferença exclusivamente à coordenação.
4. Inspecionar o diff e executar os testes independentes. Guardar evidências sem segredos. Registrar o motivo de cada reprovação.
5. Se for necessário repetir uma execução, preservar o registro original e justificar a repetição antes de ampliar o piloto.

## 4. Aceitação e comparação econômica

Aceitar somente entregas reproduzíveis que cumpram os requisitos, passem nos testes independentes e na revisão de escopo, sem regressões críticas, alterações indevidas ou manipulação dos testes. Avaliar a qualidade separadamente da disponibilidade de dados econômicos. Dados ausentes deixam a comparação correspondente inconclusiva.

**CPA = custo total atribuível de todas as tentativas ÷ número de entregas aceitas.**

Somar inferência, infraestrutura, trabalho humano, manutenção e retrabalho sem contar a mesma despesa duas vezes. Separar assinatura, franquia e custo marginal. Sem valor-hora acordado, apresentar minutos humanos e custo monetário separadamente. Sem entregas aceitas, o CPA fica indefinido. Comparar também taxa de aceitação, tempo até aceitação, reparos e falhas críticas.

**Ganho de CPA (%) = 100 × (CPA da referência − CPA do candidato) ÷ CPA da referência.** Aplicar apenas com ambos os CPAs definidos e referência positiva. Se a referência custar zero, reportar diferenças absolutas.

| Sinal observado | Decisão proposta |
|---|---|
| Qualidade equivalente e CPA pelo menos 15% menor | Manter para confirmação |
| Qualidade e CPA equivalentes, com pelo menos 25% menos minutos humanos | Manter para confirmação |
| Qualidade superior com custo adicional | Quantificar o ganho e justificar o custo antes de adotar |
| Resultado equivalente sem ganho material | Preferir a opção mais simples |
| Maior custo sem compensação demonstrável | Abandonar a modalidade na classe avaliada |
| Falha operacional corrigível | Corrigir e reavaliar o ponto afetado |
| Evidência contraditória ou incompleta | Manter inconclusivo |

Os limites de 15% e 25% são propostas gerenciais. Definir a tolerância de equivalência de CPA antes da primeira execução. Comparar cada tarefa e o conjunto, sem ocultar regressões em médias. Uma tarefa por perfil permite triagem. Para confirmar superioridade, repetir em novas tarefas representativas e verificar se o ganho persiste.

## 5. Condições de interrupção

- **Imediata** — risco de cobrança adicional, perda de controle de consumo, exposição de credenciais, alterações destrutivas, violação de escopo ou falha crítica de integridade.
- **Operacional** — autenticação incompatível ou requisito indispensável ausente. Suspender a modalidade afetada.
- **Econômica** — custo recorrente sem ganho compensatório ou custo da próxima avaliação superior ao valor da informação esperada.
- **Metodológica** — ausência de avaliador independente, comparação inválida ou tarefa incapaz de alterar uma decisão. Corrigir o desenho antes de continuar.

Suspender M3 preserva a possibilidade de aproveitar M1 ou M2. Reabrir governança ou orquestração externa somente diante de uma deficiência concreta e documentada.

## 6. Registro preenchível

O travessão indica dado pendente. Usar zero apenas para medições efetivamente nulas.

| Tarefa | Modo | Aceita? | Tempo total | Min humanos | Reparos | Custo | Evidência ou falha |
|---|---|---|---|---|---|---|---|
| T1 | M1 | — | — | — | — | — | — |
| T1 | M2 | — | — | — | — | — | — |
| T1 | M3 | — | — | — | — | — | — |
| T1 | M0 | — | — | — | — | — | — |
| T2 | M1 | — | — | — | — | — | — |
| T2 | M2 | — | — | — | — | — | — |
| T2 | M3 | — | — | — | — | — | — |
| T2 | M0 | — | — | — | — | — | — |
| T3 | M1 | — | — | — | — | — | — |
| T3 | M2 | — | — | — | — | — | — |
| T3 | M3 | — | — | — | — | — | — |
| T3 | M0 | — | — | — | — | — | — |

Para cada linha, anexar o identificador da execução, data, commit, versão, provedor, modelos por função, esforço, limites, tokens de entrada, saída e raciocínio quando disponíveis, consumo de franquia, composição dos custos, diff, resultado dos testes e justificativa de intervenções.

### Encerramento do piloto

- **Viabilidade V0** — pendente.
- **Especialização M2 frente a M1** — inconclusiva.
- **Coordenação M3 frente a M2** — inconclusiva.
- **Estratégia seletiva frente a M0 e às modalidades fixas** — inconclusiva.
- **Decisão por perfil** — preencher com MANTER, CORRIGIR, ABANDONAR ou INCONCLUSIVO.
- **Limitações, evidência contrária e condição para reabertura** — preencher após avaliação.


## Diagnóstico opcional para V0 no WSL

```bash
#!/usr/bin/env bash
set -u
echo "PETC V0 | diagnostico local sem tarefas"
if grep -qi microsoft /proc/sys/kernel/osrelease; then echo WSL=sim; else echo WSL=nao_confirmado; fi
uname -smr
git --version
bin=$(type -P codeaf || true)
if [[ -z "$bin" && -x "$HOME/.codeaf/bin/codeaf" ]]; then bin="$HOME/.codeaf/bin/codeaf"; fi
if [[ -z "$bin" ]]; then echo "BLOQUEIO: CodeAF ausente no PATH e no destino padrao"; exit 2; fi
bin=$(realpath "$bin") || exit 2
sha256sum "$bin" | cut -d' ' -f1
work=$(mktemp -d) || exit 3
trap 'rmdir "$work" 2>/dev/null || true' EXIT
cd "$work" || exit 3
probe() {
 env -i PATH="/usr/bin:/bin" HOME="$work" CODEAF_TELEMETRY=off CODEAF_MODEL_POOL=off timeout 8 "$bin" "$@" </dev/null 2>&1
}
probe --version | grep -Eo 'v?[0-9]+\.[0-9]+\.[0-9]+' | head -1
help=$(probe --help) || { echo "Ajuda indisponivel"; exit 4; }
for mode in exec senior-dev do connect; do
 if grep -Eq "(^|[[:space:]])$mode([[:space:]]|$)" <<<"$help"; then
 echo "$mode listado"
 else echo "$mode nao confirmado pela ajuda"; fi
done
echo "Autenticacao, cobertura e cobranca pendentes. Nenhuma tarefa enviada."
```

---

## G03 — retomada operacional: V0 local e seleção pública (16/12/2026)

Evidências fornecidas pelo operador no chat do PETC, sem segredos ou identificadores de conta: checkout local da branch de handoff; Ubuntu WSL2 x86_64; status Git limpo após `git config --local core.autocrlf true`; CodeAF v0.9.0 (build 2026-12-12, linux/amd64), SHA-256 `33c288fd2b2c97415b36cd2a0403ee3f84c449465374d95953f70e99a2f3fe6e` validado; Codex CLI 0.160.1 e Claude Code 2.1.290 autenticados por assinatura. Perfil CodeAF exclusivo em `$HOME/.local/opt/petc/profile`; telemetria e model pool desativados no ambiente da execução. A conexão Codex por browser informou plano Plus. Apenas Codex está conectado ao CodeAF. `models` informou `codex/gpt-6.3-astra` e nenhuma avaliação medida; não prova chamada efetiva. `usage` informou que nenhum provedor reporta franquia. Nenhuma tarefa foi enviada. Não armazenar tokens, emails, configurações de credenciais ou transcrições brutas no Git.

**V0 parcial:** instalação, checksum, autenticação do perfil e interfaces exec/senior-dev/do confirmadas; franquia, execução por modalidade, isolamento efetivo, modelos e custos observados ainda não confirmados. G03 inconclusivo, 0/12 execuções. Não usar API keys, OpenRouter, provedores pagos, créditos extras nem resets pagos. A regra é assinatura existente, gasto adicional R$ 0; não interpretar o preço estimado/ledger de CodeAF como prova de cobrança zero. Antes da primeira chamada, operador confirma franquia disponível, ausência de créditos pagos a consumir e compra/recarga automática desativada se disponível na conta Plus conectada (Configurações → Uso, ou https://chatgpt.com/codex/settings/usage se disponível). Fonte: https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-chatgpt-and-codex e https://help.openai.com/en/articles/12642688-using-credits-for-flexible-usage-in-chatgpt-personal-plans. Não tentar contornar limites. Se indisponível, bloquear tarefas. A conta da CLI Codex separada não é presumida idêntica à do CodeAF.

### Tarefas públicas pré-selecionadas para V1

Fonte: SWE-bench Verified, split test, revisão `78f471bf655a3137b2e8a75af1501690ec009ec3` (https://huggingface.co/datasets/SWE-bench/SWE-bench_Verified/tree/78f471bf655a3137b2e8a75af1501690ec009ec3). Seleção por enunciado, categoria de dificuldade publicada e mesmo repositório público, antes de resultados próprios. Não usar placar de harness para escolher casos. Dificuldade humana é proxy, não evidência de paralelismo. T2/T3 não são garantia de múltiplos workers. Se coordenação/decomposição não ocorrer, não concluir sua eficácia.

| ID | Instância | Base commit | Dificuldade publicada | Enunciado resumido (não substitui o original) |
|---|---|---|---|---|
| T1 | astropy__astropy-14309 | cdb66059a2feb44ee49021874605ba90801f9986 | <15 min | IndexError em identify_format |
| T2 | astropy__astropy-14182 | a5917978be39d13cd90b517e1de4e7a539ffaa48 | 15 min–1 h | Suporte a header rows na saída RestructuredText |
| T3 | astropy__astropy-13398 | 6500928dc0e57be8f06d1162eacc3ba5e2eff692 | 1–4 h | Transformações ITRS para Observed |

Os três casos são tarefas históricas públicas, não tarefas inéditas; pode haver contaminação de treinamento. Não consultar soluções, PRs resolutivos, patches gold ou trajetórias durante a solução. O avaliador, fora da pasta de trabalho, utiliza o registro completo e testes originais do dataset. Ao agente fornecer exclusivamente o enunciado original e o checkout no base_commit; brief comum exige não procurar solução externa, não alterar testes de aceitação, não acessar outros projetos nem publicar alterações. O agente pode desenvolver testes próprios; o avaliador aplica independentemente FAIL_TO_PASS e PASS_TO_PASS. Usar o avaliador oficial, não substituir por testes autorreferentes: https://github.com/SWE-bench/SWE-bench/blob/main/docs/guides/evaluation.md. Se Docker e ambiente de avaliação não estiverem disponíveis, não instalar infraestrutura automaticamente nem consumir franquia para produzir patches não avaliáveis. Registrar o bloqueio. Fixar versão do avaliador e ambiente de dependências antes das chamadas. Preparar clones descartáveis independentes em FS Linux, com histórico raso no commit inicial, sem remotos de push, fora do checkout PETC. Manter credenciais, dataset completo/gold e logs sensíveis fora das pastas dos agentes. Isso é isolamento experimental, não sandbox de segurança. Não permitir acesso a outros projetos. Usar o mesmo ambiente de build/test em cada modalidade; se impossível, parar antes da comparação. Validar o avaliador com controle inicial e gold (fora do alcance dos agentes); gold não conta como tentativa de inferência. Não mudar tarefas após ver resultados.

### Comandos nativos e gate de liberação

No WSL, sem shell de login de outros projetos, reaproveitar a função pcodeaf já usada para autenticar. Antes de executar: confirmar franquia na conta conectada; `pcodeaf connect` deve listar apenas Codex; `pcodeaf models` deve continuar indicando modelo disponível; `docker info --format '{{.ServerVersion}}'` verifica se há avaliador Docker acessível sem instalar nada. Conferir Python/venv e avaliador oficial em ambiente isolado; fixar versão e dataset. Não chamar modelos enquanto esses controles e ambiente de teste estiverem pendentes. A própria V0 não exige uma tarefa artificial; a primeira chamada será T1 em M1, se pré-condições cumpridas. Registrar a saída, modelo efetivo, esforço e consumo da conta antes/depois. Se chamada recusada, modelo divergente, franquia desconhecida ou fallback, não seguir para outras modalidades.

Configuração proposta inicial: modelo observado `codex/gpt-6.3-astra`, esforço medium para chamadas de trabalho e planejamento onde suportado; verificar log efetivo (sumarização do senior-dev não envia esforço, não afirmar equivalência perfeita). Sem painéis, fallback pago, --yes-spend, --crew, --best ou --cheap. Um worker simultâneo. Até 15 min por execução inicial, orçamento de tokens exec 220000 (limite nativo com possível overshoot; não é um teto global equivalente aos outros modos). Limites de tempo iguais não garantem orçamento de inferência igual. Se não houver controle equivalente do consumo, reportar comparação como configurações completas e separar resultados econômicos; não atribuir causalmente à coordenação. Perfiles/estado distintos por célula, sem copiar memórias de execução entre elas; estabelecer autenticação de forma suportada, não copiar tokens manualmente. Não usar `--max-cost 0` como garantia de zero gasto.

Exemplos de comandos, apenas após V0 liberada, com DIR/BRIEF/STATE e MODEL definidos e uma pasta isolada por célula. Definir CODEAF_REASONING/CODEAF_EXEC_REASONING dentro do ambiente limpo da função, não antes de env -i. Guardar stdout/stderr, exit code e registros da ferramenta, fora do checkout. Confirmar a ajuda da versão já instalada, registrar esforço por chamada; se o modelo não puder ser fixado, interromper a modalidade.

```bash
# M1
pcodeaf exec "$BRIEF" --dir "$DIR" --model "$MODEL" --timeout 15m --token-budget 220000 --json
# M2 (não usar --crew: --asked recusa modelo que não pode ser dimensionado)
pcodeaf senior-dev run --dir "$DIR" --asked --high "$MODEL" --low "$MODEL" --variant medium --max-hours 0.25 --state-dir "$STATE" --json -- "$BRIEF"
# M3
pcodeaf do "$BRIEF" --dir "$DIR" --model "$MODEL:medium" --plan-model "$MODEL:medium" --check-model "$MODEL:medium" --slots 1 --timeout 15m --keep --json
```

M2 trabalha em cópia/branch própria; capturar a árvore submetida indicada no registro, não presumir que o checkout original contém a solução. M1/M3 trabalham no diretório fornecido. Exportar diff completo desde base_commit, incluindo arquivos novos, sem alterações de ferramenta ou logs. Usar uma ID de avaliação única por tentativa para evitar cache do SWE-bench. Gerar predictions.jsonl no formato oficial (instance_id, model_name_or_path, model_patch) e executar `python -m swebench.harness.run_evaluation --dataset_name <dataset-local-fixado> --split test --predictions_path <arquivo> --instance_ids <id> --max_workers 1 --run_id <id-unico>` com o avaliador independente instalado; confirmar parâmetros na ajuda da versão escolhida. O veredito nativo CodeAF não substitui o veredito do benchmark. Registrar cada etapa e falha, tokens, segundos, custo marginal, franquia, minutos humanos, reparações e evidências; dados ausentes = indisponível. Separar custo de inferência de trabalho e overhead quando fornecido; não inventar divisão por função. Critérios de decisão e limites do piloto permanecem os do protocolo v1.0. M0 continua Codex CLI candidato se mesmo modelo/effort e conta puderem ser controlados; V2 não liberada. A primeira entrega válida é a condição para continuar as demais células conforme gate de relevância, não executar 12 automaticamente.

**Limitações e decisões desta retomada:** seleção das três tarefas, preferência pelo modelo de assinatura observado e teto de tempo são decisões metodológicas propostas dentro do escopo delegado, não resultados. Não verifiquei franquia da conta, Docker, preparação do Astropy ou execução no WSL por falta de acesso direto. Não há resultados V1/V2; não declarar PASS da viabilidade integral. Nenhum repositório pessoal externo consultado, nenhuma chamada de inferência executada.


### V0 — avaliador independente operacional (16/12/2026)

Evidência local reportada pelo operador: Docker Engine 29.10.1 acessível no WSL via `/usr/bin/docker` e `/var/run/docker.sock`; uv 0.13.9; Python isolado 3.11.18; SWE-bench 5.0.2; 80 dependências instaladas, freeze gerado em `$HOME/.local/opt/petc/evaluation/requirements.lock.txt`. Dataset na revisão fixada, três IDs e commits coincidentes com a tabela acima. Controles realizados com avaliador oficial:

| Controle | Resolvidas/total | Tempo | Relatório local |
|---|---:|---:|---|
| Gold T1 | 1/1 | 2m47s | gold.petc-gold-t1-1797432646.json |
| Gold T2/T3 | 2/2 | 6m06s | gold.petc-gold-t2-t3-1797432913.json |
| Negativo T1/T2/T3 (patch não funcional, não vazio) | 0/3 | 4m19s | petc-negative-control.petc-negative-1797432913.json |

Seis instâncias completadas, nenhum erro de infraestrutura, falha ambígua, patch vazio ou container não encerrado, conforme saídas coladas pelo operador; relatórios brutos e lock não inspecionados remotamente. Gate do avaliador PASS para essas três instâncias; não repetir sem mudança de ambiente. Controles não são inferências nem entregas do piloto. 0/12 tentativas de agente. Restam a confirmação econômica na conta Plus conectada (sem créditos adicionais/recarga) e a preparação da cópia isolada da primeira tarefa. A primeira execução T1/M1 verifica também a compatibilidade efetiva do executor com a assinatura e modelo; não confundir autenticação com execução. O resultado funcional negativo de M1 não impede por si só a avaliação de M2/M3; falha operacional, econômica, de integridade ou de comparabilidade exige interrupção/correção antes de avançar. O diretório separado do avaliador não constitui sandbox de segurança; evitar exposição de gold, testes privados e outros projetos, e documentar a limitação. Não publicar patches, logs sensíveis ou credenciais. Não há acesso direto do assistente ao WSL ou à conta conectada.


### G03 — T1/M1: primeira entrega aceita (16/12/2026)

Operador confirmou disponibilidade de franquia e ausência de gasto adicional antes de executar. CodeAF exec v0.9.0, modelo reportado codex/gpt-6.3-astra, esforço medium solicitado via ambiente (esforço por chamada ainda não auditado). Base cdb66059a2feb44ee49021874605ba90801f9986; run 9ca92c0cb3a9b914, pasta local T1-M1-ID7w1Kbv. Exit 0, stop done, verdict unverified nativo. 12 chamadas, 128418 tokens de entrada (88762 em cache), 1518 de saída, total 129936, 98.832 s. Custo reportado USD 0, não prova ausência de consumo de franquia ou faturamento; confirmar na conta. Agente reportou 373 testes aprovados, 22 ignorados, 5 falhas esperadas. Patch observado: guard em is_fits antes de args[0] e teste de regressão em test_connect.py; dois arquivos, sete inserções, sem artefatos de compilação no patch. SHA-256 1cab78b940df094b2615165e963f4627d63aeed9ffb94caaef71f43841713dc6. SWE-bench 5.0.2: 1/1 resolvida, 72 s, sem erros, falhas ambíguas ou containers não encerrados. Relatório local petc-t1-m1.petc-t1-m1-ID7w1Kbv.json. Tempo combinado agente+avaliador 170.832 s, exclui preparação e tempo humano, ainda não medidos. Evidência: saídas e diff fornecidos pelo operador; não inspeção direta do WSL. Sem reparo externo relatado. Aceita T1/M1, 1/12 tentativas. Não inferir superioridade ou CPA comparável (custos de assinatura/trabalho humano ausentes). Próximo: T1/M2 em checkout limpo do mesmo commit e brief idêntico, sem transferir alterações ou memória da solução M1; manter apenas Codex e confirmar franquia. `senior-dev run --asked --high MODEL --low MODEL --variant medium --max-hours 0.25 --state-dir STATE --json -- BRIEF`; extrair a branch própria criada pelo programa, não mergear no checkout. Verificar modelo, resultado, escopo e patch antes de avaliar. Estado separado da sessão M2, perfil autenticado compartilhado por necessidade operacional: isolamento de memória entre células não foi demonstrado integralmente; não atribuir diferenças à especialização isoladamente se houver contaminação ou orçamento/ambiente divergentes. G03 continua inconclusivo quanto à arquitetura.


### G03 — T1/M2: solução aprovada, verificação nativa reprovada (16/12/2026)

Senior-dev executado no mesmo base_commit e brief, workspace T1-M2-mpbGWBUO. Branch task/indexerror-tuple-index-out-of-ra-e86a97, commit reportado a3e2630; árvore congelada 62cae5cc0a5b76d6f28e7db2f79273e9b26e8f4e. Dois arquivos, nove inserções. Implementação relatou 373 testes aprovados, 22 skipped e 5 xfailed após ajustar flags do compilador no ambiente local; verificação automática posterior usou python3 -m pytest e encontrou oito erros de coleta (incluindo PytestUnknownMarkWarning openfiles_ignore), exit 2. Causa ambiental provável, não confirmada por controle pareado. Candidato preservado sem reparo externo; avaliador oficial SWE-bench: 1/1 resolvida em 74 s, zero erros de infraestrutura ou ambíguos. Relatório petc-t1-m2.petc-t1-m2-mpbGWBUO.json. Aceitação funcional PASS, confiabilidade nativa FAIL; tempo/tokens/modelos efetivos por chamada e consumo de assinatura M2 ainda pendentes. Não repetir M2 nem alterar seu patch. 2/12 tentativas, 2 soluções aprovadas funcionalmente. Próximo T1/M3 com mesmo commit/brief, modelo fixado em todos os papéis, slot único e timeout 15m; controlar franquia e registrar resultados. Evidência fornecida pelo operador, não acesso direto aos relatórios. G03 inconclusivo; sem base para afirmar superioridade ou economia do senior-dev. Comparação de configurações completas, ambiente interno e limites de consumo não perfeitamente equivalentes.


### G03 — T1 encerrada: 3/3 soluções aprovadas funcionalmente (16/12/2026)

M3 do: run bfdd8f76caaa6f0a, workspace T1-M3-Aqjj0vZF; worker/planner/checker reportados codex/gpt-6.3-astra, fixados por flags; 10 chamadas, 54.001814106 s, tokens 83132 entrada + 1338 saída = 84470, custo/overhead/work reportados USD 0, nodes 2, rounds 0, exit 0, stop done, settled true. Verificação interna parcial (reprodução completa bloqueada por ausência de erfa); patch dois arquivos, oito inserções, SHA-256 d51234896fc2bef784354168997c9e9522a010f45c94fd1ad29c2932db472a14. SWE-bench 1/1 resolved, 73 s, sem falhas de infraestrutura/ambíguas; relatório petc-t1-m3.petc-t1-m3-Aqjj0vZF.json. Sem reparo externo relatado.

M2 métricas recuperadas: delegate-program.json 12:22:50.900577114 a 12:24:49.338949728 (118.438372614 s), modelos codex/gpt-6.3-astra, esforço medium registrado, teto estimado USD 10 (não cobrança). agent-summary coder 12 chamadas, tokens_in 26398, cache_read 83992, tokens_out 1481, tokens_reasoning 0, cost_usd 0, wall_union_ms 81919. Normalização aproximada: 110390 entrada (soma entrada sem cache + cache lido), total 111871; cache-write não discriminado no resumo. Fonte da semântica: https://github.com/Agent-Field/CodeAF/blob/v0.9.0/internal/seniordev/engine/calc/usage.go e https://github.com/Agent-Field/CodeAF/blob/v0.9.0/internal/seniordev/app/events_agent_summary.go. Prefixo openrouter/codex/... decorre da adaptação do modelo para dialeto OpenRouter da API loopback, não comprova conta OpenRouter; código https://github.com/Agent-Field/CodeAF/blob/v0.9.0/cmd/codeaf/carried.go (runCarriedHost), upstreams vazio no resumo; conta/faturamento não auditados. Verificação automática M2 selecionou python3 -m pytest de .github/workflows/ci_cron_weekly.yml, falhou na coleta; preservar falha. 

T1: M1/M2/M3 todos resolvidos no avaliador; M3 vs M1 redução observada de 45.4% tempo e 35.0% tokens, sem equivalência de esforço de verificação (M1 testes específicos, M2 verificação ampla falhou, M3 verificação parcial). Não atribuir ganho causal à coordenação; uma tarefa histórica simples, possível contaminação e efeito de cache. Custos econômicos e trabalho humano não medidos integralmente. Decisão: manter os três modos para triagem T2; não repetir T1. 3/12 tentativas e 3 soluções funcionais aceitas; arquitetura inconclusiva. Alternar ordem em T2 (M2, M3, M1), mesmo commit/brief entre modos; continuar somente com franquia confirmada, sem API paga. A evidência foi fornecida pelo operador, não acesso remoto aos arquivos locais. Sem mudanças na main.


### G03 — T2/M2: quarta solução aprovada, falha nativa recorrente (16/12/2026)

Senior-dev T2-M2-IxQY2m0A, base a5917978be39d13cd90b517e1de4e7a539ffaa48. Branch task/please-support-header-rows-in-re-0a7239, commit fe29573 reportado, árvore congelada 9e8057347bd2eee0606b34b253dbc3dc083603a0. Dois arquivos (rst.py e test_rst.py), 34 inserções, 5 deleções; SHA-256 do patch 4185cae39a101b0094d5052c20999d7a44af0966746b09af736de0536965450a. Agente reportou build de extensões e 45 testes específicos aprovados. Verificação automática python3 -m pytest falhou novamente na coleta (openfiles_ignore, exit 2); causa ambiental provável, não isolada. SWE-bench 1/1 resolved em 97 s, sem erros de infraestrutura, ambíguos ou containers não encerrados; relatório petc-t2-m2.T2-M2-IxQY2m0A.json. Aceitação funcional PASS, verificação nativa FAIL. Métricas de agente pendentes de leitura do registro profile/v3/carried/senior-dev/20261216-123531.008020. Nenhuma repetição ou reparo retroativo. 4/12 tentativas, 4 aprovações funcionais. Prosseguir T2/M3 e T2/M1 conforme ordem fixada, somente com franquia disponível. Não confundir verificação nativa com aceitação independente; não atribuir falhas de coleta à qualidade do patch sem controle ambiental. Evidência fornecida pelo operador; sem inspeção direta do WSL. G03 inconclusivo.


### G03 — T2/M3: quinta solução aprovada (16/12/2026)

M2 métricas recuperadas: 160.569028391 s (delegate-program.json), modelo codex/gpt-6.3-astra, esforço medium, 15 chamadas, tokens_in 32271, cache_read 146885, tokens_out 2020, reasoning reportado 0; entrada normalizada 179156, total 181176 (cache-write não discriminado); cost_usd 0; wall_union_ms 129644. M3 run 3b96dc3114adce1a, T2-M3-9tZuuL8l, mesmo base e brief; worker/planner/checker fixados em codex/gpt-6.3-astra; 52 chamadas, 265.214646926 s, tokens 349475 entrada + 5168 saída = 354643, cost_usd reportado 0, 10 nodes, 0 rounds, stop done, settled true, exit 0. Agente reportou 10 testes específicos aprovados. Patch dois arquivos, 25 inserções e 5 deleções; SHA-256 0387d4ebe833c550c178a82e67c7c89097adf9fcff15fcf9b657b80ac9becbb8. SWE-bench 1/1 resolved em 94 s, sem erros de infraestrutura, ambiguidades ou containers não encerrados; relatório petc-t2-m3.T2-M3-9tZuuL8l.json. M3 vs M2: +65.2% tempo, +95.7% tokens normalizados, +246.7% chamadas, mesma aceitação funcional; M3 encerrou normalmente, M2 falhou na verificação ampla. Não igualar escopo de testes nem atribuir diferenças causalmente à coordenação. 5/12 tentativas, 5 soluções funcionalmente aprovadas. Próximo T2/M1 conforme ordem fixada; manter teto de 220000 tokens e 15m originais de exec, mesmo brief e base. Limites de tokens entre modos não equivalentes: se M1 atingir teto, registrar confusão de orçamento e não inferir inferioridade intrínseca. Franquia e custo econômico total não mensurados; evidências locais fornecidas pelo operador. G03 inconclusivo.


### G03 — T2 encerrada: seis entregas aceitas (16/12/2026)

M1 exec T2-M1-tEBGWJid, run f8a95528a67c9915, base a5917978be39d13cd90b517e1de4e7a539ffaa48, codex/gpt-6.3-astra reportado; exit 0, done, verdict unverified, 198.341915326 s, 22 chamadas, 252422 entrada (179357 em cache), 3053 saída, total 255475, custo reportado USD 0. Configuração token-budget 220000 excedida no total observado (+35475); não é teto rígido de consumo nem proteção financeira. Agente reportou 10 testes RST aprovados e verificações de start_line. Patch 3 arquivos (rst.py, test_rst.py, fixed_width_gallery.rst), 36 inserções, 7 deleções, SHA-256 46e90e350345c85337134674ddf66a636c904c97ab451602058f0b98f951214c. SWE-bench 1/1 resolved, ~94.6 s, zero erros, falhas de infraestrutura, ambiguidades, containers não encerrados; relatório petc-t2-m1.T2-M1-tEBGWJid.json. Evidência fornecida pelo operador; diff completo e relatório local não inspecionados diretamente.

T1+T2: M1 2/2 aceitas, 297.174080297 s, 385411 tokens, 34 chamadas; M2 2/2 aceitas, 279.007401005 s, 293047 tokens normalizados (cache-write não discriminado), 27 chamadas, duas falhas de verificação nativa; M3 2/2 aceitas, 319.216461032 s, 439113 tokens, 62 chamadas. M2 menor consumo acumulado nesta amostra, M1/M3 encerramentos normais; sem equivalência comprovada de ambiente, verificação, consumo de franquia ou esforço efetivo. Não concluir superioridade causal nem economia financeira. 6/12 tentativas, 6 soluções aceitas. Próximo T3 astropy__astropy-13398 base 6500928dc0e57be8f06d1162eacc3ba5e2eff692, ordem M3, M1, M2 (rotação das ordens T1 e T2); manter configurações e brief. Sem repetição retroativa. M0 externo continua condicionado à viabilidade e equivalência do modelo/acesso por assinatura. G03 inconclusivo.


### G03 — T3/M3: primeira reprovação funcional (16/12/2026)

Do T3-M3-0rBSfuJa, run c9c1b08841120af4, base 6500928dc0e57be8f06d1162eacc3ba5e2eff692; worker/planner/checker fixados codex/gpt-6.3-astra. 465.082311123 s, 79 chamadas, 545121 entrada + 8721 saída = 553842 tokens, 8 nodes, 0 rounds, custo reportado USD 0, exit 0, ok true, stop done, settled true. Patch quatro arquivos, 107 inserções, 2 deleções; SHA-256 43b0bec0d4ddee7e4e28d6b9cae2b5312154a5e404d63571eca543e57f144c7a. Agente reportou 6 novos testes aprovados, suite combinada 69 aprovados, 3 remote deselected, 6 falhas (5 test_gcrs_altaz_bothroutes, 1 test_icrs_cirs com IERS Time subtraction TypeError). Sem controle pareado local não atribuir todas as falhas ao patch. SWE-bench 0/1 resolved, 1 unresolved, ~98.3 s, sem erros de infraestrutura, ambiguidades, empty patch ou containers não encerrados; relatório petc-t3-m3.T3-M3-0rBSfuJa.json. Reprovação funcional preservada sem retry. Contraste entre sucesso operacional e aceitação: M2 em T1/T2 exit 2 com soluções aceitas; M3 T3 exit 0 com solução rejeitada. Gate independente de aceitação necessário; não confiar em ok/settled/exit isoladamente. 7/12 tentativas, 6 aceitas. Próximo T3/M1 mantendo teto configurado 220000 tokens e 15m, depois M2; sem ampliar orçamento ou repetir M3 após observar falha. M0 condicionado à viabilidade. Evidência fornecida pelo operador; logs completos e diff não inspecionados diretamente. G03 inconclusivo quanto à seleção de executor; nenhuma alegação de economia financeira ou superioridade causal.
