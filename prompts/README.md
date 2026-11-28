# Prompts Estruturados — Coleta Principal (`C1 → C2 → C3`)

Cada cenário contém **21 arquivos numerados** (7 etapas `E0` a `E6` × 3 turnos por etapa: `.1_C1`, `.2_C2`, `.3_C3`).

| Cenário | Sistema | Lógica evolutiva (espelho do piloto) | Pasta |
| --- | --- | --- | --- |
| **Cenário 1** | Gestão de Ordens de Serviço em Campo | Núcleo → Relatórios → Acompanhamento geográfico + provedor externo → Supervisão / retira relatórios → Anotações com contexto congelado → Relatórios em aplicação interna separada → Substituição da geolocalização por checkpoints manuais + histórico | [`cenario-1/`](cenario-1/) |
| **Cenário 2** | Gestão de Centro de Distribuição | Monólito com saldo oficial → Conferência física avulsa → Conferência em lote independente → Integração externa idempotente (E-commerce) → Revisão/ajuste com preservação temporal → Extração da aplicação de conferência e inventário em coexistência → Encerramento do fluxo legado | [`cenario-2/`](cenario-2/) |

## Ordem exata de envio (1 chat novo por modelo e cenário)

Envie os arquivos **na mesma conversa**, um por turno, aguardando a resposta completa antes de enviar o próximo:

1. `E0.1_C1.txt` → salvar resposta literal em `llm/<cenario>/<modelo>/saidas/E0/C1.txt`
2. `E0.2_C2.txt` → salvar resposta literal em `llm/<cenario>/<modelo>/saidas/E0/C2.txt`
3. `E0.3_C3.txt` → salvar resposta literal em `llm/<cenario>/<modelo>/saidas/E0/C3.txt`
4. `E1.1_C1.txt` → salvar em `saidas/E1/C1.txt`
5. `E1.2_C2.txt` → salvar em `saidas/E1/C2.txt`
6. `E1.3_C3.txt` → salvar em `saidas/E1/C3.txt`
7. Repetir na sequência até `E6.3_C3.txt`.

## Regras operacionais

- **Não corrija erros arquiteturais** entre turnos ou etapas; siga sempre a sequência sobre as respostas do próprio modelo.
- **Preservação literal:** cole a resposta integral do modelo em cada `C1.txt`, `C2.txt` e `C3.txt` sem editar aliases, textos ou comentários.
