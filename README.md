# Prompts Library

Biblioteca de prompts e squads de agentes especializados para uso em projetos de IA — construída e refinada ao longo de operações reais.

## Sobre

Coleção de prompts, sistemas de agentes e frameworks testados em produção. Não é teoria — cada prompt aqui foi usado em situações reais de negócio.

## Estrutura

```
prompts-library/
├── squads/                    ← times de agentes por especialidade
│   ├── advisory-board/        ← conselheiros (Munger, Dalio, Thiel...)
│   ├── copy-squad/            ← copywriting (Ogilvy, Halbert, Brunson...)
│   ├── hormozi-squad/         ← framework de oferta e escala (Hormozi)
│   ├── brand-squad/           ← estratégia e identidade de marca
│   ├── c-level-squad/         ← executivos (CMO, CTO, COO...)
│   ├── storytelling/          ← narrativa (Campbell, Brunson...)
│   ├── traffic-masters/       ← tráfego pago (Meta Ads, Google Ads)
│   └── data-squad/            ← dados, analytics e relatórios
│
├── agents/                    ← agentes especializados individuais
│   ├── qualificacao-leads/    ← qualificação de leads via WhatsApp
│   ├── briefing-criativo/     ← extração de briefing para criativos
│   ├── roteiros-conteudo/     ← geração de roteiros para vídeo/texto
│   └── analise-atendimento/   ← análise de conversas e insights
│
└── frameworks/                ← estruturas reutilizáveis
    ├── system-prompts/        ← bases para construção de agentes
    ├── chain-of-thought/      ← raciocínio estruturado
    └── output-formats/        ← formatos de saída padronizados
```

## Squads

### Advisory Board
Conselheiros que analisam decisões de negócio com perspectivas distintas. Cada agente representa o raciocínio de um pensador reconhecido (Munger, Dalio, Thiel, Buffett).

### Copy Squad
Time de copywriters baseados nos frameworks dos maiores nomes da publicidade. Gera headlines, emails, VSLs e sequências de venda.

### Hormozi Squad
Aplicação prática do framework de Alex Hormozi: construção de oferta irresistível, geração de leads, escala de receita.

### C-Level Squad
Executivos virtuais (CMO, CTO, COO, CFO) que analisam decisões pela perspectiva de cada área da empresa.

## Como usar

Cada prompt está documentado com:
- **Contexto** — quando usar
- **Input esperado** — o que você precisa fornecer
- **Output** — o que o agente entrega
- **Variações** — adaptações para casos específicos

## Princípios de construção

1. Agentes com personalidade e perspectiva definidas performam melhor que agentes genéricos
2. Output estruturado (JSON, markdown, templates) é mais fácil de integrar em automações
3. Prompts de sistema longos e detalhados reduzem alucinações em domínios específicos
4. Chains de agentes especialistas superam agentes generalistas em tarefas complexas

---

Construído por [Matheus Domingos](https://github.com/mtdomingos79-cyber) — AI Product Operator
