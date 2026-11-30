# Origem da fórmula e dos pesos do índice de saúde

O relatório *Centro Inteligente de Monitoramento de Ativos Rodoviários: base de pesquisa para a Sprint 1 do Challenge 2026.2 Motiva*, gerado pelo Deep Research da OpenAI em 30 de novembro de 2026, sugeriu uma fórmula inicial de índice de saúde e apresentou três casos ilustrativos. Esta nota registra os elementos daquele modelo utilizados na entrega. Consulte a [cópia da pesquisa com ajustes de linguagem](deep-research-editado.txt) e as [definições operacionais da Sprint 1](../README.md#opção-c--índice-de-saúde).

## Proposta exploratória

**H = 100 × (0,30U + 0,25Q + 0,20C + 0,15R + 0,10M)**

| Componente | Peso |
| --- | ---: |
| U · Disponibilidade | 30% |
| Q · Qualidade funcional | 25% |
| C · Comunicação | 20% |
| R · Confiabilidade recente | 15% |
| M · Pendências de manutenção | 10% |

| Ativo simulado | U | Q | C | R | M | H recalculado |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| CFTV-017 | 0,99 | 0,95 | 0,98 | 0,80 | 0,90 | 94,05 |
| PMV-008 | 0,95 | 0,72 | 0,93 | 0,55 | 0,60 | 79,35 |
| SAT-031 | 0,60 | 0,40 | 0,50 | 0,20 | 0,30 | 44,00 |

## Uso no trabalho

O Deep Research apoiou a pesquisa inicial e sugeriu os percentuais. A justificativa técnica no README explica a hierarquia proposta, com maior peso para a disponibilidade e a qualidade da função. Os percentuais são escolhas experimentais. A ISO 17359 e o guia do Departamento de Energia dos Estados Unidos dão contexto ao monitoramento por condição. A ISO 55001 e a ISO 55013 dão contexto ao uso de dados na gestão de ativos. As referências públicas estão no [README](../README.md#referências).

A entrega detalha os cálculos a partir dos registros, testa uma redistribuição de pesos e demonstra previsão com dados simulados. A aplicação operacional depende de dados representativos, calibração e validação dos critérios.
