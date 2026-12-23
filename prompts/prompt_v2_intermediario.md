# Prompt v2 — Nível Intermediário (`p1-intermediario`)

## Objetivo
Classificar mensagens de estudantes considerando categorias permitidas, múltiplos assuntos, falta de dados, fora de escopo e encaminhamento humano em casos de alto impacto.

## Template do Prompt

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