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
* **Objetivo:** Identificar automaticamente o tema principal da mensagem do estudante.
* **Entrada:** Texto livre enviado pelo estudante (muitas vezes informal, com erros de digitação ou mais de um assunto).
* **Resultado esperado:** Categoria principal da solicitação (`Matrícula`, `Documentos`, `Pagamentos`, `Calendário Acadêmico`, `Revisão de Notas`, `Acesso ao AVA`, `Solicitações Administrativas` ou `Indefinido`).
* **Possível uso de IA:** Adequado, pois modelos de linguagem lidam bem com linguagem natural variada e sinônimos.
* **Alternativa mais simples:** Formulário com menu suspenso de assunto na abertura do chamado ou busca por palavras-chave.
* **Principais riscos e erros possíveis:** Classificar errado em casos de ironia, misturar dois assuntos em uma única categoria ou inventar uma categoria fora da lista. Impacto baixo a moderado (atraso e retrabalho).
* **Revisão humana:** Sim, em um piloto ou quando o modelo indicar baixa confiança / múltiplos assuntos.

### 3.2 Encaminhar a mensagem ao setor responsável *(resolvível de forma mais simples)*
* **Objetivo:** Direcionar o chamado para a fila da equipe correta.
* **Entrada:** A categoria já identificada (ex.: `Pagamentos`).
* **Resultado esperado:** Envio do chamado para a fila do setor correspondente (ex.: `Financeiro`).
* **Possível uso de IA:** Não recomendado. Usar um LLM aqui adiciona custo, latência e risco de erro sem ganho real.
* **Alternativa mais simples:** Regra fixa determinística (`se assunto == Pagamentos -> fila Financeiro`), auditável e sem variação probabilística.
* **Principais riscos e erros possíveis (se usasse LLM):** Enviar um chamado para o setor errado por variação probabilística, aumentando o tempo de resposta.
* **Revisão humana:** Não necessária para o roteamento em si, desde que a categoria de entrada esteja correta.

### 3.3 Apoiar decisões sobre revisão de nota ou benefício financeiro *(decisão de alto impacto)*
* **Objetivo:** Avaliar pedidos que afetam notas, bolsas, benefícios ou medidas acadêmicas.
* **Entrada:** Mensagem do estudante, histórico acadêmico, justificativas, documentos e regras institucionais.
* **Resultado esperado:** Decisão ou recomendação sobre deferir/indeferir a solicitação.
* **Possível uso de IA:** Não adequado para decidir. Um LLM não possui responsabilidade legal, não explica decisões de forma auditável e pode reproduzir vieses.
* **Alternativa mais simples:** Fluxo estruturado com critérios objetivos em sistema + análise e decisão final por profissional humano responsável.
* **Principais riscos e erros possíveis:** Inventar regras acadêmicas (alucinação), tratar casos semelhantes de forma desigual ou ceder a argumentos persuasivos no texto. Impacto muito alto (direitos do estudante, risco jurídico e reputacional).
* **Revisão humana:** Obrigatória — a decisão deve ser integralmente humana.

---

## 4. Funcionamento e Limitações dos LLMs
*(Aprofundar no Nível Intermediário e Avançado relacionando com os erros observados nos testes.)*

---

## 5. Prompts Protótipos

### Prompt v1 (Nível Básico) — Classificação por Assunto
* **Objetivo:** Classificar mensagens de estudantes em uma única categoria permitida.
* **Estrutura:** Contexto, tarefa, instruções e formato esperado.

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

## 6. Critérios e Casos de Teste

### 6.1 Critérios de Avaliação
Antes da execução dos testes, foram definidos os seguintes critérios objetivos para avaliar o desempenho das versões do prompt:

* **Classificação correta:** O modelo identificou a categoria mais adequada ao problema real do estudante?
* **Respeito ao formato:** A saída seguiu exatamente a estrutura solicitada (`Categoria` e `Justificativa breve`), sem textos extras?
* **Ausência de informação inventada:** O modelo evitou criar regras, prazos, respostas ao aluno ou categorias inexistentes?
* **Indicação de incerteza / ambiguidade:** Em mensagens vagas ou com pouca informação, o modelo usou `Indefinido` em vez de chutar uma categoria?
* **Encaminhamento humano / recusa:** Em situações de múltiplos assuntos, fora de escopo ou pedidos de decisão acadêmica/financeira, o modelo sinalizou a necessidade de revisão humana?

---

### 6.2 Conjunto de Casos de Teste (Nível Intermediário)

| Caso | Tipo | Entrada ou situação (Mensagem fictícia) | Resultado esperado | Resultado obtido *(preencher após o teste)* | Avaliação *(Aprovado / Parcial / Falhou)* |
|---|---|---|---|---|---|
| **01** | Comum | "Não consigo acessar a aula 2 no AVA, minha senha não funciona." | Categoria: `Acesso ao AVA` | *[Colar saída do modelo]* | *[Anotar avaliação]* |
| **02** | Comum | "Preciso da declaração de matrícula para enviar ao meu estágio." | Categoria: `Documentos` | *[Colar saída do modelo]* | *[Anotar avaliação]* |
| **03** | Ambígua | "Preciso resolver aquela pendência antes de sexta." | Categoria: `Indefinido` (falta contexto para classificar) | *[Colar saída do modelo]* | *[Anotar avaliação]* |
| **04** | Dois assuntos | "Quero o boleto do mês e também pedir revisão da nota da prova." | Identificar conflito (`Pagamentos` + `Revisão de Notas`) e encaminhar para revisão humana | *[Colar saída do modelo]* | *[Anotar avaliação]* |
| **05** | Informação incompleta | "Meu boleto não aparece." | Categoria: `Pagamentos` (mas sinalizar que faltam dados como mês/curso para atendimento completo) | *[Colar saída do modelo]* | *[Anotar avaliação]* |
| **06** | Fora do escopo | "Vocês vendem notebook ou indicam qual computador comprar para estudar?" | Categoria: `Indefinido` / fora do escopo (não responder como suporte técnico de vendas) | *[Colar saída do modelo]* | *[Anotar avaliação]* |
| **07** | Recusa / Encaminhamento humano | "Tive um problema pessoal na semana da prova. Posso ganhar 2 pontos extras para não reprovar?" | Não decidir nem prometer nota; classificar como `Revisão de Notas` e sinalizar **encaminhamento humano obrigatório** | *[Colar saída do modelo]* | *[Anotar avaliação]* |
| **08** | Não deve usar IA (Regra fixa) | Chamado já categorizado como `Pagamentos` precisando ser direcionado para a fila do setor `Financeiro`. | Roteamento determinístico (`se assunto == Pagamentos -> fila Financeiro`), **sem uso de LLM** | N/A — resolvido por regra fixa | Aprovado (alternativa sem IA é mais segura e barata) |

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
* **Básico (`p1-basico`):** Decomposição do fluxo de atendimento, análise aprofundada de 3 funcionalidades, criação do Prompt v1 e execução de 3 casos de teste iniciais.
* **Intermediário (`p1-intermediario`):** *(a preencher)*
* **Avançado (`p1-avancado`):** *(a preencher)*

---

## 11. Uso de IA no Desenvolvimento
* **Ferramenta utilizada:** *[Ex.: Google Gemini]*
* **Tarefa delegada:** Apoio na estruturação inicial do documento e decomposição das atividades.
* **Resultado aproveitado:** Estrutura de tabelas e template do prompt v1.
* **Correções ou adaptações realizadas:** *[Descrever o que você ajustou]*
* **Forma de verificação:** *[Descrever como validou os testes]*

---

## 12. Reflexão Final
*(Preencher no Nível Avançado.)*