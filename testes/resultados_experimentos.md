# Resultados Experimentados — Evolução dos Prompts

Este documento consolida os principais achados dos testes realizados ao longo do projeto de análise de viabilidade de LLMs no atendimento educacional.

## 1. Resumo Comparativo

| Versão | Casos testados | Principais acertos | Limitações identificadas |
|---|---|---|---|
| **Prompt v1 (Básico)** | 3 (Comum, Ambíguo, Dois assuntos) | Acertou caso claro (`Acesso ao AVA`) e usou `Indefinido` em caso vago. | Não suportava dois assuntos na mesma mensagem (travou em `Indefinido` no Caso 03) e não sugeria ação de encaminhamento. |
| **Prompt v2 (Intermediário)** | 7 (3 do Básico + 4 novos) | Resolveu múltiplos assuntos (`Pagamentos + Revisão de Notas`), indicou dados faltantes (Caso 04), barrou fora de escopo (Caso 05) e acionou revisão humana obrigatória em alto impacto (Caso 06). | Pequeno ruído de formatação no Caso 03 (`1.` antes de `Justificativa breve:`), texto longo/repetitivo na ação recomendada e tentativa de reinterpretar uma regra fixa no Caso 07. |
| **Prompt v3 (Avançado — Refinado)** | Caso 03 (validação de formato e múltiplos assuntos) | Eliminou o ruído de numeração (`1.`), manteve `Pagamentos + Revisão de Notas`, sinalizou múltiplos assuntos, alto impacto e dados faltantes de forma clara e objetiva. | Ainda parafraseou levemente o texto da ação recomendada em vez de copiar o rótulo literal (`- prioridade alto impacto`), reforçando a necessidade de validação automática se integrado a um sistema. |

### Registro do Teste — Caso 03 (Prompt v3)
- **Entrada:** "Quero o boleto do mês e também pedir revisão da nota da prova."
- **Saída obtida:**
  - `Categoria:` Pagamentos + Revisão de Notas
  - `Ação recomendada:` Encaminhar para revisão humana (múltiplos assuntos) e encaminhamento obrigatório para análise de revisão de nota (alto impacto), solicitando ao estudante o mês/referência do boleto e a disciplina/prova correspondente.
  - `Justificativa breve:` A mensagem apresenta dois assuntos distintos (financeiro e acadêmico de alto impacto) e omite dados essenciais para o atendimento.
- **Avaliação:** **Aprovado.** Corrigiu a falha de formatação do `v2` e manteve precisão semântica.

## 2. Principal Evidência Técnica (Caso 07)
Ao submeter uma etapa puramente lógica (chamado já classificado como `Pagamentos` sendo direcionado para a fila `Financeiro`), o LLM tentou reinterpretá-la como triagem de mensagem e pediu mais detalhes ao estudante. Isso confirma que **o roteamento entre setores deve ser feito por regra fixa sem IA**.

## 3. Conclusão dos Experimentos
- **Viável com validação:** Triagem e classificação inicial de mensagens em texto livre (`Prompt v2`/`v3`).
- **Não viável com LLM:** Encaminhamento automático entre setores (regra fixa) e decisões finais de alto impacto como notas ou benefícios (decisão humana).