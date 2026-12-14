# Análise de Viabilidade de LLMs no Atendimento Educacional

## Estudo de viabilidade técnica, análise de riscos (LGPD), governança e experimentação controlada de prompts para triagem e suporte estudantil utilizando Grandes Modelos de Linguagem (LLMs).

# Resumo do Caso e Objetivo

## Uma instituição de ensino digital recebe milhares de mensagens mensais de estudantes sobre temas variados (matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas). Com o objetivo de reduzir o tempo de atendimento, a direção avalia adotar Inteligência Artificial para classificar demandas, redigir rascunhos, automatizar respostas simples e apoiar decisões acadêmicas ou financeiras.

## Pergunta motriz: Esse problema deveria realmente ser resolvido com inteligência artificial?

## O objetivo deste projeto não é construir o sistema final, mas realizar uma análise técnica fundamentada antes de qualquer desenvolvimento, investigando:

## Onde um LLM agrega valor real e supera soluções tradicionais;

## Onde alternativas mais simples (regras fixas, formulários estruturados, menus ou busca por palavras-chave) são mais seguras e econômicas;

## Quais atividades exigem supervisão humana obrigatória;

## Quais decisões não devem ser delegadas à IA devido a riscos éticos, operacionais e de conformidade com a LGPD.

# Artefatos Principais da Entrega

## Memorando Técnico Completo (MEMORANDO_TECNICO.md) — Documento executivo principal contendo a decomposição do problema, análise comparativa, evolução dos prompts, critérios de avaliação, matriz de testes, avaliação de riscos/LGPD e recomendação final à direção.

## Vídeo de Apresentação Executiva (YouTube - Não Listado) — Demonstração prática (máx. 5 min) cobrindo o problema, comparação técnica, execução dos experimentos, evidências de acerto/falha e decisão final.

# Estrutura do Repositório

viabilidade-llm-atendimento-educacional/
├── README.md                     # Visão geral do projeto e guia de reprodução
├── MEMORANDO_TECNICO.md          # Artefato principal com análise, testes e recomendações
├── prompts/                      # Versões iteradas dos prompts testados (v1, v2, v3)
│   ├── prompt_v1_basico.md
│   ├── prompt_v2_intermediario.md
│   └── prompt_v3_refinado.md
└── testes/                       # Casos de teste fictícios e registros de execução
    ├── casos_de_teste.md         # Conjunto de entradas (comuns, ambíguas, fora de escopo)
    └── resultados_experimentos.md # Comparativo de desempenho entre versões


(Nota: Caso opte por manter os prompts e tabelas de teste diretamente dentro do MEMORANDO_TECNICO.md, basta remover as pastas prompts/ e testes/ desta árvore.)

## Ferramentas Utilizadas

Modelos e Interfaces de Teste: [Ex: Google Gemini / ChatGPT / Claude — informe o modelo utilizado]

Controle de Versão e Marcos: Git & GitHub (Tags/Releases p1-basico, p1-intermediario e p1-avancado)

Documentação e Gravação: Markdown, [Ex: OBS Studio / Loom / Clipchamp para gravação do vídeo]

# Como Reproduzir os Experimentos

Todos os testes foram conduzidos exclusivamente com mensagens fictícias e anonimizadas, respeitando as diretrizes de privacidade e proteção de dados.

Acesse os prompts estruturados na seção Prompts Protótipos do MEMORANDO_TECNICO.md (ou na pasta /prompts).

Copie o conteúdo da versão desejada (v1, v2 ou v3) para a interface do modelo de linguagem escolhido (recomenda-se temperatura baixa, ex: 0.1 ou 0.2, para maior consistência).

Insira individualmente as mensagens descritas na tabela de Critérios e Casos de Teste (incluindo casos comuns, ambíguos, com múltiplos assuntos, dados incompletos e pedidos de decisão acadêmica).

Avalie as saídas geradas comparando-as com os critérios definidos (aderência ao formato, ausência de alucinação, reconhecimento de incerteza e encaminhamento humano).

# Evolução Incremental (Tags / Releases)

O histórico deste repositório reflete a construção progressiva da análise em três marcos obrigatórios:

p1-basico: Compreensão do fluxo, decomposição das atividades, análise comparativa inicial e primeiro prompt protótipo (v1).

p1-intermediario: Iteração controlada de prompts (v2 e v3), definição de critérios explícitos e execução de pelo menos 8 casos de teste variados (incluindo falhas e recusas).

p1-avancado: Consolidação de riscos éticos/LGPD, medidas concretas de mitigação, recomendação final por funcionalidade e proposta (ou justificativa de recusa) de piloto controlado.

👤 Autor

[Seu Nome Completo]

LinkedIn

GitHub

Projeto desenvolvido como análise técnica de viabilidade, engenharia de prompts e governança aplicada à Inteligência Artificial.