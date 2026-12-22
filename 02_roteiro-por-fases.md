# 02 · Roteiro por fases

Cada fase tem: **objetivo**, **conceitos novos**, **entrega**, **pronto quando** (testes que você confere à mão) e **perguntas-guia** para pensar antes de codar.

> Regra: só passe para a próxima fase quando todos os itens de "pronto quando" estiverem verdadeiros e o commit estiver feito.

---

## Fase 0 · Preparação (1 dia)

**Objetivo:** ter um ambiente que funciona e um repositório com o primeiro commit.

**Conceitos novos:** terminal básico, Git (`init`, `add`, `commit`), estrutura de pasta.

**Entrega:** pasta do projeto, `main.py` com uma mensagem de teste, `README.md` de 3 frases, `docs/` e primeiro commit.

**Pronto quando:**
- o terminal mostra a versão do Python (3.x);
- `main.py` roda e mostra a mensagem de teste;
- o repositório tem pelo menos 1 commit.

Detalhes em `03_guia-de-inicio-fase-0-e-1.md`.

---

## Fase 1 · Menu e registro

**Objetivo:** um menu que repete e permite registrar e listar gastos (dados só em memória).

**Conceitos novos:** `while`, `if/elif/else`, listas (`append`), dicionários.

**Entrega:** menu com 3 opções: 1) registrar, 2) listar, 3) sair.

**Pronto quando:**
- registra 3 gastos, lista os 3 e só encerra na opção 3;
- opção inexistente mostra aviso e volta ao menu;
- listar sem nenhum gasto mostra uma mensagem amigável.

**Perguntas-guia:**
- Qual estrutura repete enquanto algo for verdade? Qual é a condição de parada?
- Como representar **um** gasto com vários campos? E **vários** gastos?

---

## Fase 2 · Resumo

**Objetivo:** extrair informação dos gastos registrados.

**Conceitos novos:** percorrer dicionários, acumuladores (somas e contagens), formatação de moeda.

**Entrega:** nova opção do menu que mostra total geral, total por categoria, maior gasto e média por gasto.

**Pronto quando:**
- o total geral bate com uma soma feita à mão;
- a soma dos totais por categoria é **igual** ao total geral;
- os valores aparecem como `R$ 1.234,56` ou `R$ 1234.56`, sempre com 2 casas decimais;
- com zero gastos, o resumo não quebra (e não divide por zero).

**Perguntas-guia:**
- Como somar valores separando por categoria sem criar uma variável por categoria?
- O que acontece com a média se não há nenhum gasto?

---

## Fase 3 · Funções e robustez

**Objetivo:** organizar o código e protegê-lo de entradas ruins.

**Conceitos novos:** `def`, parâmetros e retorno, `try/except`, validação, reaproveitamento de código.

**Entrega:** o programa dividido em funções pequenas (por exemplo, uma para ler o valor, outra para registrar, outra para resumir) e com validação em todas as entradas.

**Pronto quando:**
- digitar texto no lugar do valor **não derruba** o programa: ele avisa e pergunta de novo;
- `12,50` e `12.50` são aceitos;
- valores zero ou negativos são recusados;
- nenhuma função faz mais de uma coisa (teste: você consegue descrever cada uma em uma frase?).

**Perguntas-guia:**
- Qual código está repetido e poderia virar uma função?
- Que tipos de erro uma pessoa pode causar ao digitar?

---

## Fase 4 · Persistência

**Objetivo:** os dados sobrevivem ao fechamento do programa.

**Conceitos novos:** leitura e escrita de arquivos, módulo `csv`, `pathlib`, tratamento de arquivo inexistente.

**Entrega:** gastos salvos em `dados/gastos.csv` e carregados ao abrir o programa.

**Pronto quando:**
- registrar, fechar, abrir de novo e listar mostra os mesmos gastos;
- na primeira execução (sem arquivo), o programa cria o arquivo em vez de quebrar;
- o CSV abre corretamente em uma planilha;
- acentos e vírgulas dentro da descrição não corrompem o arquivo.

**Perguntas-guia:**
- Quando salvar: a cada registro ou ao sair? Quais são os riscos de cada escolha?
- O que acontece se o arquivo estiver vazio ou com uma linha estragada?

---

## Fase 5 · Ponte para dados

**Objetivo:** analisar o CSV como um analista faria.

**Conceitos novos:** pandas (`DataFrame`, leitura de CSV, `groupby`, tipos de data), matplotlib, notebook.

**Entrega:** um notebook em `notebooks/` que lê `gastos.csv` e responde 3 perguntas, com pelo menos 1 gráfico:

1. Em qual categoria mais gasto?
2. Qual a média de gasto por mês?
3. Em qual dia da semana gasto mais?

**Pronto quando:**
- as respostas do notebook batem com as do programa de terminal para os mesmos dados;
- o gráfico tem título, eixos nomeados e legível;
- cada resposta tem uma frase explicando o resultado em linguagem simples.

**Perguntas-guia:**
- A coluna de data foi lida como data ou como texto? Faz diferença?
- Qual o gráfico mais adequado para comparar categorias? E para mostrar evolução no tempo?

---

## Fase 6 · Publicar

**Objetivo:** transformar o trabalho em portfólio.

**Conceitos novos:** GitHub, README, organização de repositório, apresentação do projeto.

**Entrega:** repositório público com README completo, prints, docs e histórico de commits.

**Pronto quando:**
- outra pessoa roda o projeto seguindo só o README;
- o README explica o problema, como usar, o que foi aprendido e próximos passos;
- o repositório não tem arquivos desnecessários nem dados pessoais reais.

Detalhes em `06_portfolio-e-publicacao.md`.

**Extensão opcional:** guardar os gastos em **SQLite** e consultá-los com **SQL**, conectando com a trilha de SQL de estudo.

---

## Lista de ideias "depois da Fase 6"

Anote aqui as ideias que surgirem durante o projeto para não desviar o foco:

- receitas e saldo do mês;
- metas de gasto por categoria;
- exportar relatório mensal;
- filtros por período no menu;
- testes automatizados com `pytest`.
