# 01 · Visão geral do projeto

## Objetivo

Construir, em fases, um **gestor de gastos pessoais** em Python que:

1. registra gastos pelo terminal;
2. resume os gastos por categoria;
3. salva e carrega os dados em arquivo;
4. permite analisar os dados com pandas e gráficos.

## Por que este projeto

- **Domínio que todo mundo entende.** Dinheiro e categorias dispensam explicação, então o foco fica na programação.
- **Cresce naturalmente.** Cada fase acrescenta um conceito novo sem reescrever tudo.
- **Termina em análise de dados**, que é a área de carreira buscada: o último passo usa o mesmo CSV que o programa gera.
- **Mostra evolução no portfólio.** Um histórico de commits que vai do menu simples até a análise conta uma boa história de aprendizado.

## Escopo

### O que o projeto inclui

- Menu interativo no terminal.
- Registro, listagem e resumo de gastos.
- Validação de entradas (texto no lugar de número, vírgula decimal, valores negativos).
- Persistência em arquivo CSV.
- Análise exploratória com pandas e pelo menos um gráfico.
- Documentação e README de portfólio.

### O que o projeto **não** inclui (por enquanto)

- Interface gráfica ou web.
- Contas de usuário, login ou sincronização na nuvem.
- Integração com bancos ou importação automática de extratos.
- Receitas e orçamento mensal (podem virar extensões depois da Fase 6).

> Manter o escopo pequeno é uma decisão de projeto, não uma limitação. Um projeto **terminado** e bem documentado vale mais que um grande e incompleto.

## Funcionalidades finais (visão do usuário)

| Funcionalidade | Fase |
|---|---|
| Menu que repete até o usuário sair | 1 |
| Registrar gasto (valor, categoria, descrição, data) | 1 |
| Listar todos os gastos | 1 |
| Total geral, total por categoria, maior gasto, média | 2 |
| Entradas inválidas não derrubam o programa | 3 |
| Salvar e carregar dados de um CSV | 4 |
| Notebook com perguntas respondidas e gráfico | 5 |
| README, prints e repositório publicado | 6 |

## Ferramentas

| Ferramenta | Uso |
|---|---|
| Python 3 | Linguagem do projeto |
| Editor (VS Code ou PyCharm) | Escrever e rodar o código |
| Git e GitHub | Versionamento e portfólio |
| Módulos `csv` e `pathlib` | Arquivos |
| pandas e matplotlib | Análise e gráficos (Fase 5) |
| JupyterLab (ou notebook no editor) | Notebook de análise |
| SQLite (opcional) | Extensão após a Fase 6 |

## Resultado final esperado

Ao concluir, você terá:

- um repositório no GitHub com histórico de commits por fase;
- um programa de terminal funcional e testado;
- um notebook de análise respondendo perguntas de negócio;
- um README com prints, instruções de uso e aprendizados;
- esta pasta `docs` como prova de planejamento e método.

## Critérios de sucesso

1. Outra pessoa consegue **rodar o projeto seguindo só o README**.
2. Nenhuma entrada inválida derruba o programa.
3. Os totais do programa **batem** com contas feitas à mão.
4. Você consegue **explicar com suas palavras** cada parte do código (teste: explicar em voz alta, no método Feynman).

## Cronograma

Ritmo estimado: cerca de **1 semana por fase**, ajustável.

| Fase | Tema | Duração estimada |
|---|---|---|
| 0 | Preparação | 1 dia |
| 1 | Menu e registro | 1 semana |
| 2 | Resumo | 1 semana |
| 3 | Funções e robustez | 1 a 2 semanas |
| 4 | Persistência (CSV) | 1 semana |
| 5 | Ponte para dados (pandas) | 1 a 2 semanas |
| 6 | Publicar | 1 semana |

Total estimado: **6 a 9 semanas**. Isso deixa folga para estudar SQL e inglês em paralelo dentro da meta de 6 a 8 meses até estar pronto para candidaturas.

## Riscos e como lidar

| Risco | O que fazer |
|---|---|
| Travar por muitos dias na mesma fase | Reduzir o passo para o menor teste possível; usar os degraus de ajuda do arquivo 05 |
| Querer acrescentar muita coisa | Anotar a ideia numa lista de "depois da Fase 6" e continuar |
| Perder motivação por não ver progresso | Olhar o diário e o painel de progresso (arquivo 07) |
| Copiar código sem entender | Aplicar a regra: só avança quem consegue explicar a linha em voz alta |
