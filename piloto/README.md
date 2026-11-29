# Estudo Piloto (Rodada Exploratória — 3 Modelos)

Esta pasta preserva integralmente os artefatos da primeira rodada exploratória para os três modelos selecionados (**DeepSeek**, **Manus** e **Qwen**):

- [`prompts/`](prompts/): prompts monolíticos originais dos cenários do piloto (`exemplo-a` — Gestão de Entregas; `exemplo-b` — Gestão de Estoque Industrial).
- [`llm/`](llm/): respostas literais (`E0` a `E6`), configurações e diagramas HTML/SVG gerados no piloto.
- [`relatorios/`](relatorios/): metodologia descritiva, resultados consolidados (`F1`, `VP/FP/FN/VN`), PDFs e imagens de evidência dos três modelos.

## Papel do piloto na pesquisa

Os resultados desta pasta **não entram na pontuação da coleta principal**. Eles fundamentam empiricamente as duas reestruturações aplicadas na nova coleta (em `prompts/` e `llm/` na raiz):

1. **Concisão e leitura rápida C4** (baseada em `c4model.com/diagrams/notation`): corrigir a hipertrofia textual observada nas saídas monolíticas do piloto (ex.: C3 do Qwen com >15 mil caracteres visíveis).
2. **Geração encadeada `C1 → C2 → C3` em turnos separados** (adaptada de Szczepanik & Chudziak, 2025, Seção 3.2): corrigir contradições de fronteira entre C1 e C2 (ex.: Manus em E5 nos exemplos A e B) e vazamento de múltiplos contêineres no C3 (ex.: Manus e DeepSeek no Exemplo B).

