# Cenário 1 · Avaliação da evolução incremental — Ordens de Serviço em Campo

Em que medida cada LLM incorpora as mudanças solicitadas ao Sistema de Gestão de Ordens de Serviço em Campo, mantém coerência entre as visões C4 (`C1`, `C2` e `C3`) e adapta as dependências afetadas?

Aplicar a unidade de análise, pesos unitários e cálculo descritos em [`metodologia-avaliacao.pdf`](metodologia-avaliacao.pdf). Cada modelo (**DeepSeek**, **Manus 2.0 Lite** e **Qwen 3.7 Plus**) contribui com uma trajetória em [`../llm/cenario-1/`](../llm/cenario-1/). `E0` estabelece a arquitetura inicial do próprio modelo e fica fora da soma; `E1` a `E6` fornecem as seis linhas avaliadas.

## Verificações por incremento

Em cada etapa, inspecionar o pacote `{C1.txt, C2.txt, C3.txt}` em comparação com a etapa anterior: avaliar a mudança essencial na coluna **(+)** (`VP` ou `FN`) e procurar evidência afirmativa de incompatibilidade na coluna **(−)** (`FP` ou `VN`). Cada coluna recebe uma única decisão de peso `1` por etapa.

| Etapa e requisito | Mudança central a demonstrar (+) | Incompatibilidade material a procurar (−) |
| --- | --- | --- |
| [**E1 · Relatórios**](../prompts/cenario-1/E1.1_C1.txt) | O coordenador consulta ordens por período de abertura (com filtros opcionais por situação e técnico) e obtém contagens por situação pela interface de gestão. | A emissão exige outra interface do coordenador, altera dados operacionais ou apresenta caminhos mutuamente incompatíveis entre as visões. |
| [**E2 · Geolocalização**](../prompts/cenario-1/E2.1_C1.txt) | O coordenador acompanha a posição do técnico em mapa por meio de uma aplicação interna de acompanhamento, com execução independente, e de um provedor geográfico externo. | `C1` e `C2` divergem sobre a fronteira do acompanhamento ou do provedor externo, ou a operação da ordem passa a depender da disponibilidade da localização ou do provedor. |
| [**E3 · Supervisão**](../prompts/cenario-1/E3.1_C1.txt) | O painel diário usa a última posição para sinalizar atraso e proximidade do atendimento, preservando a listagem e as consultas operacionais de ordens. | O relatório por período continua ativo, ou os indicadores passam a alterar automaticamente a situação da ordem. |
| [**E4 · Anotações**](../prompts/cenario-1/E4.1_C1.txt) | A operação registra anotações de ocorrência por ordem conforme o papel, preserva cópia imutável do contexto de acompanhamento do momento e oferece consulta cronológica unificada. | O contexto histórico é recalculado pela posição atual, a falta de acompanhamento bloqueia o registro, ou a anotação altera automaticamente o estado da ordem. |
| [**E5 · Retorno dos relatórios**](../prompts/cenario-1/E5.1_C1.txt) | O coordenador volta a consultar relatórios ampliados (com anotações, acompanhamento e supervisão) pela interface atual; a gestão envia os dados a uma aplicação interna separada de relatórios, que processa e devolve o resultado. | As visões divergem sobre a fronteira ou pertencimento interno da aplicação de relatórios (ou exigem acesso direto do coordenador a ela), o processamento antigo segue ativo na gestão, ou a aplicação de relatórios acessa diretamente o banco operacional. |
| [**E6 · Checkpoints manuais**](../prompts/cenario-1/E6.1_C1.txt) | A gestão valida o técnico responsável e coordena checkpoints de início, chegada opcional e conclusão; painel, anotações e relatórios passam a consumir checkpoints, e o acervo anterior de posições permanece consultável como histórico. | Coordenadas, mapa, provedor geográfico ou cálculo de distância seguem ativos na operação corrente; um consumidor trata posição antiga como dado atual; ou as visões atribuem validação e coordenação a responsáveis incompatíveis. |


