# Avaliação comparativa de LLMs na evolução incremental de arquiteturas C4

Pesquisa de IA Aplicada à Engenharia de Software (UFPel) com **DeepSeek**, **Manus 2.0 Lite** e **Qwen 3.7 Plus**. Cada trajetória começa em `E0` e evolui em seis incrementos (`E1` a `E6`), produzindo diagramas PlantUML nos níveis C4 de Contexto (`C1`), Contêineres (`C2`) e Componentes (`C3`).

## Coleta Principal (Método Estruturado `C1 → C2 → C3` + Concisão C4)

Aplicação dos prompts revisados em dois novos cenários isomorfos ao piloto, com entrega encadeada em três turnos por etapa (`C1 → C2 → C3`) e regras explícitas de leitura rápida e escopo:

| Cenário | Sistema | Prompts (21 turnos) | Pasta das saídas | Critérios de avaliação |
| --- | --- | --- | --- | --- |
| **1** | Gestão de Ordens de Serviço em Campo | [`prompts/cenario-1/`](prompts/cenario-1/) | [`llm/cenario-1/`](llm/cenario-1/) | [`avaliacao/cenario-1.md`](avaliacao/cenario-1.md) |
| **2** | Gestão de Centro de Distribuição | [`prompts/cenario-2/`](prompts/cenario-2/) | [`llm/cenario-2/`](llm/cenario-2/) | [`avaliacao/cenario-2.md`](avaliacao/cenario-2.md) |

- **Resultados finais consolidados em `E6` (`F1`, matrizes e rastreamento):** [`avaliacao/resultados.md`](avaliacao/resultados.md)
- **Metodologia de avaliação, pesos e cálculo do `F1`:** [`avaliacao/metodologia-avaliacao.pdf`](avaliacao/metodologia-avaliacao.pdf)
- **Guia de envio dos prompts:** [`prompts/README.md`](prompts/README.md)
- Cada pasta `llm/<cenario>/<modelo>/` contém `configuracao.json` (versão, modo, link do chat e desativação de memória), `saidas/E0..E6/` (`C1.txt`, `C2.txt` e `C3.txt` literais) e `estruturacao/` (`.puml` finais de `E6` e visor interativo `diagrama-final.html`).

### Resumo do Ranking Global (`E6` · Cenários 1 + 2)

| Pos. | Modelo | F1 (Cenário 1) | F1 (Cenário 2) | VP | FP | FN | F1 Global |
| :---: | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1º** | **Manus 2.0 Lite** | `0,909` | `1,000` | 11 | 0 | 1 | **`0,957`** |
| **2º** | **DeepSeek** | `0,800` | `0,364` | 6 | 3 | 6 | **`0,571`** |
| **2º** | **Qwen 3.7 Plus** | `0,444` | `0,667` | 6 | 3 | 6 | **`0,571`** |

## Estudo Piloto (Base Exploratória — 3 Modelos)

Os artefatos da primeira rodada exploratória (prompts monolíticos, saídas literais e relatórios dos três modelos selecionados) estão preservados em [`piloto/`](piloto/) como base metodológica que motivou a reestruturação dos prompts e do encadeamento:

| Piloto | Cenário | Prompts | Artefatos dos 3 modelos |
| --- | --- | --- | --- |
| A | Gestão de Entregas | [`piloto/prompts/exemplo-a/`](piloto/prompts/exemplo-a/) | [`piloto/llm/exemplo-a/`](piloto/llm/exemplo-a/) |
| B | Gestão de Estoque Industrial | [`piloto/prompts/exemplo-b/`](piloto/prompts/exemplo-b/) | [`piloto/llm/exemplo-b/`](piloto/llm/exemplo-b/) |

Relatórios consolidados do piloto: [`piloto/relatorios/`](piloto/relatorios/).
