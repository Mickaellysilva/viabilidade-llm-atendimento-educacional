# Análise de Viabilidade de LLMs no Atendimento Educacional

Estudo de viabilidade técnica, análise de riscos (LGPD), governança e experimentação controlada de prompts para triagem e suporte estudantil utilizando Grandes Modelos de Linguagem (LLMs).

---

##  Resumo do Caso e Objetivo

Uma instituição de ensino digital recebe milhares de mensagens mensais de estudantes sobre temas variados, como matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas.

Com o objetivo de reduzir o tempo de atendimento, a direção avalia adotar Inteligência Artificial para classificar demandas, redigir rascunhos, automatizar respostas simples e apoiar decisões acadêmicas ou financeiras.

**Pergunta motriz:** Esse problema deveria realmente ser resolvido com inteligência artificial?

O objetivo deste projeto não é construir o sistema final, mas realizar uma análise técnica fundamentada antes de qualquer desenvolvimento, investigando:

- Onde um LLM agrega valor real e supera soluções tradicionais;
- Onde alternativas mais simples, como regras fixas, formulários estruturados, menus ou busca por palavras-chave, são mais seguras e econômicas;
- Quais atividades exigem supervisão humana obrigatória;
- Quais decisões não devem ser delegadas à IA devido a riscos éticos, operacionais e de conformidade com a LGPD.

---

## Artefatos Principais da Entrega

-  [Memorando Técnico Completo (`MEMORANDO_TECNICO.md`)](./MEMORANDO_TECNICO.md) — Documento executivo principal contendo a decomposição do problema, análise comparativa, evolução dos prompts, critérios de avaliação, matriz de testes, avaliação de riscos/LGPD e recomendação final à direção.
-  [Vídeo de Apresentação Executiva (YouTube - Não Listado)]([INSIRA_AQUI_O_LINK_DO_YOUTUBE]) — Demonstração prática de até 5 minutos, cobrindo o problema, comparação técnica, execução dos experimentos, evidências de acerto e falha e decisão final.

---

##  Estrutura do Repositório

```text
viabilidade-llm-atendimento-educacional/
├── README.md
├── MEMORANDO_TECNICO.md
├── prompts/
│   ├── prompt_v1_basico.md
│   ├── prompt_v2_intermediario.md
│   └── prompt_v3_refinado.md
└── testes/
    ├── casos_de_teste.md
    └── resultados_experimentos.md
```

Nota: Caso os prompts e as tabelas de teste sejam mantidos diretamente no `MEMORANDO_TECNICO.md`, as pastas `prompts/` e `testes/` poderão ser removidas.

---

##  Ferramentas Utilizadas

- Modelos e interfaces de teste: Google Gemini, ChatGPT ou Claude (informar os modelos efetivamente utilizados).
- Controle de versão: Git e GitHub, com utilização de tags/releases (`p1-basico`, `p1-intermediario` e `p1-avancado`).
- Documentação: Markdown.
- Gravação do vídeo: OBS Studio, Loom ou Clipchamp.

---

##  Como Reproduzir os Experimentos

Todos os testes foram conduzidos exclusivamente com mensagens fictícias e anonimizadas, respeitando as diretrizes de privacidade e proteção de dados.

1. Acesse os prompts estruturados na seção Prompts Protótipos do `MEMORANDO_TECNICO.md` ou na pasta `/prompts`.
2. Copie o conteúdo da versão desejada (`v1`, `v2` ou `v3`) para a interface do modelo de linguagem escolhido. Recomenda-se utilizar uma temperatura baixa, como `0.1` ou `0.2`, para maior consistência.
3. Insira individualmente as mensagens descritas na tabela de Critérios e Casos de Teste, incluindo casos comuns, ambíguos, com múltiplos assuntos, dados incompletos e pedidos de decisão acadêmica.
4. Avalie as saídas geradas comparando-as com os critérios definidos, considerando aderência ao formato, ausência de alucinação, reconhecimento de incerteza e encaminhamento humano.

---

##  Evolução Incremental (Tags / Releases)

O histórico deste repositório reflete a construção progressiva da análise em três marcos:

- `p1-basico`: Compreensão do fluxo, decomposição das atividades, análise comparativa inicial e primeiro prompt protótipo (`v1`).
- `p1-intermediario`: Iteração controlada de prompts (`v2` e `v3`), definição de critérios explícitos e execução de pelo menos 8 casos de teste variados, incluindo falhas e recusas.
- `p1-avancado`: Consolidação de riscos éticos/LGPD, medidas concretas de mitigação, recomendação final por funcionalidade e proposta ou justificativa de recusa de um piloto controlado.

---

##  Autor

[Mickaelly da Silva Costa]

- LinkedIn: [Mickaelly silva]([https://www.linkedin.com/in/mickaellys/)
- GitHub: [Mickaellysilva](https://github.com/Mickaellysilva)

---

Projeto desenvolvido como análise técnica de viabilidade, engenharia de prompts e governança aplicada à Inteligência Artificial.
