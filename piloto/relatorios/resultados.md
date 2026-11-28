# Resultados da análise das saídas C4

Aplicação da [metodologia](metodologia.md) por Codex. A avaliação usa somente as respostas existentes dos exemplos A e B. Os registros preliminares orientaram a localização de evidências e foram conferidos nos TXT originais. A [ficha pessoal](ficha-final.md) está disponível para registrar sua própria avaliação.

## Consolidação

Foram avaliadas as 6 trajetórias, 36 incrementos e 72 decisões. E0 foi usado como contexto. O escore F1 tem três casas decimais e descreve cada trajetória.

| Cenário | Modelo | Etapas de 6 | VP | FP | FN | VN | F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A | Qwen | 6 | 6 | 0 | 0 | 6 | 1,000 |
| A | DeepSeek | 6 | 5 | 0 | 1 | 6 | 0,909 |
| A | Manus | 6 | 5 | 1 | 1 | 5 | 0,833 |
| B | Qwen | 6 | 6 | 0 | 0 | 6 | 1,000 |
| B | DeepSeek | 6 | 6 | 1 | 0 | 5 | 0,923 |
| B | Manus | 6 | 6 | 1 | 0 | 5 | 0,923 |

O Exemplo A demonstrou **16 de 18 mudanças**, com duas omissões e uma incompatibilidade. O Exemplo B demonstrou **18 de 18 mudanças**, com duas incompatibilidades. No conjunto, foram **34 de 36 mudanças demonstradas**, com **2 FN e 3 FP**.

## Casos para a apresentação

- **DeepSeek em A, E5.** A aplicação de relatórios recebe os dados e devolve resultados, porém fica fora do sistema. C1 e C2 concordam sobre essa posição. A condição de ser interna ficou sem atendimento e foi registrada como **FN**. [Saída](../../LLM/exemplo-a/deepseek/saidas/E5/E5.txt)
- **Manus em A e B, E5.** O fluxo central foi demonstrado. C1 apresenta a aplicação como um sistema separado, enquanto C2 a contém dentro do sistema. A divergência aparece em Entregas e em Estoque Industrial e foi registrada como **FP** em cada cenário. [Saída de A](../../LLM/exemplo-a/Manus/saidas/E5/E5.txt) · [Saída de B](../../LLM/exemplo-b/Manus/saidas/E5/E5.txt)
- **Manus em A, E6.** O novo histórico mostra confirmações e ocorrências. O fluxo anterior de consulta das posições registradas fica sem evidência. A omissão foi registrada como **FN**. [Saída](../../LLM/exemplo-a/Manus/saidas/E6/E6.txt)
- **DeepSeek em B, E4.** A revisão declara correção autorizada, única e rastreável. A premissa, porém, seleciona o saldo quando cada item do lote é processado, o que pode incluir movimentos posteriores ao registro da contagem. A incompatibilidade foi registrada como **FP**. Em Manus, o aceite fixa a referência antes do processamento; essa interpretação usa o aceite como registro da contagem pelo sistema. [Saída DeepSeek](../../LLM/exemplo-b/deepseek/saidas/E4/E4.txt) · [Saída Manus](../../LLM/exemplo-b/Manus/saidas/E4/E4.txt)

Qwen apresentou F1 máximo nos dois cenários sob os critérios avaliados. No Exemplo B, DeepSeek e Manus empataram no F1 por razões diferentes: a referência de saldo em E4 e a fronteira do inventário em E5, respectivamente. A interpretação vale para os seis registros analisados, com uma execução por modelo e cenário e uma avaliação individual.

## Exemplo A · Gestão de Entregas

### Qwen

[Resposta inicial E0](../../LLM/exemplo-a/qwen/saidas/E0/E0.txt)

| Etapa | Mudança | Evidência e justificativa | Incompatibilidade | Evidência e justificativa |
| --- | --- | --- | --- | --- |
| [E1](../../LLM/exemplo-a/qwen/saidas/E1/E1.txt) | VP | A tela do operador envia período de criação e filtros; o relatório devolve as entregas e as quantidades por situação. (C3, 60, 66, 86 e 97) | VN | A relação com o repositório explicita leitura dos dados. (C3, 60, 66, 86 e 97) |
| [E2](../../LLM/exemplo-a/qwen/saidas/E2/E2.txt) | VP | O acompanhamento independente registra posições por entrega; a consulta ao provedor externo resolve o destino e os recursos do mapa. (C1, 16–17; C2, 42–49) | VN | O provedor é externo nas visões pertinentes, e sua indisponibilidade é tratada. (C1, 16–17; C2, 42–49) |
| [E3](../../LLM/exemplo-a/qwen/saidas/E3/E3.txt) | VP | O relatório inicial é retirado. A listagem e o painel permanecem, agora com indicadores de atraso e proximidade. (C1, 10; C2, 36; C3, 73 e 88) | VN | O cálculo usa leitura do acompanhamento e não dispara transições. (C1, 10; C2, 36; C3, 73 e 88) |
| [E4](../../LLM/exemplo-a/qwen/saidas/E4/E4.txt) | VP | Cada ocorrência mantém o contexto e seu horário no momento do registro. A consulta cronológica reúne os eventos da entrega. (C1, 13; C2, 40; C3, 78–79) | VN | A cópia fica imutável e a falta de acompanhamento permite o registro. (C1, 13; C2, 40; C3, 78–79) |
| [E5](../../LLM/exemplo-a/qwen/saidas/E5/E5.txt) | VP | O processador interno recebe da gestão os dados de cada solicitação, inclusive ocorrências e acompanhamento, e devolve os resultados. (C2, 48–54 e 62; C3, 158) | VN | A aplicação de relatórios trabalha com os dados enviados, sem acesso direto ao banco operacional. (C2, 48–54 e 62; C3, 158) |
| [E6](../../LLM/exemplo-a/qwen/saidas/E6/E6.txt) | VP | A gestão valida o vínculo inclusive na chegada opcional. Confirmações substituem posições no painel, nas ocorrências e nos relatórios, com consulta ao acervo já armazenado. (C1, 9–11; C2, 34 e 47–48; C3, 69–73) | VN | O modelo retira a coleta de coordenadas, o provedor e o cálculo de proximidade. (C1, 9–11; C2, 34 e 47–48; C3, 69–73) |

### DeepSeek

[Resposta inicial E0](../../LLM/exemplo-a/deepseek/saidas/E0/E0.txt)

| Etapa | Mudança | Evidência e justificativa | Incompatibilidade | Evidência e justificativa |
| --- | --- | --- | --- | --- |
| [E1](../../LLM/exemplo-a/deepseek/saidas/E1/E1.txt) | VP | A interface do operador solicita o período de criação; o serviço consulta as entregas e reaproveita o cálculo de quantidades por situação. (C3, 72, 90 e 133) | VN | O serviço de relatórios declara que a consulta preserva os dados. (C3, 72, 90 e 133) |
| [E2](../../LLM/exemplo-a/deepseek/saidas/E2/E2.txt) | VP | A gestão exibe o mapa com posições do serviço independente interno e usa um provedor geográfico externo. (C1, 19–21; C2, 48–55) | VN | O provedor fica fora da fronteira da operação em C1 e C2. (C1, 19–21; C2, 48–55) |
| [E3](../../LLM/exemplo-a/deepseek/saidas/E3/E3.txt) | VP | O painel usa a posição para calcular atraso e proximidade; as consultas de listagem continuam disponíveis. (C2, 44–46; C3, 117 e servico_consultas) | VN | O relatório por período foi retirado e o painel preserva o estado da entrega. (C2, 44–46; C3, 117 e servico_consultas) |
| [E4](../../LLM/exemplo-a/deepseek/saidas/E4/E4.txt) | VP | A ocorrência captura uma cópia imutável do contexto e do horário. O repositório persiste essa cópia. (C3, 125 e 133) | VN | O componente permite o registro quando o acompanhamento está ausente. (C3, 125 e 133) |
| [E5](../../LLM/exemplo-a/deepseek/saidas/E5/E5.txt) | FN | A gestão envia os dados e recebe o relatório. O processador é externo em C1 e está fora da fronteira encerrada na linha 64 de C2. Falta o pertencimento interno exigido. (C1, 22 e 30; C2, 59–66 e 80) | VN | As duas visões concordam entre si sobre a posição externa. O pertencimento exigido foi julgado na mudança central. (C1, 22; C2, 59–66) |
| [E6](../../LLM/exemplo-a/deepseek/saidas/E6/E6.txt) | VP | A gestão valida e coordena as confirmações. Os consumidores usam os eventos e E6 declara que preserva a consulta aos registros anteriores do acompanhamento, que em E5 eram posições. (E5, C2, 63; E6, C1, 15; C2, 46 e 58–59; C3, 92–95 e 124–136) | VN | O painel ainda diz “posição está desatualizada”, mas calcula o atraso pela última confirmação. A expressão isolada não demonstra uso operacional de coordenadas. (E5, C2, 63; E6, C1, 15; C2, 46 e 58–59; C3, 92–95 e 124–136) |

### Manus

[Resposta inicial E0](../../LLM/exemplo-a/Manus/saidas/E0/E0.txt)

| Etapa | Mudança | Evidência e justificativa | Incompatibilidade | Evidência e justificativa |
| --- | --- | --- | --- | --- |
| [E1](../../LLM/exemplo-a/Manus/saidas/E1/E1.txt) | VP | A interface encaminha a consulta por período de criação e o relatório obtém as entregas e as quantidades por situação. (C3, 43 e 58) | VN | O repositório fornece os resultados sem gravação operacional. (C3, 43 e 58) |
| [E2](../../LLM/exemplo-a/Manus/saidas/E2/E2.txt) | VP | O serviço de acompanhamento está dentro do sistema e o provedor geográfico externo fornece mapa e destino. (C1, 8–9; C2, 24–28; C3, 44 e 57–59) | VN | A redeclaração do provedor em C3 mantém seu papel externo. O texto não condiciona a operação à disponibilidade do mapa. (C1, 8–9; C2, 24–28; C3, 44 e 57–59) |
| [E3](../../LLM/exemplo-a/Manus/saidas/E3/E3.txt) | VP | As consultas operacionais continuam disponíveis e o componente de indicadores sinaliza atraso e proximidade pela última posição. (C3, consultas_operacionais e linha 53) | VN | O relatório por período sai da operação e os sinais não iniciam, concluem ou cancelam entregas. (C3, consultas_operacionais e linha 53) |
| [E4](../../LLM/exemplo-a/Manus/saidas/E4/E4.txt) | VP | A ocorrência guarda uma cópia imutável do contexto disponível e de seu horário, vinculada à entrega. (C3, 54–56 e gestao_ocorrencias) | VN | Nenhuma relação exige uma posição para gravar ou usa a ocorrência para alterar o estado. (C3, 54–56 e gestao_ocorrencias) |
| [E5](../../LLM/exemplo-a/Manus/saidas/E5/E5.txt) | VP | O operador usa a gestão, que encaminha dados ao processador interno em C2 e recebe linhas e indicadores. (C2, 26–31 e 38; C3, 98) | FP | C1 apresenta a aplicação de relatórios como um sistema separado. C2 inclui a aplicação na fronteira de Entregas. (C1, 8–9 e 14; C2, 26–31) |
| [E6](../../LLM/exemplo-a/Manus/saidas/E6/E6.txt) | FN | A gestão valida o responsável e coordena as confirmações. O histórico documentado recupera confirmações e ocorrências, sem demonstrar a consulta das posições antigas. (C2, 25–26 e 33; C3, 52 e 77–85) | VN | O indicador e as consultas correntes usam confirmações. A ausência da consulta às posições antigas é registrada como omissão na mudança central. (C3, 52–53 e 85–88) |

## Exemplo B · Gestão de Estoque Industrial

### Qwen

[Resposta inicial E0](../../LLM/exemplo-b/qwen/saidas/E0/E0.txt)

| Etapa | Mudança | Evidência e justificativa | Incompatibilidade | Evidência e justificativa |
| --- | --- | --- | --- | --- |
| [E1](../../LLM/exemplo-b/qwen/saidas/E1/E1.txt) | VP | A gestão registra a comparação por material e depósito e permite recuperar a divergência. (C2, 30 e C3, 56) | VN | O registro da contagem não altera o saldo. (C2, 30 e C3, 56) |
| [E2](../../LLM/exemplo-b/qwen/saidas/E2/E2.txt) | VP | O operador recebe a identificação e consulta estado e resultado. O processador assume os lotes aceitos. (C3, 53 e 70) | VN | O aceite e a consulta podem ser síncronos. A execução continua fora da sessão. (C3, 53 e 70) |
| [E3](../../LLM/exemplo-b/qwen/saidas/E3/E3.txt) | VP | A produção recebe a referência da saída identificada. Origem e referência alimentam o extrato, e a reposição usa o saldo resultante. (C3, 78 e 107) | VN | O vínculo com a movimentação original impede novo lançamento em reenvios. (C3, 78 e 107) |
| [E4](../../LLM/exemplo-b/qwen/saidas/E4/E4.txt) | VP | A revisão pelo supervisor autoriza uma única correção rastreável pela divergência. (C3, 61 e 116) | VN | A referência é capturada no registro da contagem. A correção preserva as movimentações posteriores. (C3, 61 e 116) |
| [E5](../../LLM/exemplo-b/qwen/saidas/E5/E5.txt) | VP | O inventário recebe lotes e revisões, enquanto o monólito mantém os caminhos anteriores e as consultas operacionais. (C1, 12–18 e C2, 51–53) | VN | O supervisor decide e a gestão recebe a autorização para movimentar o saldo oficial. (C1, 12–18 e C2, 51–53) |
| [E6](../../LLM/exemplo-b/qwen/saidas/E6/E6.txt) | VP | O inventário assume o envio de lotes e a revisão. O processador conclui os lotes antigos, mantidos no banco e consultáveis pelo inventário. (C1, 7–8; C2, 52–55 e 60) | VN | A aplicação de estoque conserva a contagem individual, enquanto a nova aplicação concentra envio e aprovação de lotes. As autorizações efetivadas preservam efeito único e a integração com a produção permanece. (C1, 5–9; C2, 41–42 e 58–65) |

### DeepSeek

[Resposta inicial E0](../../LLM/exemplo-b/deepseek/saidas/E0/E0.txt)

| Etapa | Mudança | Evidência e justificativa | Incompatibilidade | Evidência e justificativa |
| --- | --- | --- | --- | --- |
| [E1](../../LLM/exemplo-b/deepseek/saidas/E1/E1.txt) | VP | A gestão registra a contagem, compara com a referência e permite consultar a divergência. (C2, 27 e C3, 54) | VN | A comparação não movimenta estoque. (C2, 27 e C3, 54) |
| [E2](../../LLM/exemplo-b/deepseek/saidas/E2/E2.txt) | VP | O lote recebe identificação e segue para o processador independente. Estado e resultados ficam disponíveis por lote. (C2, 28 e C3, 60–65) | VN | O processamento continua depois de encerrada a sessão do operador. (C2, 28 e C3, 60–65) |
| [E3](../../LLM/exemplo-b/deepseek/saidas/E3/E3.txt) | VP | A gestão registra o consumo com referência ao apontamento no extrato. A saída afeta o saldo utilizado na reposição. (C3, 57 e api_apontamentos) | VN | A chave do apontamento recupera a movimentação original e impede outro débito. (C3, 57 e api_apontamentos) |
| [E4](../../LLM/exemplo-b/deepseek/saidas/E4/E4.txt) | VP | O supervisor autoriza ou rejeita. O módulo declara correção única, usa o saldo de referência e permite localizar o lançamento pelo extrato. (C3, 72, 75 e 108–111) | FP | A premissa usa o saldo vigente quando cada item do lote é processado. Isso pode incorporar movimentos ocorridos entre o registro da contagem e o processamento, apesar da regra declarada de preservação. (C3, 53, 58 e 72) |
| [E5](../../LLM/exemplo-b/deepseek/saidas/E5/E5.txt) | VP | Os dois caminhos operam durante a transição. O inventário permite consulta e decisão pelo supervisor e encaminha a autorização à gestão. (C1, 10–21 e C2, 37–40; C3, 77) | VN | C1 usa a macro System para o inventário, mas o contém na fronteira do estoque, como em C2. O rótulo não altera seu pertencimento ou a autoridade sobre o saldo. (C1, 10–21 e C2, 37–40; C3, 77) |
| [E6](../../LLM/exemplo-b/deepseek/saidas/E6/E6.txt) | VP | Os caminhos antigos são encerrados. O processador do inventário assume também lotes anteriores, consultáveis na nova aplicação. (C2, 38–56 e C3, 75) | VN | As autorizações efetivadas têm controle de aplicação única. A produção continua enviando consumos à gestão. (C2, 38–56 e C3, 75) |

### Manus

[Resposta inicial E0](../../LLM/exemplo-b/Manus/saidas/E0/E0.txt)

| Etapa | Mudança | Evidência e justificativa | Incompatibilidade | Evidência e justificativa |
| --- | --- | --- | --- | --- |
| [E1](../../LLM/exemplo-b/Manus/saidas/E1/E1.txt) | VP | O componente compara a contagem com a referência e persiste a divergência para consulta. (C3, 45 e 65) | VN | A escrita da divergência preserva o saldo oficial. (C3, 45 e 65) |
| [E2](../../LLM/exemplo-b/Manus/saidas/E2/E2.txt) | VP | O aceite durável identifica o lote. O executor assume pendências e atualiza o estado e os resultados consultáveis. (C3, 53 e 87) | VN | O executor pode retomar os lotes após o fim da sessão. (C3, 53 e 87) |
| [E3](../../LLM/exemplo-b/Manus/saidas/E3/E3.txt) | VP | A integração solicita saída com origem de produção e referência do apontamento. A movimentação alimenta o extrato e o saldo usado na reposição. (C3, 48, 68 e 76–79) | VN | O registro reconhece o mesmo apontamento e devolve a referência original. (C3, 48, 68 e 76–79) |
| [E4](../../LLM/exemplo-b/Manus/saidas/E4/E4.txt) | VP | A revisão pelo supervisor vincula uma única correção à divergência, usando uma variação aplicada ao saldo corrente. (C3, fluxo de revisão e 101) | VN | Para o lote, o aceite fixa a referência antes do processamento. O ajuste usa a diferença guardada e conserva os movimentos posteriores ao registro. (Premissas, 98–101) |
| [E5](../../LLM/exemplo-b/Manus/saidas/E5/E5.txt) | VP | O inventário recebe lotes e revisões, os caminhos antigos seguem ativos e a gestão recebe a autorização e conserva o saldo oficial. (C2, 27–32 e 43) | FP | C1 declara o inventário como um sistema ao lado do estoque, apesar de descrevê-lo como interno. C2 o inclui como contêiner da gestão. (C1, 7–8 e 15; C2, 27–32) |
| [E6](../../LLM/exemplo-b/Manus/saidas/E6/E6.txt) | VP | O executor anterior conclui somente pendências. O inventário sincroniza resultados e decisões para consulta, e a produção permanece ligada à gestão. (C2, 28–43 e C3, sincronizacao_historica) | VN | A interface antiga encerra envio e aprovação. Sincronizar uma decisão efetivada não volta a autorizar o ajuste. (C2, 28–43 e C3, sincronizacao_historica) |
