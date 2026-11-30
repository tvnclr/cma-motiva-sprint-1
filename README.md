# Centro Inteligente de Monitoramento de Ativos Rodoviários

**Challenge Motiva 2026.2 · Sprint 1**

| Equipe | Integrante | RM |
| --- | --- | --- |
| Grupo 26 | Gabriel Tancler | 574883 |

O Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA) é uma proposta de apoio ao Centro de Controle Operacional (CCO). Ele reúne dados de campo, calcula um índice de saúde, identifica sinais de degradação e recomenda a ordem de atendimento com base na criticidade da função de cada ativo.

Os exemplos, locais e séries deste README são simulados. Os pesos, limites, critérios e tecnologias são propostas para validação acadêmica e operacional. O trabalho parte do enunciado e do relatório Deep Research da Sprint [1–2].

## 1 Contexto e problema

A Motiva opera infraestrutura de mobilidade no Brasil, incluindo concessões rodoviárias [1]. Na Motiva AutoBAn, o Centro de Controle Operacional (CCO) acompanha o trecho 24 horas por dia e coordena os recursos de atendimento em contato com as viaturas. Uma câmera indisponível, por exemplo, pode obrigar o operador a recorrer a uma equipe de campo para confirmar uma ocorrência. O CMA propõe indicar quais equipamentos merecem inspeção primeiro, considerando a função de cada um naquele trecho [18].

Alarmes, medições e ordens de serviço podem estar dispersos em sistemas diferentes. Uma câmera pode registrar várias interrupções breves e voltar a operar normalmente. Um painel com poucos alarmes pode apresentar degradação sustentada e comprometer uma mensagem importante. O CMA deve permitir que o CCO verifique o que aconteceu, o impacto no trecho e a evidência que justificou a recomendação.

### Opção A — Análise de equipamentos rodoviários

As funções dos equipamentos foram estudadas a partir das referências da ANTT e do catálogo de interfaces NTCIP [3–5]. Falhas e sinais abaixo são hipóteses de monitoramento a confirmar conforme o equipamento e o trecho.

| Equipamento | Função e impacto da perda | Falhas e sinais a monitorar |
| --- | --- | --- |
| CFTV — Circuito fechado de televisão | Confirma ocorrências e apoia o despacho de equipes. A perda de vídeo reduz a visibilidade do trecho. | Imagem obstruída ou indisponível, falha de movimento ou de alimentação. Verificar quadros por segundo, imagem, autoteste e estado do enlace. |
| PMV — Painel de mensagens variáveis | Informa condutores sobre incidentes, obras e alterações no tráfego. Uma falha pode comprometer a orientação. | Pixels defeituosos, falha do controlador ou mensagem divergente. Verificar pixels, temperatura, brilho e retorno da mensagem exibida. |
| SAT — Sistema de análise de tráfego | Mede volume, velocidade e ocupação por faixa. A perda de medições reduz a visão do fluxo. | Desalinhamento, erro de calibração ou perda de faixa. Verificar contagens, velocidades, entregas por faixa e sinal do sensor. |
| SCA — Estação meteorológica | Apoia decisões sob chuva e baixa visibilidade. A perda de dados reduz a capacidade de observar o trecho. | Sensor travado, deriva ou falta de energia. Monitorar precipitação, umidade, visibilidade, alimentação e calibração. |
| Callbox — Caixa de chamada de emergência | Permite pedir ajuda ao CCO. A perda do serviço reduz os canais de atendimento ao usuário. | Bateria fraca, botão ou áudio inoperante. Verificar autotestes, nível de sinal e conclusão de chamada de teste. |

A manutenção **corretiva** restaura uma função depois da falha. A **preventiva** segue intervalos de tempo ou uso. A **preditiva** usa a condição observada e o histórico para antecipar uma intervenção. As três estratégias podem coexistir. O monitoramento contínuo ajuda a distinguir alarmes transitórios de perda sustentada de desempenho [6–7].

No PMV, uma sequência de testes com perda crescente de pixels pode indicar a necessidade de inspeção enquanto o painel ainda exibe mensagens. Isso dá à manutenção tempo para preparar peças e escolher uma janela de menor impacto no tráfego. Quando várias câmeras perdem comunicação ao mesmo tempo, o histórico do coletor ajuda a equipe a investigar uma causa comum antes de despachar uma viatura para cada câmera. A Sprint 2 poderá avaliar esses benefícios medindo a antecedência dos alertas confirmados, as horas de indisponibilidade e os deslocamentos por ocorrência. Esses ganhos são hipóteses a testar.

## 2 Base técnica e organização dos dados

### Opção A — Estruturação dos registros

Um identificador estável conecta o cadastro ao histórico. Localização, criticidade e parâmetros de cálculo devem ter uma versão ou vigência. Assim, uma recomendação antiga pode ser reconstituída com os dados e critérios disponíveis à época [8–9].

| Registro | Campos principais |
| --- | --- |
| Ativo | ID, família, fabricante, modelo, firmware, rodovia, km, sentido, faixa, coordenadas verificadas, estado operacional, função, redundância, criticidade, justificativa e vigência. |
| Telemetria e testes | ID do evento e do ativo, instante de origem e de ingestão, sinal ou teste, valor, unidade, resultado, indicador de validade, origem e evidência. |
| Alarmes e ocorrências | ID, ativo, código, início, fim, causa quando confirmada, severidade, reconhecimento e vínculo ao episódio agrupado. |
| Inspeção e manutenção | ID do ativo, ordem de serviço (OS), componente, prazo, execução, causa, evidência e resultado pós-serviço. |
| Resultado e decisão | Janela, fontes e versões, componentes do índice, cobertura, classe, criticidade, previsão, regra acionada, prioridade, justificativa, responsável e OS. |

#### Registros simulados do PMV-008

Cada linha abaixo representa um registro individual. O recorte corresponde ao dia 6 da série, com fechamento em 18/11/2026 às 00h00 (UTC−3), após as 24 horas de 17/11. Os IDs permitem seguir um teste desde a leitura de campo até a ordem de serviço.

| Tipo e ID | Ativo | Instante ou vigência (UTC−3) | Campos e valores registrados |
| --- | --- | --- | --- |
| Cadastro · CAD-008 | PMV-008 | Vigente desde 01/11/2026 | Família PMV, BR-XXX, km 136,5, sentido crescente. Função: informar condições do trecho. K = 4, pois o painel vizinho cobre apenas parte do acesso. |
| Teste funcional · TST-017-42 | PMV-008 | 17/11/2026 10h12 | Autoteste local válido. Mensagem solicitada e exibida: OBRAS À FRENTE. Dos 1.000 pixels testados, 32 falharam (3,2%). Resultado: reprovado pelo limite experimental de 2%. |
| Alarme · ALM-017-02 | PMV-008 | 17/11/2026 10h12–10h35 | Código PIXELS_DEFEITUOSOS. Perda parcial, severidade moderada. Episódio EP-017-02, reconhecido às 10h15. Evidência: TST-017-42. Causa física em investigação. |
| Ordem de serviço · OS-008-11 | PMV-008 | Aberta em 03/11/2026, prazo 06/11/2026 00h00 | Inspeção dos módulos de LED. A OS permanece aberta no fechamento, com 12 dias completos de atraso. Em 17/11, ALM-017-02 foi vinculado à OS existente. O teste pós-serviço aguarda a execução. |
| Decisão · DEC-008-06 | PMV-008 | 18/11/2026 00h00 | H = 79,35, K = 4 e S = 16,52. Prioridade final P3 pelo diagnóstico de atenção. Recomendação: inspecionar os módulos na OS-008-11. |

O teste reprovado é um dos 28 entre os 100 testes válidos da janela. O alarme representa um dos dois episódios moderados usados em R. A ordem vencida determina o maior atraso do exemplo e produz M = 1 − 12/30 = 0,60. Os totais da janela estão na seção de exemplos calculados.

Uma consulta simples pode percorrer a lista de registros. Um dicionário permite localizar o ativo pelo ID. Para consultar uma série ordenada, uma busca binária localiza o início do intervalo e a leitura percorre os resultados seguintes. No banco, um índice por `(ativo_id, instante)` atende filtros por ativo e período. Se uma implantação precisar de consultas por raio, o cadastro poderá receber um índice espacial [10–12, 16].

O processamento percorre ativos e janelas, valida campos com regras condicionais, acumula as medidas e aplica funções de cálculo, classificação e ordenação. A chave da fonte evita contagem duplicada de eventos. Correções geram uma nova versão e provocam o recálculo da janela afetada. O histórico original fica disponível para auditoria.

### Opção C — Índice de saúde

Propõe-se calcular o índice `H` a cada janela de 24 horas, em uma escala de 0 a 100. Os cinco componentes variam de 0 a 1, com 1 indicando a melhor condição. A distribuição dos pesos vem do modelo exploratório sugerido pelo Deep Research [2]. Sua adoção em campo depende de calibração com históricos de falhas e de validação pela equipe.

**H = 100 × (0,30U + 0,25Q + 0,20C + 0,15R + 0,10M)**

| Componente | Cálculo a partir dos dados brutos | Justificativa do peso |
| --- | --- | --- |
| **U — Disponibilidade (30%)** | Tempo em que a função esteve disponível, inclusive degradada, dividido pelo tempo programado com estado confirmado. Apurar por transições e testes de serviço. | A entrega da função recebe o maior peso. |
| **Q — Qualidade funcional (25%)** | Testes aprovados divididos pelos testes programados com resultado válido. Cada oportunidade conta uma vez. | Mede perda de qualidade em ativos que ainda operam. |
| **C — Comunicação (20%)** | Ciclos com uma mensagem válida e no prazo divididos pelos ciclos programados em que a operação do coletor foi confirmada. | O enlace sustenta a visibilidade remota do ativo. |
| **R — Confiabilidade recente (15%)** | Calcular `B = leves + 2 × moderados + 4 × graves`. Aplicar `R = máx(0, 1 − B/20)`. | Penaliza recorrência e gravidade dos episódios de falha. |
| **M — Pendências de manutenção (10%)** | `M = máx(0, 1 − d/30)`, em que `d` é o maior atraso em dias completos entre tarefas aplicáveis, vencidas e abertas no fechamento. Com plano vigente e sem atraso, `d = 0`. | Pendências são evidência indireta e recebem o menor peso. |

Em `R`, um episódio leve indica desvio sem perda funcional, um moderado indica perda parcial e um grave indica perda total ou condição insegura confirmada. Agrupar eventos do mesmo ativo, código e causa que se sobreponham ou tenham intervalo de até cinco minutos. Usar também a origem quando a causa for desconhecida. Contar uma vez por janela, na maior severidade, e excluir os alarmes que apenas repetem uma falta de pacotes já refletida em `C`.

| Família | Critério experimental para aprovar um teste de Q |
| --- | --- |
| CFTV | Pelo menos 20 quadros/s e alvo de referência legível na região monitorada. |
| PMV | Mensagem exibida de acordo com a solicitada e até 2% de pixels defeituosos entre os testados. |
| SAT | Contagem disponível em todas as faixas previstas. Em cada faixa, erro absoluto de até dois veículos ou 10% da referência, o que for maior. |
| SCA | Temperatura entre −10 e 60 °C, umidade de 0 a 100%, chuva não negativa e diferença de temperatura de até 2 °C frente à referência. |
| Callbox | Chamada de teste completada em até 30 segundos, com áudio verificado nos dois sentidos. |

#### Dados ausentes

- **U e Q** exigem pelo menos 80% do tempo previsto com estado confirmado e 80% dos testes previstos avaliáveis, respectivamente. **C** exige confirmação do coletor em pelo menos 95% dos ciclos previstos. Uma mensagem ausente com coletor confirmado reduz `C`. Em um intervalo sem observabilidade do coletor, a entrega é desconhecida.
- **R** exige histórico verificável no período. **M** exige um plano vigente com datas confiáveis. Denominador nulo, falta de fonte ou conflito sem resolução tornam o indicador ausente. Um resultado válido pode ser zero.
- Com os cinco componentes válidos, publicar **H completo**. Se faltar apenas `R` ou `M`, e `U`, `Q` e `C` estiverem válidos, publicar **H provisório** quando a soma dos pesos válidos `W` for pelo menos 0,85. Calcular `100 × soma(peso × componente válido) ÷ W` e informar cobertura e motivo. Nos demais casos, exibir **dados insuficientes**.
- Usar somente H completo para classificação numérica, pontuação e regressão. Evidências diretas de falha ainda podem gerar diagnóstico e prioridade. Se `M` faltar para o PMV-008, por exemplo, `H provisório = (79,35 − 6,00) ÷ 0,90 = 81,50`, com cobertura de 90% e sem classe numérica.

#### Exemplos calculados

Os três ativos são fictícios e partem dos componentes publicados no relatório [2]. Os valores brutos abaixo foram construídos para reproduzir essas proporções. O plano simulado de comunicação prevê um ciclo a cada 12 segundos e admite até 12 segundos para a entrega a partir do início do ciclo. Registros locais sustentam a medição de `U` quando a entrega remota falha.

| Ativo e local fictício | U (segundos) | Q (testes) | C (ciclos) | Episódios de R | M (dias de atraso) |
| --- | ---: | ---: | ---: | --- | ---: |
| CFTV-017 · BR-XXX km 121,2 | 85.536 / 86.400 | 95 / 100 | 7.056 / 7.200 | 1 grave, `B = 4` | 3 |
| PMV-008 · BR-XXX km 136,5 | 82.080 / 86.400 | 72 / 100 | 6.696 / 7.200 | 5 leves e 2 moderados, `B = 9` | 12 |
| SAT-031 · BR-XXX km 148,0 | 51.840 / 86.400 | 40 / 100 | 3.600 / 7.200 | 8 leves e 4 moderados, `B = 16` | 21 |

| Ativo | U · Q · C · R · M | Parcelas ponderadas em pontos | H exato |
| --- | --- | --- | ---: |
| CFTV-017 | 0,99 · 0,95 · 0,98 · 0,80 · 0,90 | 29,70 + 23,75 + 19,60 + 12,00 + 9,00 | **94,05** |
| PMV-008 | 0,95 · 0,72 · 0,93 · 0,55 · 0,60 | 28,50 + 18,00 + 18,60 + 8,25 + 6,00 | **79,35** |
| SAT-031 | 0,60 · 0,40 · 0,50 · 0,20 · 0,30 | 18,00 + 10,00 + 10,00 + 3,00 + 3,00 | **44,00** |

Classificação e prioridade usam os valores antes do arredondamento. Transferir cinco pontos percentuais de `U` para `Q` leva os índices a 93,85, 78,20 e 43,00, mantendo as classes deste conjunto. A validação deve incluir casos próximos dos limites e medir a correlação entre indicadores que respondem à mesma falha.

## 3 Arquitetura e inteligência de decisão

### Opção C — Arquitetura do CMA

![Fluxo do CMA dos ativos à aquisição, validação, histórico e cadastro, diagnóstico, prioridade e atendimento. O resultado da ordem de serviço retorna ao histórico.](imagens/arquitetura-cma.png)

1. **Aquisição e integração.** Receber medições, alarmes e testes por arquivos, gateways, APIs ou interfaces como SNMP e NTCIP, conforme suporte do equipamento e autorização operacional [5].
2. **Validação e histórico.** Preservar dados brutos, identificar duplicidades, verificar origem, horário e unidades e associar os registros ao cadastro vigente.
3. **Diagnóstico e previsão.** Calcular os indicadores por janela, avaliar evidências diretas de falha e projetar a tendência quando houver série suficiente.
4. **Priorização e atendimento.** Recomendar uma ação ao CCO. Registrar o aceite ou ajuste da recomendação, o motivo e os resultados da OS para futura calibração. Evidências atuais de falha relevante podem seguir para verificação antes do fechamento diário [8–9].

### Opção A — Diagnóstico, criticidade e prioridade

| Classe de condição | Índice H completo |
| --- | --- |
| Normal | `80 ≤ H ≤ 100` |
| Atenção | `50 ≤ H < 80` |
| Crítica | `0 ≤ H < 50` |

Uma perda funcional total ou condição insegura confirmada e ativa gera diagnóstico crítico. Perda parcial ativa ou previsão qualificada de cruzamento crítico eleva o diagnóstico pelo menos até atenção. Sem H completo, a ficha mantém a classe numérica indeterminada e registra o diagnóstico direto quando existe evidência.

**Criticidade (K)** mede a consequência da perda da função no trecho. Atribuir a maior nota aplicável e registrar exposição, alternativas testadas e tempo para substituição.

| K | Critério |
| ---: | --- |
| 5 | Função essencial à segurança ou à resposta a incidentes, sem substituto eficaz em tempo útil. |
| 4 | Função relevante à segurança ou à continuidade, com alternativa parcial ou demorada. |
| 3 | Impacto operacional significativo e localizado, com alternativa disponível na janela de resposta. |
| 2 | Impacto limitado, com substituição rápida e preservação das funções essenciais. |
| 1 | Impacto marginal, com redundância eficaz. |

**Pontuação-base S = (100 − H) × (K ÷ 5).** A pontuação, de 0 a 100, é uma regra comparativa de atendimento. Ela representa a combinação de condição e consequência sob os critérios escolhidos.

| Faixa de S | Prioridade-base e ação |
| --- | --- |
| `S < 20` | P4 · Monitorar |
| `20 ≤ S < 40` | P3 · Inspecionar |
| `40 ≤ S < 60` | P2 · Programar manutenção |
| `S ≥ 60` | P1 · Priorizar atendimento |

Adotar a prioridade mais urgente entre a faixa de `S` e as regras seguintes. Na falta de `H` completo ou `K`, suspender `S` e aplicar as regras possíveis com a evidência disponível.

- **P1** se houver função de emergência confirmadamente inoperante, mensagem insegura confirmada ou perda funcional total ativa com `K ≥ 4`.
- **P2** no mínimo para diagnóstico crítico ou previsão qualificada de cruzamento crítico em ativo com `K ≥ 4`. Para diagnóstico crítico, o piso de P2 independe de `K`.
- **P3** no mínimo para diagnóstico de atenção ou lacuna de dados em ativo com `K ≥ 4`. Com lacuna, verificar o ativo e a cadeia de coleta. Se `K` for desconhecida, abrir verificação de cadastro e aplicar as exceções independentes de `K`.
- Ordenar a fila por prioridade final, `K` decrescente, `S` decrescente, ocorrência mais antiga e ID. Valores desconhecidos ficam no fim do critério correspondente.

| Ativo simulado | Condição | K | S | Decisão sugerida |
| --- | --- | ---: | ---: | --- |
| CFTV-017 | Normal | 4 | 4,76 | **P4.** Monitorar após a recuperação confirmada do vídeo. |
| PMV-008 | Atenção | 4 | 16,52 | **P3.** Inspecionar pixels e retorno de exibição pelo piso de atenção. |
| SAT-031 | Crítica | 5 | 56,00 | **P2.** Programar teste e correção do sensor da faixa. A perda é parcial e não há fonte substituta a tempo. |

### Opção B — Regressão linear simples

No ensaio, `t` é o dia e `H` é o índice diário completo do PMV-008. O dia 6 coincide com o caso calculado acima. Os demais valores de H foram simulados para o exercício. Ajustou-se uma reta por mínimos quadrados nos dias 1 a 8 e reservaram-se os dias 9 a 11 para testar previsões feitas a partir do fim do dia 8 [13–14].

| Dia | H simulado | Previsão fora da amostra | Erro observado − previsto |
| ---: | ---: | ---: | ---: |
| 1 | 98,40 | — | — |
| 2 | 93,80 | — | — |
| 3 | 90,90 | — | — |
| 4 | 85,30 | — | — |
| 5 | 82,70 | — | — |
| 6 | 79,35 | — | — |
| 7 | 73,80 | — | — |
| 8 | 69,90 | — | — |
| 9 | 67,10 | 66,23 | +0,87 |
| 10 | 61,80 | 62,22 | −0,42 |
| 11 | 57,60 | 58,21 | −0,61 |

O ajuste inicial foi `Ĥ = 102,3089 − 4,0089t`. Nos três dias de teste, a regressão obteve **MAE de 0,63** e **RMSE de 0,66** pontos. A referência por persistência, que manteve o valor do dia 8, obteve **MAE de 7,73** e **RMSE de 8,66**. O MAE é a média dos erros absolutos e o RMSE é a raiz da média dos erros quadráticos. A comparação descreve o comportamento deste exemplo simulado.

Após o teste, o reajuste nos dias 1 a 11 resultou em `Ĥ = 102,4100 − 4,0282t`. São projetados 54,07, 50,04 e 46,02 pontos nos dias 12, 13 e 14. O primeiro dia projetado abaixo de 50 é o **dia 14**.

![Evolução simulada do PMV-008. Após ajuste e teste cronológico, a projeção chega a 46,02 pontos no dia 14, abaixo do limite de 50.](imagens/previsao-pmv-008.png)

Para emitir um alerta no protótipo, propõem-se oito dias ou mais de ajuste e três dias consecutivos de teste, com H completo, versão de cálculo estável e ausência de intervenção que altere o regime. A inclinação deve ser inferior a −1 ponto por dia, o MAE do teste deve ser menor que o da persistência e a projeção deve cair abaixo de 50 em até três dias. Nesse cenário e com `K = 4`, o alerta promove o PMV-008 para **P2**, com inspeção para confirmar a causa e programação antes do dia projetado. A regra sinaliza o cruzamento de uma faixa experimental de condição. A validação operacional requer séries reais, testes com origem móvel, análise de resíduos e medição de falsos alertas, falhas sem aviso e antecedência útil [13–14].

### Painel operacional

![Esboço do painel no dia 6. A fila mostra SAT-031 em P2, PMV-008 em P3 e CFTV-017 em P4. A ficha do PMV selecionado relaciona a leitura de pixels, o alarme e a ordem de serviço.](imagens/painel-operacional.png)

No fechamento do dia 6, o operador seleciona o PMV-008 na fila para identificar o motivo da inspeção e consultar a OS existente antes de abrir outra. O alerta preditivo de P2, apresentado na seção anterior, só fica disponível após a validação do dia 11.

| Visualização | Decisão que apoia |
| --- | --- |
| Resumo de ativos por condição e de lacunas de coleta | Distinguir ocorrências operacionais das verificações de qualidade dos dados. |
| Fila de ativos por prioridade, com filtros por rodovia, sentido, tipo e condição | Identificar os casos que exigem atendimento ou verificação e entender a justificativa. |
| Série histórica de H e seus componentes | Comparar períodos, marcar inspeções e distinguir valores observados, projeções e lacunas. |
| Comparação de H dentro da mesma família | Encontrar ativos em pior condição e conferir a cobertura antes da comparação. |
| Mapa por coordenada verificada, com alternativa de consulta por rodovia, km e sentido | Localizar o ativo e entender o impacto da ocorrência no trecho. |
| Ficha de ativo e trilha da decisão | Conferir última leitura, evidências, criticidade, regra e versão, recomendação, aceite e resultado da OS. |

### Análise computacional e inteligência artificial

A análise computacional organiza eventos, aplica regras de qualidade, calcula os indicadores, estima a tendência por regressão e monta a fila. Essa sequência pode ser revisada com os mesmos dados e versões de parâmetros. O protótipo usa regras explícitas e regressão linear como referência, com aprovação final do CCO ou da manutenção.

A IA pode apoiar a pesquisa e a revisão, sob conferência das fontes e das decisões da equipe. Em uma etapa posterior, modelos treinados com históricos suficientes podem sugerir padrões anômalos ou ajudar a resumir registros para inspeção. Essas sugestões precisam apontar as evidências e ser avaliadas quanto a falsos alertas. A decisão de intervenção continua com o responsável operacional.

## Plano da Sprint 2

A Sprint 2 propõe um protótipo local com dados simulados. **Python** concentra a importação, as regras e o ajuste linear. **SQLite** guarda cadastro e histórico sem exigir um servidor separado. **Streamlit** apresenta as consultas, o gráfico e o mapa em um painel acessível ao navegador. A escolha reduz o trabalho de infraestrutura e permite validar cálculo e rastreabilidade antes de conectar sistemas reais [15–17].

| Ordem | Funcionalidade | Tecnologia proposta | Resultado verificável |
| ---: | --- | --- | --- |
| 1 | Definir esquema, janelas e arquivos de exemplo | CSV e SQLite, com chave por ativo e índice por ativo e instante | Cadastrar os três ativos simulados e consultar suas ocorrências por período. |
| 2 | Importar e validar registros | Python com `csv` e `sqlite3` | Reimportar os mesmos eventos sem duplicá-los. Registrar origem, horários, campos inválidos e lacunas. |
| 3 | Calcular H e aplicar as regras de condição e prioridade | Python com `decimal` e testes com `unittest` | Reproduzir 94,05, 79,35 e 44,00. Conferir o caso de dados ausentes, os limites de classe e as exceções P1–P3. |
| 4 | Definir o teste cronológico e o alerta de tendência | Python com `statistics.linear_regression` e métricas de erro calculadas sobre o conjunto de teste | Reproduzir o teste do PMV-008 e registrar a projeção do dia 14. |
| 5 | Montar o painel e testar o fluxo completo | Streamlit, Altair para tendências e `st.map` para as posições simuladas válidas | Filtrar a fila e abrir cada ativo. Rastrear a classificação até a medição, a versão da regra e a manutenção. |

A sequência começa pelas entradas porque os resultados do índice, da previsão e do painel dependem dos mesmos registros. Para a revisão da Sprint 2, verificar também uma falha crítica com índice alto, um ativo sem comunicação com coletor funcional e uma janela sem observabilidade do coletor. Antes de adotar critérios de campo, confirmar os sinais disponíveis, a criticidade por trecho e a adequação dos limites em históricos de falha e intervenções.

## Referências

1. **Motiva.** *Challenge Motiva 2026.2: enunciado e orientações de entrega da Sprint 1 do Centro Inteligente de Monitoramento de Ativos Rodoviários.* Material acadêmico da Sprint, 2026.
2. **OpenAI.** *Centro Inteligente de Monitoramento de Ativos Rodoviários: base de pesquisa para a Sprint 1 do Challenge 2026.2 Motiva.* Relatório Deep Research de apoio, 30 nov. 2026. [Cópia com ajustes de linguagem](docs/deep-research-editado.txt) e [nota de rastreabilidade com os pesos e os exemplos recalculados](docs/base-pesquisa-indice.md).
3. **ANTT.** *Manual de Fiscalização.* 2. ed., 2025, seção 4.8.2. [Página oficial do manual](https://www.gov.br/antt/pt-br/assuntos/rodovias/normativos-de-rodovias/manuais/manual-de-fiscalizacao).
4. **ANTT.** *Programa de Exploração Rodoviária da BR-101/ES/BA.* Edital de Concessão n.º 001/2011. Revisão aprovada pela Deliberação ANTT n.º 342/2018. [Documento oficial, seção sobre telefones de emergência](https://portal.antt.gov.br/documents/359170/2393332/Anexos%2Bdo%2Bcontrato%2B-%2BPER%2Batualizado.pdf/8a25acf8-cfdd-4304-397e-f0c625687cf3?t=1613694725760).
5. **NTCIP.** *Documents.* Padrões de interface 1203, 1204, 1205 e 1209. [Catálogo oficial](https://www.ntcip.org/document-numbers-and-status/).
6. **U.S. Department of Energy.** *Operations & Maintenance Best Practices: A Guide to Achieving Operational Efficiency.* Release 3.0, 2010, cap. 5. [Publicação oficial](https://www.energy.gov/sites/default/files/2020/04/f74/omguide_complete_w-eo-disclaimer.pdf).
7. **ISO.** *ISO 17359:2018. Condition monitoring and diagnostics of machines — General guidelines.* 3. ed. [Catálogo ISO](https://www.iso.org/standard/71194.html).
8. **ISO.** *ISO 55001:2024. Asset management — Asset management system — Requirements.* 2. ed. [Catálogo ISO](https://www.iso.org/standard/83054.html).
9. **ISO.** *ISO 55013:2024. Asset management — Guidance on the management of data assets.* [Catálogo ISO](https://www.iso.org/standard/82455.html).
10. **Morin, Pat.** *Open Data Structures: An Introduction.* Athabasca University Press, 2013. [Edição aberta](https://opendatastructures.org/).
11. **PostgreSQL Global Development Group.** *PostgreSQL Documentation*, cap. 11. [Índices e consultas](https://www.postgresql.org/docs/current/indexes.html).
12. **PostGIS Project.** *Introduction to PostGIS*, seção 15. [Índices espaciais](https://postgis.net/workshops/postgis-intro/indexing.html).
13. **NIST/SEMATECH.** *e-Handbook of Statistical Methods*, seção 4.1.4.1. [Linear Least Squares Regression](https://www.itl.nist.gov/div898/handbook/pmd/section1/pmd141.htm).
14. **Hyndman, Rob J.; Athanasopoulos, George.** *Forecasting: Principles and Practice.* 3. ed. OTexts, 2021, cap. 5. [Edição online](https://otexts.com/fpp3/toolbox.html).
15. **Python Software Foundation.** *Python Standard Library.* [SQLite com `sqlite3`](https://docs.python.org/3/library/sqlite3.html) e [regressão linear com `statistics`](https://docs.python.org/3/library/statistics.html#statistics.linear_regression).
16. **SQLite.** *Query Planning.* [Documentação sobre índices](https://sqlite.org/queryplanner.html).
17. **Streamlit.** *API Reference.* [Gráficos Altair](https://docs.streamlit.io/develop/api-reference/charts/st.altair_chart) e [mapa](https://docs.streamlit.io/develop/api-reference/charts/st.map).
18. **Motiva AutoBAn.** *Serviços Motiva*, seção Monitoramento 24h. [Descrição oficial da atuação do CCO e das viaturas](https://rodovias.motiva.com.br/autoban/servicos/servicos-motiva/).

Fontes públicas consultadas em 30 nov. 2026.
