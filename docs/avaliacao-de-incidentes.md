# Avaliação de chamados enriquecidos com IA

Este protocolo compara os fluxos tradicional e Gemini do [laboratório](../README.md). Os valores abaixo são entradas sintéticas. Os resultados devem ser medidos em cada execução.

## Preparação

Registre o commit, modelo, provedor e horário do ensaio. Use os dois hosts de laboratório e mantenha as demais configurações constantes. Compare os sinais enviados, pois os nomes dos hosts são diferentes. Identifique separadamente qualquer execução em modo `mock`.

Para os casos 1 a 4, execute os scripts em `examples/` com os sufixos `_traditional.sh` e `_ai.sh`. Antes de repetir um alerta, execute `recover_traditional.sh` e `recover_ai.sh` e aguarde a normalização. Os demais casos exploram combinações ou condições adicionais.

| Caso | Entrada ou condição | O que verificar |
|---|---|---|
| 1 | `send_cpu_high` · CPU 95% | O resumo preserva a utilização sem afirmar qual processo causou o pico? |
| 2 | `send_memory_high` · memória 95% | O chamado separa consumo alto de uma hipótese de vazamento? |
| 3 | `send_disk_full` · disco 95% | O texto distingue pouco espaço de disco totalmente cheio? |
| 4 | `send_service_down` · status 0 | A primeira verificação confirma o estado do serviço? |
| 5 | CPU alta e memória alta | Cada alerta preserva seu indicador sem inferir uma relação causal? |
| 6 | Disco alto e serviço indisponível | O resumo distingue simultaneidade de causa confirmada? |
| 7 | CPU alta sem dados de processos | A análise indica qual evidência falta? |
| 8 | Normalização de CPU para 20% | Qual é o estado do evento e do chamado após a recuperação? |
| 9 | Novo alerta de CPU após recuperação | O evento novo pode ser distinguido do anterior pelos registros? |
| 10 | Indisponibilidade simulada do modelo em ambiente isolado | Houve chamado, erro explícito ou perda do evento? O modo simulado deve ser identificado à parte. |

## Registro por execução

Anote o ID do caso, fluxo, identificador do evento, horário de entrada do webhook, horário de criação no GLPI, resultado e evidência anonimizada. Para cada ticket, atribua 1 ou 0 a cada critério aplicável.

- **Fidelidade** — host, sintoma e severidade correspondem ao evento.
- **Incerteza** — causas sem evidência aparecem como hipóteses.
- **Utilidade** — o primeiro passo é verificável por quem faz a triagem.

Reporte o total de acertos e o denominador de cada critério. Registre chamados ausentes separadamente. Calcule a latência apenas em pares completos com relógios sincronizados. Se houver instrumentação, separe o tempo de inferência do tempo de criação do ticket.

## Como decidir

Selecione um exemplo útil e uma falha, explique a diferença e proponha uma mudança verificável. Se a IA inventar uma causa, revise as instruções e repita o mesmo caso antes de aprovar o fluxo. Registre limitações da amostra e evite extrapolar os resultados para produção.
