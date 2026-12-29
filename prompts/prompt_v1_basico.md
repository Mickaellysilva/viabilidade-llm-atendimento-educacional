
# Prompt v1 — Nível Básico (p0-basico)

---

## Objetivo

Classificar mensagens de estudantes em uma única categoria permitida, identificando o assunto principal da solicitação.

---

## Template do Prompt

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
