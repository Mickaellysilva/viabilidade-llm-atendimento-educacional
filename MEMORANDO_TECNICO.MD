# Memorando Técnico — Análise de Viabilidade de LLMs no Atendimento Educacional

> **Status:** Em construção (Nível Básico — `p1-basico`)  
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
*(Aprofundar no Nível Intermediário e Avançado relacionando com os erros observados nos testes.)*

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

---

## 6. Critérios e Casos de Teste

### 6.1 Critérios de Avaliação
Antes da execução dos testes, foram definidos os seguintes critérios objetivos para avaliar o desempenho das versões do prompt:

- **Classificação correta:** O modelo identificou a categoria mais adequada ao problema real do estudante?
- **Respeito ao formato:** A saída seguiu exatamente a estrutura solicitada (`Categoria` e `Justificativa breve`), sem textos extras?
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
- **Intermediário (`p1-intermediario`):** *(a preencher)*
- **Avançado (`p1-avancado`):** *(a preencher)*

---

## 11. Uso de IA no Desenvolvimento
- **Ferramenta utilizada:** Google Gemini
- **Tarefa delegada:** Apoio na estruturação inicial do documento, decomposição das atividades e revisão da tabela de testes.
- **Resultado aproveitado:** Estrutura de seções/tabelas do memorando.
- **Correções ou adaptações realizadas:** Remoção dos casos do Nível Intermediário que estavam misturados na tabela do Nível Básico e ajuste das colunas de resultado esperado/obtido.
- **Forma de verificação:** Execução manual dos 3 casos de teste em conversas separadas com a IA, conferindo se a saída respeitava a lista de categorias permitidas, o formato solicitado e a regra de contingência (`Indefinido`).

---

## 12. Reflexão Final
*(Preencher no Nível Avançado.)*