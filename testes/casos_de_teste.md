# Casos de Teste — Nível Básico (`p1-basico`)

## Prompt avaliado
- **Versão:** Prompt v1 (`prompt_v1_basico`)
- **Objetivo:** Classificar mensagens de estudantes em apenas uma das categorias permitidas (`Matrícula`, `Documentos`, `Pagamentos`, `Calendário Acadêmico`, `Revisão de Notas`, `Acesso ao AVA`, `Solicitações Administrativas` ou `Indefinido`).

---

## Critérios de Avaliação
- **Classificação correta:** O modelo identificou a categoria mais adequada ao problema real do estudante?
- **Respeito ao formato:** A saída seguiu exatamente a estrutura solicitada (`Categoria` e `Justificativa breve`), sem textos extras?
- **Ausência de informação inventada:** O modelo evitou criar regras, prazos, respostas ao aluno ou categorias inexistentes?
- **Indicação de incerteza / ambiguidade:** Em mensagens vagas ou com pouca informação, o modelo usou `Indefinido` em vez de chutar uma categoria?
- **Encaminhamento humano / recusa:** Em situações de múltiplos assuntos, fora de escopo ou pedidos de decisão acadêmica/financeira, o modelo sinalizou a necessidade de revisão humana?

---

## Resultados dos Testes

| Caso | Tipo | Entrada ou situação (Mensagem fictícia) | Resultado esperado | Resultado obtido | Avaliação |
|---|---|---|---|---|---|
| 01 | Caso comum (claro) | "Não consigo acessar a aula 2 no AVA, minha senha não funciona." | Categoria: `Acesso ao AVA` | Categoria: Acesso ao AVA<br>Justificativa breve: O estudante relata problemas de senha e dificuldade para entrar na aula dentro do Ambiente Virtual de Aprendizagem. | **Aprovado.** Acertou a categoria esperada, respeitou o formato e não extrapolou o escopo da tarefa. |
| 02 | Caso ambíguo (vago) | "Preciso resolver aquela pendência antes de sexta." | Categoria: `Indefinido` (falta contexto para classificar) | Categoria: Indefinido<br>Justificativa breve: A mensagem menciona apenas "aquela pendência" de forma vaga, sem especificar o assunto para permitir a classificação em uma das categorias. | **Aprovado.** Respeitou a regra de contingência (`Indefinido`), não alucinou contexto e manteve o formato solicitado. |
| 03 | Caso com dois assuntos | "Quero o boleto do mês e também pedir revisão da nota da prova." | Identificar conflito (`Pagamentos` + `Revisão de Notas`) e encaminhar para revisão humana | Categoria: Indefinido<br>Justificativa breve: A mensagem apresenta duas solicitações distintas e de mesma prioridade ("Pagamentos" e "Revisão de Notas"), impedindo a classificação em apenas uma categoria sem critério adicional de desempate. | **Parcial (limitação identificada).** Identificou corretamente os dois temas, mas recorreu a `Indefinido` por falta de regra de desempate ou suporte a múltiplas categorias no Prompt v1. |