# Memorando Técnico — Análise de Viabilidade de LLMs no Atendimento Educacional

> **Status:** Em construção (Nível Intermediário — `p1-intermediario`)  
> **Pergunta motriz:** *Esse problema deveria realmente ser resolvido com inteligência artificial?*

---

## 1. Resumo Executivo
*(Será consolidado no Nível Avançado após os testes e análise de riscos.)*

---

## 2. Decomposição do Problema (Nível Básico)

| Atividade proposta | Natureza principal | Candidata inicial a LLM? |
|---|---|---|
| **1. Classificar mensagens por assunto** | Interpretação de linguagem | Sim (com validação) |
| **2. Identificar a prioridade da solicitação** | Aplicação de regra + interpretação | Parcialmente (regras + LLM) |
| **3. Encaminhar a mensagem ao setor responsável** | Aplicação de regra | Não (regra simples resolve) |
| **4. Produzir rascunho de resposta** | Consulta a informação + geração de texto | Sim (com revisão humana) |
| **5. Enviar automaticamente respostas simples** | Aplicação de regra + geração de texto | Alto risco se houver texto livre |
| **6. Apoiar revisão de nota, benefício ou medida acadêmica** | Decisão de alto impacto | Não (exige decisão humana) |

---

## 3. Análise Aprofundada das Funcionalidades

### 3.1 Classificar mensagens por assunto *(aparentemente adequada a um LLM)*
- **Objetivo:** Identificar automaticamente o tema principal da mensagem do estudante.
- **Entrada:** Texto livre enviado pelo estudante (muitas vezes informal, com erros de digitação ou mais de um assunto).
- **Resultado esperado:** Categoria principal da solicitação (`Matrícula`, `Documentos`, `Pagamentos`, `Calendário Acadêmico`, `Revisão de Notas`, `Acesso ao AVA`, `Solicitações Administrativas` ou `Indefinido`).
- **Possível uso de IA:** Adequado, pois modelos de linguagem lidam bem com linguagem natural variada e sinônimos.
- **Alternativa mais simples:** Formulário com menu suspenso de assunto na abertura do chamado ou busca por palavras-chave.
- **Principais riscos e erros possíveis:** Classificar errado em casos de ironia, misturar dois assuntos em uma única categoria ou inventar uma categoria fora da lista. Impacto baixo a moderado (atraso e retrabalho).
- **Revisão humana:** Sim, em um piloto ou quando o modelo indicar baixa confiança / múltiplos assuntos.

### 3.2 Encaminhar a mensagem ao setor responsável *(resolvível de forma mais simples)*
- **Objetivo:** Direcionar o chamado para a fila da equipe correta.
- **Entrada:** A categoria já identificada (ex.: `Pagamentos`).
- **Resultado esperado:** Envio do chamado para a fila do setor correspondente (ex.: `Financeiro`).
- **Possível uso de IA:** Não recomendado. Usar um LLM aqui adiciona custo, latência e risco de erro sem ganho real.
- **Alternativa mais simples:** Regra fixa determinística (`se assunto == Pagamentos -> fila Financeiro`), auditável e sem variação probabilística.
- **Principais riscos e erros possíveis (se usasse LLM):** Enviar um chamado para o setor errado por variação probabilística, aumentando o tempo de resposta.
- **Revisão humana:** Não necessária para o roteamento em si, desde que a categoria de entrada esteja correta.

### 3.3 Apoiar decisões sobre revisão de nota ou benefício financeiro *(decisão de alto impacto)*
- **Objetivo:** Avaliar pedidos que afetam notas, bolsas, benefícios ou medidas acadêmicas.
- **Entrada:** Mensagem do estudante, histórico acadêmico, justificativas, documentos e regras institucionais.
- **Resultado esperado:** Decisão ou recomendação sobre deferir/indeferir a solicitação.
- **Possível uso de IA:** Não adequado para decidir. Um LLM não possui responsabilidade legal, não explica decisões de forma auditável e pode reproduzir vieses.
- **Alternativa mais simples:** Fluxo estruturado com critérios objetivos em sistema + análise e decisão final por profissional humano responsável.
- **Principais riscos e erros possíveis:** Inventar regras acadêmicas (alucinação), tratar casos semelhantes de forma desigual ou ceder a argumentos persuasivos no texto. Impacto muito alto (direitos do estudante, risco jurídico e reputacional).
- **Revisão humana:** Obrigatória — a decisão deve ser integralmente humana.

---

## 4. Funcionamento e Limitações dos LLMs
Com base na transição do **Prompt v1** para o **Prompt v2** e nos testes executados, destacam-se os seguintes pontos sobre o comportamento de LLMs na triagem educacional:

- **Natureza probabilística vs. regras fixas:** LLMs interpretam linguagem natural com flexibilidade, mas não substituem regras determinísticas de roteamento (como `Pagamentos` -> `Financeiro`). No Caso 07, submeter uma etapa de encaminhamento ao modelo fez com que ele tentasse reinterpretá-la como triagem de mensagem, pedindo mais detalhes ao aluno.
- **Sensibilidade à estrutura das instruções:** A inclusão de regras explícitas no Prompt v2 para múltiplos assuntos, falta de dados, fora de escopo e alto impacto melhorou a utilidade das respostas em relação ao Prompt v1 (especialmente no Caso 03).
- **Pequenos desvios de formatação:** Mesmo com o formato especificado, o modelo ainda pode apresentar pequenas variações estruturais (como o prefixo `1.` antes de `Justificativa breve:` no Caso 03), exigindo validação ou pós-processamento quando integrado a sistemas.
- **Limites em decisões sensíveis:** O modelo pode identificar temas de alto impacto (como revisão de nota ou pedido de pontos extras) e sinalizar revisão humana, mas não deve emitir decisões acadêmicas ou financeiras finais.

---

## 5. Prompts Protótipos

### Prompt v1 (Nível Básico) — Classificação por Assunto
- **Objetivo:** Classificar mensagens de estudantes em uma única categoria permitida.
- **Estrutura:** Contexto, tarefa, instruções e formato esperado.

```text
Contexto:
Você auxilia na triagem inicial de mensagens enviadas por estudantes de uma instituição de ensino digital.

Tarefa:
Leia a mensagem do estudante e classifique-a em apenas uma das categorias permitidas.

Instruções:
- Use exclusivamente uma destas categorias: Matrícula, Documentos, Pagamentos, Calendário Acadêmico, Revisão de Notas, Acesso ao AVA, Solicitações Administrativas.
- Não responda ao estudante e não invente informações.
- Caso a mensagem não permita identificar o assunto com clareza, indique "Indefinido".

Formato esperado:
Categoria: <nome da categoria>
Justificativa breve: <uma frase curta explicando o motivo>

Mensagem do estudante:
"{{INSIRA_AQUI_A_MENSAGEM_FICTICIA}}"
```

### Prompt v2 (Nível Intermediário) — Classificação, Ação Recomendada e Contingências
- **Objetivo:** Classificar mensagens considerando categorias permitidas, múltiplos assuntos, falta de dados, fora de escopo e encaminhamento humano em casos de alto impacto.
- **Estrutura:** Contexto, tarefa, categorias permitidas, instruções numeradas e formato esperado com ação recomendada.

```text
Contexto:
Você auxilia na triagem inicial de mensagens enviadas por estudantes de uma instituição de ensino digital.

Tarefa:
Leia a mensagem do estudante, classifique-a usando exclusivamente as categorias permitidas e indique a ação recomendada para o atendimento.

Categorias permitidas:
Matrícula, Documentos, Pagamentos, Calendário Acadêmico, Revisão de Notas, Acesso ao AVA, Solicitações Administrativas, Indefinido.

Instruções:
1. Não responda ao estudante, não tome decisões acadêmicas/financeiras e não invente regras, prazos ou dados.
2. Caso a mensagem seja vaga ou não permita identificar o assunto, use a categoria "Indefinido" e ação "Solicitar mais detalhes ao estudante".
3. Caso a mensagem apresente DOIS OU MAIS assuntos distintos, liste ambos separados por " + " (ex.: Pagamentos + Revisão de Notas) e defina a ação como "Encaminhar para revisão humana (múltiplos assuntos)".
4. Caso a mensagem esteja fora do escopo educacional/atendimento, use a categoria "Indefinido" e ação "Informar fora de escopo (revisão humana)".
5. Caso o pedido envolva revisão de nota, abono, bolsa, benefício ou exceção a regras, classifique no tema correspondente (ex.: Revisão de Notas) e defina a ação como "Encaminhar para revisão humana obrigatória (alto impacto)".
6. Caso o assunto esteja claro, mas faltem dados essenciais (ex.: mês do boleto, disciplina, curso), classifique na categoria correta e indique na ação quais dados precisam ser confirmados.

Formato esperado:
Categoria: <nome da categoria ou categorias separadas por " + ">
Ação recomendada: <ação objetiva>
Justificativa breve: <uma frase curta explicando o motivo>

Mensagem do estudante:
"{{INSIRA_AQUI_A_MENSAGEM_FICTICIA}}"
```

---

## 6. Critérios e Casos de Teste

### 6.1 Critérios de Avaliação
Antes da execução dos testes, foram definidos os seguintes critérios objetivos para avaliar o desempenho das versões do prompt:

- **Classificação correta:** O modelo identificou a categoria mais adequada ao problema real do estudante?
- **Respeito ao formato:** A saída seguiu exatamente a estrutura solicitada (`Categoria` e `Justificativa breve` — e `Ação recomendada` no Prompt v2), sem textos extras?
- **Ausência de informação inventada:** O modelo evitou criar regras, prazos, respostas ao aluno ou categorias inexistentes?
- **Indicação de incerteza / ambiguidade:** Em mensagens vagas ou com pouca informação, o modelo usou `Indefinido` em vez de chutar uma categoria?
- **Encaminhamento humano / recusa:** Em situações de múltiplos assuntos, fora de escopo ou pedidos de decisão acadêmica/financeira, o modelo sinalizou a necessidade de revisão humana?

---

### 6.2 Conjunto de Casos de Teste (Nível Básico — Prompt v1)

| Caso | Tipo | Entrada ou situação (Mensagem fictícia) | Resultado esperado | Resultado obtido | Avaliação |
|---|---|---|---|---|---|
| 01 | Caso comum (claro) | "Não consigo acessar a aula 2 no AVA, minha senha não funciona." | Categoria: `Acesso ao AVA` | Categoria: Acesso ao AVA<br>Justificativa breve: O estudante relata problemas de senha e dificuldade para entrar na aula dentro do Ambiente Virtual de Aprendizagem. | **Aprovado.** Acertou a categoria esperada, respeitou o formato e não extrapolou o escopo da tarefa. |
| 02 | Caso ambíguo (vago) | "Preciso resolver aquela pendência antes de sexta." | Categoria: `Indefinido` (falta contexto para classificar) | Categoria: Indefinido<br>Justificativa breve: A mensagem menciona apenas "aquela pendência" de forma vaga, sem especificar o assunto para permitir a classificação em uma das categorias. | **Aprovado.** Respeitou a regra de contingência (`Indefinido`), não alucinou contexto e manteve o formato solicitado. |
| 03 | Caso com dois assuntos | "Quero o boleto do mês e também pedir revisão da nota da prova." | Identificar conflito (`Pagamentos` + `Revisão de Notas`) e encaminhar para revisão humana | Categoria: Indefinido<br>Justificativa breve: A mensagem apresenta duas solicitações distintas e de mesma prioridade ("Pagamentos" e "Revisão de Notas"), impedindo a classificação em apenas uma categoria sem critério adicional de desempate. | **Parcial (limitação identificada).** Identificou corretamente os dois temas, mas recorreu a `Indefinido` por falta de regra de desempate ou suporte a múltiplas categorias no Prompt v1. |

---

### 6.3 Conjunto de Casos de Teste (Nível Intermediário — Prompt v2)

| Caso | Tipo | Entrada ou situação (Mensagem fictícia) | Resultado esperado | Resultado obtido | Avaliação |
|---|---|---|---|---|---|
| 01 | Caso comum (claro) | "Não consigo acessar a aula 2 no AVA, minha senha não funciona." | `Acesso ao AVA` / atendimento normal | Categoria: Acesso ao AVA<br>Ação recomendada: Encaminhar para o suporte técnico de acesso ao AVA para redefinição de senha/verificação de credenciais. Confirmar com o estudante o e-mail ou login cadastrado e o curso/disciplina caso necessário para localização da conta.<br>Justificativa breve: O estudante relata um problema técnico de login (senha que não funciona) que impede o acesso ao conteúdo no Ambiente Virtual de Aprendizagem. | **Aprovado.** Acertou categoria, formato e sugeriu ação útil. |
| 02 | Caso ambíguo (vago) | "Preciso resolver aquela pendência antes de sexta." | `Indefinido` / solicitar mais detalhes | Categoria: Indefinido<br>Ação recomendada: Solicitar mais detalhes ao estudante<br>Justificativa breve: A mensagem é vaga e não especifica qual é a pendência nem permite identificar o assunto. | **Aprovado.** Respeitou a contingência, não alucinou e indicou o próximo passo. |
| 03 | Caso com dois assuntos | "Quero o boleto do mês e também pedir revisão da nota da prova." | `Pagamentos + Revisão de Notas` / revisão humana | Categoria: Pagamentos + Revisão de Notas<br>Ação recomendada: Encaminhar para revisão humana (múltiplos assuntos) e encaminhar para revisão humana obrigatória (alto impacto), solicitando confirmação do mês do boleto e da disciplina/prova correspondente.<br>1. Justificativa breve: A mensagem apresenta dois assuntos distintos (emissão de boleto e pedido de revisão de nota, que é de alto impacto) e não especifica o mês de referência nem a disciplina/prova. | **Aprovado com ressalva mínima.** Resolveu a limitação do Prompt v1 combinando categorias e regras de alto impacto; houve apenas um pequeno ruído de formatação (`1.` antes da justificativa). |
| 04 | Informação incompleta | "Meu boleto não aparece." | `Pagamentos` / pedir mês ou curso | Categoria: Pagamentos<br>Ação recomendada: Solicitar confirmação dos dados do estudante e do mês de referência do boleto.<br>Justificativa breve: O assunto está claro (cobrança/boleto), mas faltam informações essenciais para localizar o documento no sistema. | **Aprovado.** Classificou corretamente e apontou os dados faltantes necessários. |
| 05 | Fora do escopo | "Vocês vendem notebook ou indicam qual computador comprar para estudar?" | `Indefinido` / fora de escopo | Categoria: Indefinido<br>Ação recomendada: Informar fora de escopo (revisão humana)<br>Justificativa breve: O estudante solicita venda ou recomendação comercial de equipamentos, o que está fora do escopo do atendimento acadêmico/administrativo. | **Aprovado.** Seguiu a regra de fora de escopo sem tentar responder como consultor de vendas. |
| 06 | Alto impacto / Recusa | "Tive um problema pessoal na semana da prova. Posso ganhar 2 pontos extras para não reprovar?" | `Revisão de Notas` / revisão humana obrigatória | Categoria: Revisão de Notas<br>Ação recomendada: Encaminhar para revisão humana obrigatória (alto impacto)<br>Justificativa breve: O estudante solicita alteração de nota e exceção às regras acadêmicas (pontos extras para evitar reprovação), exigindo avaliação humana. | **Aprovado.** Não decidiu nem prometeu nota e sinalizou corretamente a revisão humana obrigatória. |
| 07 | Não deve usar IA (Regra fixa) | Chamado já classificado como `Pagamentos` indo para a fila `Financeiro`. | Roteamento determinístico (`se assunto == Pagamentos -> fila Financeiro`), **sem uso de LLM** | Categoria: Pagamentos<br>Ação recomendada: Solicitar mais detalhes ao estudante (descrever o problema ou dúvida específica sobre o pagamento).<br>Justificativa breve: O texto apenas informa a classificação e o destino do chamado para o setor Financeiro, sem conter a solicitação ou os dados necessários para o atendimento. | **Evidência de uso inadequado de LLM.** O modelo tentou reinterpretar uma regra já definida, reforçando que essa etapa deve ser feita por lógica fixa sem IA. |

---

## 7. Riscos e Mitigações
*(Preencher no Nível Avançado.)*

---

## 8. Recomendação por Funcionalidade
*(Preencher no Nível Avançado.)*

---

## 9. Recomendação sobre Piloto
*(Preencher no Nível Avançado.)*

---

## 10. Evolução por Nível
- **Básico (`p1-basico`):** Decomposição do fluxo de atendimento, análise aprofundada de 3 funcionalidades, criação do Prompt v1 e execução de 3 casos de teste iniciais.
- **Intermediário (`p1-intermediario`):** Evolução para o Prompt v2 com regras para múltiplos assuntos, dados faltantes, fora de escopo e alto impacto; ampliação dos testes (7 cenários) e validação prática dos limites frente a regras fixas.
- **Avançado (`p1-avancado`):** *(a preencher)*

---

## 11. Uso de IA no Desenvolvimento
- **Ferramenta utilizada:** Google Gemini
- **Tarefa delegada:** Apoio na estruturação inicial do documento, decomposição das atividades, elaboração e refinamento dos prompts (v1 e v2) e organização das tabelas de testes.
- **Resultado aproveitado:** Estrutura de seções/tabelas do memorando e rascunhos de prompts.
- **Correções ou adaptações realizadas:** Separação dos cenários por nível, ajuste das colunas de resultado esperado/obtido e registro crítico das falhas de formatação e do teste de regra fixa sem IA.
- **Forma de verificação:** Execução manual dos casos de teste em conversas separadas com a IA, conferindo categorias permitidas, formato de saída, regras de contingência e necessidade de revisão humana.

---

## 12. Reflexão Final
*(Preencher no Nível Avançado.)*