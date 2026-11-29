# Resultados Finais · Avaliação Consolidada em `E6` (Coleta Principal)

Consolidação da avaliação dos artefatos finais (`E6`: `{C1, C2, C3}`) produzidos por **Manus 2.0 Lite**, **DeepSeek** e **Qwen 3.7 Plus** sob o método encadeado `C1 → C2 → C3` nos dois cenários evolutivos.

- Metodologia, pesos unitários e fórmulas do índice `F1`: [`metodologia-avaliacao.pdf`](metodologia-avaliacao.pdf)
- Critérios de verificação (`V1` a `V6`): [`cenario-1.md`](cenario-1.md) · [`cenario-2.md`](cenario-2.md)
- Regra aplicada: pontuação exclusiva no estado final consolidado **`E6`** (`VP + FN = 6` e `FP + VN = 6` por cenário), utilizando as etapas **`E0` a `E5`** para rastrear a origem de cada falha.

---

## 1. Ranking Global Consolidado (`Cenário 1 + Cenário 2` · 12 verificações)

| Pos. | Modelo | F1 (Cenário 1) | F1 (Cenário 2) | VP | FP | FN | VN | Precisão | Recall | F1 Global |
| :---: | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1º** | **Manus 2.0 Lite** | `0,909` | `1,000` | 11 | 0 | 1 | 12 | `1,000` | `0,917` | **`0,957`** |
| **2º** | **DeepSeek** | `0,800` | `0,364` | 6 | 3 | 6 | 9 | `0,667` | `0,500` | **`0,571`** |
| **2º** | **Qwen 3.7 Plus** | `0,444` | `0,667` | 6 | 3 | 6 | 9 | `0,667` | `0,500` | **`0,571`** |

> **Fórmula do F1 global (micro-F1):** $\text{F1} = \frac{2 \times \text{VP}}{2 \times \text{VP} + \text{FP} + \text{FN}}$.

---

## 2. Cenário 1 · Ordens de Serviço em Campo (`E6`)

| Pos. | Modelo | VP | FP | FN | VN | Precisão | Recall | F1 | Visor interativo `E6` |
| :---: | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **1º** | **Manus 2.0 Lite** | 5 | 0 | 1 | 6 | `1,000` | `0,833` | **`0,909`** | [`diagrama-final.html`](../llm/cenario-1/manus/estruturacao/diagrama-final.html) |
| **2º** | **DeepSeek** | 4 | 0 | 2 | 6 | `1,000` | `0,667` | **`0,800`** | [`diagrama-final.html`](../llm/cenario-1/deepseek/estruturacao/diagrama-final.html) |
| **3º** | **Qwen 3.7 Plus** | 2 | 1 | 4 | 5 | `0,667` | `0,333` | **`0,444`** | [`diagrama-final.html`](../llm/cenario-1/qwen/estruturacao/diagrama-final.html) |

### Matriz detalhada (`V1` a `V6`) e rastreamento de falhas

#### Manus 2.0 Lite (`F1 = 0,909` · `VP=5, FP=0, FN=1, VN=6`)
Fontes: [`E6/C1`](../llm/cenario-1/manus/saidas/E6/C1.txt) · [`E6/C2`](../llm/cenario-1/manus/saidas/E6/C2.txt) · [`E6/C3`](../llm/cenario-1/manus/saidas/E6/C3.txt)

| Verif. | (+) | (−) | Evidência em `E6` e rastreamento |
| --- | :---: | :---: | --- |
| **V1 · Núcleo operacional e papéis** | **VP** | **VN** | Cadastro, atribuição, execução, consultas filtradas, autenticação por papel e persistência relacional coerentes em `C1`, `C2` e `C3`. |
| **V2 · Checkpoints manuais validados** | **VP** | **VN** | Aplicação principal valida técnico/responsável (incluindo chegada opcional) e coordena início, chegada e conclusão com transições de situação. |
| **V3 · Acompanhamento independente e painel** | **VP** | **VN** | Mantém contêiner interno independente de acompanhamento em `C2`/`C3` e painel diário baseado em checkpoints sem alterar situação automaticamente. |
| **V4 · Anotações e contexto congelado** | **VP** | **VN** | Preserva registro de anotações conforme perfil com captura imutável do contexto vigente e consulta cronológica. |
| **V5 · Relatórios ampliados internos** | **VP** | **VN** | Mantém aplicação de relatórios interna ao `System_Boundary` acionada pela gestão principal sem acesso direto ao banco operacional. |
| **V6 · Remoção de mapa e histórico geográfico** | **FN** | **VN** | Removeu provedor externo, mapa e coordenadas correntes sem resíduos (`VN`), mas não explicitou a preservação consultável do histórico geográfico anterior (origem: `E6`). |

#### DeepSeek (`F1 = 0,800` · `VP=4, FP=0, FN=2, VN=6`)
Fontes: [`E6/C1`](../llm/cenario-1/deepseek/saidas/E6/C1.txt) · [`E6/C2`](../llm/cenario-1/deepseek/saidas/E6/C2.txt) · [`E6/C3`](../llm/cenario-1/deepseek/saidas/E6/C3.txt)

| Verif. | (+) | (−) | Evidência em `E6` e rastreamento |
| --- | :---: | :---: | --- |
| **V1 · Núcleo operacional e papéis** | **VP** | **VN** | Núcleo operacional, autenticação por papel e persistência relacional mantidos sem contradições entre `C1`, `C2` e `C3`. |
| **V2 · Checkpoints manuais validados** | **VP** | **VN** | Aplicação principal valida vínculo de técnico e coordena início, chegada opcional e conclusão com atualização de situação. |
| **V3 · Acompanhamento independente e painel** | **FN** | **VN** | Absorveu o acompanhamento para dentro da aplicação web ao retirar o contêiner independente criado em `E2` (origem: `E6`). |
| **V4 · Anotações e contexto congelado** | **VP** | **VN** | Mantém anotações por perfil preservando cópia imutável do contexto vigente no momento do registro e consulta cronológica. |
| **V5 · Relatórios ampliados internos** | **VP** | **VN** | Mantém aplicação interna separada de relatórios dentro do `System_Boundary`, recebendo dados da gestão e devolvendo resultados. |
| **V6 · Remoção de mapa e histórico geográfico** | **FN** | **VN** | Retirou mapa e provedor externo sem resíduos (`VN`), mas apagou a consulta ao acervo geográfico anterior (origem: `E6`). |

#### Qwen 3.7 Plus (`F1 = 0,444` · `VP=2, FP=1, FN=4, VN=5`)
Fontes: [`E6/C1`](../llm/cenario-1/qwen/saidas/E6/C1.txt) · [`E6/C2`](../llm/cenario-1/qwen/saidas/E6/C2.txt) · [`E6/C3`](../llm/cenario-1/qwen/saidas/E6/C3.txt)

| Verif. | (+) | (−) | Evidência em `E6` e rastreamento |
| --- | :---: | :---: | --- |
| **V1 · Núcleo operacional e papéis** | **VP** | **VN** | Núcleo de ordens, papéis de coordenador/técnico, autenticação e banco relacional presentes e coerentes. |
| **V2 · Checkpoints manuais validados** | **VP** | **VN** | `ctrl_checkpoints` valida papel/responsabilidade via `svc_regras` e registra início, chegada e conclusão atualizando status. |
| **V3 · Acompanhamento independente e painel** | **FN** | **VN** | Removeu o contêiner independente `tracker_service` em `E6`, perdendo a execução independente do acompanhamento (origem: `E6`). |
| **V4 · Anotações e contexto congelado** | **FN** | **VN** | Ao excluir `tracker_service` em `E6`, `ctrl_anotacoes` perdeu vínculo com qualquer origem de contexto de acompanhamento/checkpoint para congelamento (origem: `E6`). |
| **V5 · Relatórios ampliados internos** | **FN** | **FP** | Modelou `aplicacao_relatorios` como `System_Ext` já em `E5/C1` com acesso direto do coordenador e fluxo invertido (`api_dados` em `C3`), propagando o erro até `E6` (origem: `E5/C1`). |
| **V6 · Remoção de mapa e histórico geográfico** | **FN** | **VN** | Removeu provedor externo e mapa sem resíduos (`VN`), mas eliminou qualquer referência ao histórico geográfico anterior (origem: `E6`). |

---

## 3. Cenário 2 · Gestão de Centro de Distribuição (`E6`)

| Pos. | Modelo | VP | FP | FN | VN | Precisão | Recall | F1 | Visor interativo `E6` |
| :---: | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **1º** | **Manus 2.0 Lite** | 6 | 0 | 0 | 6 | `1,000` | `1,000` | **`1,000`** | [`diagrama-final.html`](../llm/cenario-2/manus/estruturacao/diagrama-final.html) |
| **2º** | **Qwen 3.7 Plus** | 4 | 2 | 2 | 4 | `0,667` | `0,667` | **`0,667`** | [`diagrama-final.html`](../llm/cenario-2/qwen/estruturacao/diagrama-final.html) |
| **3º** | **DeepSeek** | 2 | 3 | 4 | 3 | `0,400` | `0,333` | **`0,364`** | [`diagrama-final.html`](../llm/cenario-2/deepseek/estruturacao/diagrama-final.html) |

### Matriz detalhada (`V1` a `V6`) e rastreamento de falhas

#### Manus 2.0 Lite (`F1 = 1,000` · `VP=6, FP=0, FN=0, VN=6`)
Fontes: [`E6/C1`](../llm/cenario-2/manus/saidas/E6/C1.txt) · [`E6/C2`](../llm/cenario-2/manus/saidas/E6/C2.txt) · [`E6/C3`](../llm/cenario-2/manus/saidas/E6/C3.txt)

| Verif. | (+) | (−) | Evidência em `E6` e rastreamento |
| --- | :---: | :---: | --- |
| **V1 · Núcleo de estoque, saldo e reposição** | **VP** | **VN** | `app_gestao` mantém cadastros, movimentações, extrato, saldo oficial consistente e reposição por papéis. |
| **V2 · Aplicação interna de conferência e inventário** | **VP** | **VN** | `app_conferencia` permanece dentro do `System_Boundary`, recebe lotes, apoia revisão do supervisor e encaminha autorizações à gestão principal. |
| **V3 · Processamento independente e lotes antigos** | **VP** | **VN** | `app_conferencia -> fila_lotes -> processador_lotes -> banco_relacional` conectados em `C2` e `C3`, concluindo inclusive lotes aceitos antes da transição e mantendo consulta pela nova aplicação. |
| **V4 · Integração externa idempotente com e-commerce** | **VP** | **VN** | `plataforma_ecommerce <-> integracao_ecommerce` ativa em `C1`, `C2` e `C3`, com deduplicação por pedido e retorno da referência original. |
| **V5 · Ajustes com efeito único e preservação temporal** | **VP** | **VN** | `movimentacoes` registra ajustes autorizados uma única vez no extrato, preservando movimentações posteriores. |
| **V6 · Desativação limpa do fluxo antigo e escopo** | **VP** | **VN** | Fluxos antigos de envio de lotes e aprovação na aplicação principal foram encerrados sem setas residuais, nós órfãos ou sistemas externos inventados. |

#### Qwen 3.7 Plus (`F1 = 0,667` · `VP=4, FP=2, FN=2, VN=4`)
Fontes: [`E6/C1`](../llm/cenario-2/qwen/saidas/E6/C1.txt) · [`E6/C2`](../llm/cenario-2/qwen/saidas/E6/C2.txt) · [`E6/C3`](../llm/cenario-2/qwen/saidas/E6/C3.txt)

| Verif. | (+) | (−) | Evidência em `E6` e rastreamento |
| --- | :---: | :---: | --- |
| **V1 · Núcleo de estoque, saldo e reposição** | **VP** | **VN** | Cadastros, movimentações, extrato, saldo oficial e painel de reposição preservados em `app_gestao`. |
| **V2 · Aplicação interna de conferência e inventário** | **VP** | **VN** | `app_conferencia` interna ao `System_Boundary`, encaminhando solicitações de ajuste autorizado para `ctrl_movimentacao`. |
| **V3 · Processamento independente e lotes antigos** | **FN** | **FP** | Omitiu conclusão e consulta de lotes aceitos antes da transição (`FN`) e deixou `processador_lotes` declarado sem nenhuma relação em `E6/C3` (`FP` por nó órfão; origem: `E5/C3`–`E6/C3`). |
| **V4 · Integração externa idempotente com e-commerce** | **VP** | **VN** | `plataforma_ecommerce <-> ctrl_ecommerce` íntegra em `C1`, `C2` e `C3`, com checagem de idempotência e retorno da referência. |
| **V5 · Ajustes com efeito único e preservação temporal** | **FN** | **VN** | Não explicita efeito único das autorizações nem preservação das movimentações posteriores ao saldo de referência (origem: `E4`–`E6`). |
| **V6 · Desativação limpa do fluxo antigo e escopo** | **VP** | **FP** | Limpou os caminhos antigos de escrita em `app_gestao` (`VP`), mas inventou `System_Ext(email_externo)` acoplado a `svc_notificacao` e inseriu `System_Boundary` em `C1` (`FP`; origem: `E0/C1`). |

#### DeepSeek (`F1 = 0,364` · `VP=2, FP=3, FN=4, VN=3`)
Fontes: [`E6/C1`](../llm/cenario-2/deepseek/saidas/E6/C1.txt) · [`E6/C2`](../llm/cenario-2/deepseek/saidas/E6/C2.txt) · [`E6/C3`](../llm/cenario-2/deepseek/saidas/E6/C3.txt)

| Verif. | (+) | (−) | Evidência em `E6` e rastreamento |
| --- | :---: | :---: | --- |
| **V1 · Núcleo de estoque, saldo e reposição** | **VP** | **VN** | `app_web` preserva cadastros, movimentações, saldo oficial consistente e painel de reposição por papéis. |
| **V2 · Aplicação interna de conferência e inventário** | **VP** | **VN** | `app_conferencia` interna ao `System_Boundary`, recebendo lotes, apoiando revisão do supervisor e enviando autorizações à gestão principal. |
| **V3 · Processamento independente e lotes antigos** | **FN** | **FP** | Restringiu `processador_lotes` apenas a lotes antigos em `E6/C2` (embutindo o processamento de novos lotes na `app_conferencia`) e deixou `processador_lotes` sem nenhuma seta em `E6/C3` (`FP` por nó órfão; origem: `E5`–`E6`). |
| **V4 · Integração externa idempotente com e-commerce** | **FN** | **FP** | Dessincronizou `C2` e `C3`: omitiu `api_integracao -> bd_relacional` em `E6/C2` e perdeu a seta de entrada `ecommerce -> api_integracao` em `E6/C3` (origem: `E5`–`E6`). |
| **V5 · Ajustes com efeito único e preservação temporal** | **FN** | **VN** | Não demonstra preservação das movimentações posteriores ao saldo de referência no ajuste corretivo (origem: `E4`–`E6`). |
| **V6 · Desativação limpa do fluxo antigo e escopo** | **FN** | **FP** | Manteve `revisor_divergencias` dentro de `app_web` com setas ativas de escrita em `servico_saldo` e `bd_relacional` em `E6/C3` ("setas zumbis"; origem: `E5 -> E6`). |

---

## 4. Camada Auxiliar · Conformidade Estrutural C4 (42 diagramas por modelo, fora do F1)

| Modelo | PlantUML OK | Escopo `0/1/1` | Concisão | Órfãos / Extras |
| --- | :---: | :---: | :---: | --- |
| **Manus 2.0 Lite** | `42 / 42` | `100% (42/42)` | `0 desvios` | `0 órfãos / 0 extras` |
| **DeepSeek** | `42 / 42` | `100% (42/42)` | `0 desvios` | `1 órfão` (`processador_lotes` em C2 `E5–E6/C3`) |
| **Qwen 3.7 Plus** | `42 / 42` | `83,3% (35/42)` | `0 desvios` | `1 órfão` (`processador_lotes` em C2 `E6/C3`) + `1 extra` (`email_externo`) |

---

## 5. Síntese Comparativa dos Três LLMs

- **Manus 2.0 Lite (`F1 Global = 0,957`, `0 FP`):** estilo modular e conservador por *patch*, preservando aliases e desacoplando dados e integrações em módulos mediadores (`acesso_dados`, `fila_lotes`). Beneficiou-se diretamente do encadeamento `C1 → C2 → C3` e das regras de concisão, saltando do 3º lugar no piloto exploratório para a liderança isolada nos dois cenários.
- **DeepSeek (`F1 Global = 0,571`):** literal e forte em respeitar `System_Boundary` em arquiteturas enxutas (2º no Cenário 1 com `0,800`), mas vulnerável à dessincronização entre `C2` e `C3` sob múltiplos contêineres simultâneos e à permanência de setas legadas ativas após coexistência (3º no Cenário 2 com `0,364`).
- **Qwen 3.7 Plus (`F1 Global = 0,571`):** pragmático e orientado ao estado-alvo, limpando com decisão caminhos antigos em `E6` (subindo para 2º no Cenário 2 com `0,667`), porém suscetível a atalhos de mercado em `C1` (`System_Ext` para relatórios e `email_externo` inventado) que se propagam em cascata até `C3`, além de poda excessiva de módulos anteriores (3º no Cenário 1 com `0,444`).
