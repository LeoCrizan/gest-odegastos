# 04 · Requisitos e dados

Este arquivo responde: **o que exatamente o programa deve fazer**, que regras ele segue e como os dados são organizados. Consulte antes de começar cada fase.

---

## 1. Requisitos funcionais

| ID | Requisito | Fase |
|---|---|---|
| RF01 | O programa mostra um menu e o repete até o usuário escolher sair | 1 |
| RF02 | O usuário registra um gasto informando valor, categoria, descrição e data | 1 |
| RF03 | O usuário lista todos os gastos registrados | 1 |
| RF04 | O programa mostra o total geral dos gastos | 2 |
| RF05 | O programa mostra o total por categoria | 2 |
| RF06 | O programa mostra o maior gasto e a média por gasto | 2 |
| RF07 | O programa recusa entradas inválidas e pede de novo, sem encerrar | 3 |
| RF08 | Os gastos são salvos em arquivo CSV | 4 |
| RF09 | Os gastos são carregados do CSV ao iniciar o programa | 4 |
| RF10 | Um notebook lê o CSV e responde perguntas de análise com gráfico | 5 |

## 2. Regras de negócio

1. O **valor** de um gasto é um número maior que zero.
2. A vírgula decimal (`12,50`) e o ponto decimal (`12.50`) são aceitos e tratados como o mesmo valor.
3. A **categoria** não pode ser vazia. Para evitar duplicidades por digitação, categorias são guardadas sempre no mesmo padrão (por exemplo, sem espaços nas pontas e com a mesma caixa de letras).
4. A **descrição** é opcional, mas se vazia deve ser guardada como vazia, não como "None" ou algo estranho.
5. A **data** segue um formato único em todo o projeto (sugestão: `AAAA-MM-DD`, que também ordena corretamente em planilhas e no pandas).
6. Valores monetários aparecem na tela com **2 casas decimais**.
7. Totais por categoria somados devem ser **iguais** ao total geral.
8. Com zero gastos, nenhuma opção do menu pode quebrar.

## 3. Modelo de dados

Um gasto é uma "ficha" com estes campos:

| Campo | Tipo | Exemplo | Observação |
|---|---|---|---|
| `data` | texto no formato `AAAA-MM-DD` | `2026-12-22` | Facilita ordenar e analisar depois |
| `valor` | número decimal | `35.90` | Sempre positivo |
| `categoria` | texto | `alimentacao` | Padronizada |
| `descricao` | texto | `almoço no trabalho` | Opcional |

> **Dica de projeto:** decida cedo se os nomes dos campos terão acento. Nomes sem acento (`descricao`) evitam problemas em planilhas, bibliotecas e editores diferentes.

### Estrutura em memória (Fases 1 a 3)

O conjunto de gastos é uma **coleção de fichas**. Pense na pergunta: *qual estrutura guarda uma sequência de coisas, e qual guarda campos com nome?* Você já tem as duas peças.

### Formato do arquivo (Fase 4)

Arquivo `dados/gastos.csv`, uma linha por gasto, com cabeçalho:

```
data,valor,categoria,descricao
2026-12-22,35.90,alimentacao,almoço no trabalho
2026-12-22,12.00,transporte,ônibus
```

Cuidados:
- A primeira linha é o **cabeçalho**, com os nomes dos campos.
- Se a descrição tiver vírgula, o módulo `csv` cuida de proteger o texto; por isso é melhor usá-lo do que montar linhas na mão.
- Use codificação **UTF-8** para acentos.

## 4. Categorias sugeridas

Uma lista inicial, que pode mudar durante o projeto:

`alimentacao`, `transporte`, `moradia`, `saude`, `lazer`, `educacao`, `outros`

**Decisão para você tomar na Fase 1 ou 2:** a pessoa digita a categoria livremente ou escolhe de uma lista numerada? Anote a decisão e o motivo no diário. Cada opção tem vantagens e desvantagens: digitar livremente é flexível e gera erros de digitação; escolher de uma lista é mais seguro e menos flexível.

## 5. Casos de teste (conferir no papel antes de rodar)

### Dados de exemplo

| Data | Valor | Categoria |
|---|---|---|
| 2026-12-01 | 50,00 | alimentacao |
| 2026-12-02 | 30,00 | transporte |
| 2026-12-03 | 20,00 | alimentacao |
| 2026-12-04 | 100,00 | lazer |

### Resultados esperados

| Pergunta | Resposta esperada |
|---|---|
| Total geral | R$ 200,00 |
| Total em `alimentacao` | R$ 70,00 |
| Total em `transporte` | R$ 30,00 |
| Total em `lazer` | R$ 100,00 |
| Maior gasto | R$ 100,00 (`lazer`) |
| Média por gasto | R$ 50,00 |
| Soma dos totais por categoria | R$ 200,00 (igual ao total geral) |

### Entradas inválidas para testar (Fase 3)

| Entrada | Comportamento esperado |
|---|---|
| Valor: `abc` | Avisa que o valor é inválido e pergunta de novo |
| Valor: `-5` | Recusa valor negativo |
| Valor: `0` | Recusa valor zero |
| Valor: `12,50` | Aceita como 12.50 |
| Categoria vazia | Recusa e pergunta de novo |
| Opção de menu: `9` | Avisa que a opção não existe e volta ao menu |
| Opção de menu: letra | Não derruba o programa |
| Listar sem gastos | Mensagem amigável |
| Resumo sem gastos | Mensagem amigável, sem divisão por zero |

### Testes de persistência (Fase 4)

| Situação | Comportamento esperado |
|---|---|
| Primeira execução, sem arquivo | Cria o arquivo sem erro |
| Registrar, fechar e reabrir | Os mesmos gastos aparecem |
| Arquivo só com o cabeçalho | Programa inicia com zero gastos |
| Descrição com vírgula e acento | Salva e carrega sem corromper |
