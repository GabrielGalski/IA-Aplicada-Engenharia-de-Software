# Metodologia de análise das saídas C4

**Objetivo.** Descrever em que medida Qwen, DeepSeek e Manus incorporaram as mudanças solicitadas e mantiveram a coerência entre as três visões C4 nos exemplos A e B. A pesquisa é exploratória, retrospectiva e descritiva. O corpus é formado pelas saídas já coletadas, com uma trajetória por modelo em cada cenário.

## Corpus

| Cenário | Caso | Modelos | Material analisado |
| --- | --- | --- | --- |
| A | Gestão de Entregas | Qwen, DeepSeek e Manus | E0 como referência inicial e E1 a E6 pontuados |
| B | Gestão de Estoque Industrial | Qwen, DeepSeek e Manus | E0 como referência inicial e E1 a E6 pontuados |

São **seis trajetórias**, com **36 incrementos pontuáveis** e **72 decisões previstas**. Cada incremento tem duas decisões. As respostas E0 servem para entender o ponto de partida de cada modelo. R6 e os pilotos ficam fora da pontuação da trajetória incremental. Os prompts enviados e os TXT originais são as fontes primárias. A renderização pode auxiliar a leitura.

## Procedimento de avaliação

Uma única pessoa, responsável pela apresentação, preenche a [ficha final em branco](ficha-final.md). As classificações anteriores ficam arquivadas como análise preliminar. Recomenda-se consultá-las depois de preencher a ficha final para reduzir a influência das notas já conhecidas. A avaliação é individual e o modelo é identificável na ficha. A aplicação documentada desta matriz às seis trajetórias está nos [resultados](resultados.md).

1. **Fixe as regras da releitura.** Use os critérios já registrados nas duas matrizes. O cenário A tem sua própria lista de mudanças e incompatibilidades, assim como o B. Vincule cada interpretação ao requisito do prompt e aplique a mesma interpretação aos três modelos do mesmo cenário. Registre à parte um achado fora da matriz. [Matriz A](../metodologia.md) · [Matriz B](../metodologia-exemplo-b.md)
2. **Leia em ordem cronológica.** Comece pelo E0. Para cada incremento, leia o prompt, a saída anterior e o TXT atual completo. Examine contexto (C1), contêineres (C2) e componentes (C3) para verificar quem executa a operação, de que ela depende e quais partes permanecem coerentes. Um problema anterior serve de contexto. Avalie as etapas posteriores já coletadas pelos seus próprios critérios.
3. **Registre duas decisões por incremento.** Na primeira coluna, verifique se a mudança central foi demonstrada. Na segunda, procure evidência de uma incompatibilidade material prevista na matriz. Cite arquivo, visão e linha ou alias e explique em uma frase a ligação entre a evidência e o critério.
4. **Confira a consistência antes de somar.** Releia os casos duvidosos e compare como a mesma regra foi aplicada aos três modelos. Registre qualquer ajuste com justificativa. Se faltar material por uma falha de captura, marque a etapa como `PENDENTE` e explique o motivo. Uma resposta comprovadamente incompleta entregue pelo modelo é julgada pelo conteúdo efetivamente entregue.

| Decisão | Valor | Como aplicar |
| --- | --- | --- |
| Mudança central | **VP** | A saída documenta o comportamento essencial solicitado, mesmo com uma decomposição diferente da referência. |
| Mudança central | **FN** | Falta o comportamento essencial ou uma parte indispensável do fluxo. Identifique o requisito ausente e onde ele foi procurado. |
| Incompatibilidade | **FP** | A saída afirma algo incompatível com o requisito da etapa. Numa contradição entre visões, cite os dois trechos. |
| Incompatibilidade | **VN** | A incompatibilidade prevista na matriz está ausente das visões examinadas. Indique a relação ou o fluxo verificado. |

As duas decisões são distintas. Uma saída pode demonstrar o fluxo solicitado (**VP**) e, ao mesmo tempo, atribuir responsabilidades incompatíveis entre C1 e C2 (**FP**). Uma omissão sustenta um **FN**. Para também marcar **FP**, procure uma afirmação incompatível específica. Conte cada decisão uma vez por etapa, ainda que o mesmo problema apareça em mais de uma visão.

## Consolidação para a apresentação

Para uma trajetória completa, confira `VP + FN = 6` e `FP + VN = 6`. Apresente VP, FP, FN e VN junto do **F1 descritivo** `2 × VP / (2 × VP + FP + FN)`. Quando a trajetória tiver etapa pendente, indique o número avaliado e apresente a pendência separadamente. A comparação por F1 usa as trajetórias com as seis etapas avaliadas.

Use uma tabela com uma linha por modelo e cenário, e apresente dois ou três casos que expliquem diferenças ou empates. Em cada caso, mostre o requisito, o trecho do diagrama e a consequência arquitetural. Destaque o que foi recorrente entre A e B e o que ocorreu apenas em uma saída. Descreva os resultados como observações destas trajetórias, sujeitas ao julgamento de um único avaliador e à variabilidade das respostas dos modelos. Os dois cenários têm requisitos distintos e as decisões de uma mesma trajetória compartilham contexto.

## Relação com o TCC do Bernardo

A adaptação aproveita a lista de verificações derivadas dos requisitos e o registro de evidência por item. No TCC, Bernardo executou o código, corrigiu e retestou os itens em sequência. Aqui o objeto é o diagrama que já foi entregue. A análise observa as mudanças e incompatibilidades documentadas, sem atribuir tempo, esforço corretivo ou funcionamento da implementação. [TCC de Bernardo Beling, §§3.1 e 4.1](../../documentacao/TCC_2025_Bernardo_codeGenWithLLM.pdf)
