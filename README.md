# Análise de Viabilidade de LLMs no Atendimento Educacional

> **Pergunta motriz:** *Esse problema deveria realmente ser resolvido com inteligência artificial?*

Estudo de viabilidade técnica, análise de riscos (LGPD), governança e experimentação controlada de prompts para triagem e suporte estudantil em uma instituição de ensino digital utilizando Grandes Modelos de Linguagem (LLMs).

---

## Resumo do Caso e Objetivo

Uma instituição de ensino digital recebe milhares de mensagens mensais de estudantes sobre temas variados, como matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas.

Com o objetivo de reduzir o tempo de atendimento, a direção avalia adotar Inteligência Artificial para classificar demandas, redigir rascunhos, automatizar respostas simples e apoiar decisões acadêmicas ou financeiras.

O objetivo deste projeto não é construir um sistema autônomo em produção, mas entregar uma **análise técnica fundamentada antes de qualquer desenvolvimento**, respondendo:

- Onde um LLM agrega valor real e supera soluções tradicionais;
- Onde alternativas mais simples — como regras fixas, formulários estruturados, menus ou busca por palavras-chave — são mais seguras, rápidas e econômicas;
- Quais atividades exigem supervisão humana obrigatória;
- Quais decisões não devem ser delegadas à IA devido a riscos éticos, operacionais e de conformidade com a LGPD.

---

## Visão Arquitetural da Triagem Proposta

```text
Mensagem do estudante (texto livre / dados fictícios)
   │
   ▼
[LLM - Prompt v3] ──► Classificação + Ação recomendada + Justificativa breve
   │
   ├── Indefinido / Múltiplos assuntos / Fora de escopo / Alto impacto / Indução
   │       └──► Revisão humana obrigatória
   │
   └── Categoria simples (ex.: Pagamentos)
           └──► [Regra fixa determinística, SEM IA] ──► Fila correspondente (ex.: Financeiro)
```

---

## Artefatos Principais da Entrega

- **[Memorando Técnico Completo (`MEMORANDO_TECNICO.md`)](./MEMORANDO_TECNICO.md)** — Documento principal com decomposição do problema, análise de funcionalidades, limitações de LLMs, evolução dos prompts (`v1`, `v2` e `v3`), critérios e casos de teste (01 a 08), riscos/LGPD e mitigação, recomendações por funcionalidade, plano de piloto, histórico por nível, uso de IA e reflexão final.
- **[Vídeo de Apresentação Executiva (YouTube)]([INSIRA_AQUI_O_LINK_DO_YOUTUBE])** — Apresentação objetiva cobrindo o problema, comparação com soluções sem IA, experimentos, falhas observadas e decisão final.

---

## Estrutura do Repositório

```text
viabilidade-llm-atendimento-educacional/
├── prompts/
│   ├── prompt_v1_basico.md
│   ├── prompt_v2_intermediario.md
│   └── prompt_v3_refinado.md
├── testes/
│   ├── casos_de_teste.md
│   └── resultados_experimentos.md
├── .gitignore
├── LICENSE
├── README.md
└── MEMORANDO_TECNICO.md
```

*Caso você mantenha arquivos auxiliares no repositório, como `casos_de_teste.md`, `prompts/` ou `testes/`, atualize a árvore acima para refletir exatamente os arquivos presentes no seu commit final.*

---

## Ferramentas Utilizadas

- **Modelo de linguagem / apoio à análise e testes:** Google Gemini (utilizado exclusivamente com dados fictícios).
- **Controle de versão e publicação:** Git e GitHub (repositório público com tags/releases `p1-basico`, `p1-intermediario` e `p1-avancado`).
- **Documentação:** Markdown (`.md`).
- **Gravação de vídeo:** Clipchamp.

---

## Como Reproduzir os Experimentos

Todos os testes foram conduzidos exclusivamente com mensagens fictícias, sem exposição de dados pessoais, acadêmicos ou financeiros reais.

1. Abra o arquivo [MEMORANDO_TECNICO.md](./MEMORANDO_TECNICO.md) e localize a versão desejada na seção **5. Prompts Protótipos** (`Prompt v1`, `Prompt v2` ou `Prompt v3`).
2. Copie o texto do prompt e insira-o em uma conversa limpa com o modelo de linguagem escolhido, substituindo o marcador da mensagem fictícia pelo cenário de teste.
3. Execute os cenários descritos na seção **6. Critérios e Casos de Teste** (incluindo casos claros, vagos, múltiplos assuntos, dados incompletos, fora de escopo, roteamento por regra fixa e tentativa de indução).
4. Compare cada resposta com os critérios da seção **6.1** (categoria permitida, aderência ao formato, ausência de informação inventada, tratamento de ambiguidade/múltiplos assuntos e sinalização de revisão humana).

---

## Evolução Incremental (Tags / Releases)

O histórico do repositório organiza o progresso do projeto em três marcos:

- **`p1-basico`:** Decomposição inicial do atendimento, análise de três funcionalidades, criação do `Prompt v1` e execução dos primeiros casos de teste.
- **`p1-intermediario`:** Evolução para o `Prompt v2` com contingências (múltiplos assuntos, dados faltantes, fora de escopo e alto impacto), ampliação dos testes e evidência prática sobre regra fixa de encaminhamento (Caso 07).
- **`p1-avancado`:** Refinamento para o `Prompt v3`, validação de múltiplos assuntos e tentativa de indução (Casos 03 e 08), matriz de riscos/LGPD e mitigação, recomendações por funcionalidade, desenho de piloto com metas iniciais de calibração e reflexão final.

---

## Autor

**Mickaelly da Silva Costa**

- **LinkedIn:** [Mickaelly Silva](https://www.linkedin.com/in/mickaellys/)
- **GitHub:** [Mickaellysilva](https://github.com/Mickaellysilva)
- **Repositório:** `[INSIRA_AQUI_O_LINK_DO_REPOSITORIO_GITHUB]`

---

Projeto desenvolvido como análise técnica de viabilidade, engenharia de prompts e governança aplicada à Inteligência Artificial.
