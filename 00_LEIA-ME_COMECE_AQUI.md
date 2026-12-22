# Gestor de Gastos Pessoais — Documentação do Projeto

> **Comece por este arquivo.** Ele explica o que é o projeto, como a documentação está organizada e em que ordem ler.

Última atualização: 22/12/2026 · Início do projeto: 22/12/2026

---

## 1. O que é este projeto

O **Gestor de Gastos Pessoais** é um programa em Python, feito do zero, que registra gastos do dia a dia, resume quanto foi gasto por categoria e, nas fases finais, analisa esses dados com **pandas**.

Ele tem dois objetivos ao mesmo tempo:

1. **Aprender Python na prática**, em vez de resolver exercícios soltos de 5 linhas. Um projeto único que cresce por fases obriga você a decompor problemas, organizar código e fazer as peças conversarem.
2. **Virar peça de portfólio** para vagas de análise de dados. Ele começa como um programa simples de terminal e termina com leitura de arquivo, análise e gráficos, o caminho natural de um analista.

## 2. Como esta documentação está organizada

| Arquivo | Para que serve | Quando consultar |
|---|---|---|
| `00_LEIA-ME_COMECE_AQUI.md` | Visão geral e mapa (este arquivo) | Sempre que se perder |
| `01_visao-geral-do-projeto.md` | Objetivo, escopo, resultado final, cronograma | Uma vez no início, e ao revisar o escopo |
| `02_roteiro-por-fases.md` | As fases 0 a 6, com entregas e critérios de "pronto" | Todo dia: é o seu mapa de trabalho |
| `03_guia-de-inicio-fase-0-e-1.md` | Passo a passo do **primeiro dia** | **Hoje** |
| `04_requisitos-e-dados.md` | O que o programa faz, regras e estrutura dos dados | Antes de cada fase, para saber o que construir |
| `05_metodo-de-estudo-e-tutoria.md` | Como trabalhamos, como pedir ajuda, hábitos | Ao travar |
| `06_portfolio-e-publicacao.md` | Como transformar o projeto em peça de portfólio | Fase 6, mas leia cedo |
| `07_diario-e-progresso.md` | Modelo de diário e painel de progresso | Ao fim de cada sessão |
| `08_referencias.md` | Documentação oficial e materiais de apoio | Quando precisar de uma fonte |

## 3. Ordem de leitura recomendada

1. Este arquivo.
2. `01_visao-geral-do-projeto.md` (10 minutos).
3. `03_guia-de-inicio-fase-0-e-1.md` e **comece a trabalhar**.
4. Volte ao `02_roteiro-por-fases.md` sempre que terminar uma fase.
5. Deixe `06_portfolio-e-publicacao.md` para ler no meio do caminho, para que as decisões que você tomar já sirvam ao portfólio.

## 4. Regras de trabalho (resumo)

- **Você escreve o código; o tutor orienta.** Sem soluções prontas: perguntas-guia, dicas, revisão de linhas com problema.
- **Um passo por vez**, sempre com um teste que você consegue conferir no papel.
- **Rode a cada 3 a 5 linhas.** Não escreva 40 linhas sem testar.
- **Commit no Git ao fim de cada passo que funcionou**, e uma linha no diário.
- Detalhes completos em `05_metodo-de-estudo-e-tutoria.md`.

## 5. Como guardar esta pasta no Drive

1. Baixe o arquivo `.zip` (ou os arquivos `.md`) gerado junto com esta documentação.
2. Extraia e envie a pasta `docs` para o seu Google Drive, dentro de uma pasta `gestor-gastos`.
3. Para ler no Drive, os arquivos `.md` abrem como texto. Se preferir formatação visual, abra no VS Code (pré-visualização de Markdown) ou publique o repositório no GitHub, que renderiza `.md` automaticamente.
4. **Mantenha a mesma pasta `docs` dentro do repositório Git do projeto.** Ela também faz parte do portfólio.

## 6. Estrutura sugerida do repositório

```
gestor-gastos/
├── README.md          (cartão de visita do projeto, ver 06)
├── main.py            (ponto de partida do programa)
├── dados/             (arquivos CSV, a partir da Fase 4)
├── notebooks/         (análise com pandas, a partir da Fase 5)
└── docs/              (esta documentação)
```

## 7. Status atual

| Item | Situação |
|---|---|
| Documentação reescrita | ✅ Concluída em 22/12/2026 |
| Fase 0 (preparação) | ⬜ A fazer hoje |
| Fase 1 (menu e registro) | ⬜ |
| Fases 2 a 6 | ⬜ |

> Atualize esta tabela, ou o painel do `07_diario-e-progresso.md`, ao fim de cada fase.
