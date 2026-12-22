# 03 · Guia de início: Fase 0 e Fase 1

Este é o passo a passo do **primeiro dia**. A regra de ouro: **nunca escreva o programa inteiro de uma vez**. Faça uma versão minúscula que funciona, confirme e só então acrescente uma peça. Assim, quando der erro, você sabe que ele veio das últimas 3 ou 4 linhas.

---

## Parte A · Fase 0: preparar o terreno

### Checklist

- [ ] **1. Python funciona.** No terminal, peça a versão do Python. Se aparecer um número 3.x, está pronto. Se der erro, anote a mensagem exata.
- [ ] **2. Editor escolhido.** Use sempre o mesmo (VS Code ou PyCharm). Troque de editor só entre projetos, não no meio de um.
- [ ] **3. Pasta do projeto.** Crie `gestor-gastos` e, dentro dela, o arquivo `main.py`.
- [ ] **4. Teste do ambiente.** Faça `main.py` mostrar uma mensagem de uma linha e rode. Se aparecer, o ambiente está certo.
- [ ] **5. Subpastas.** Crie `docs/` (coloque aqui esta documentação), `dados/` e `notebooks/`.
- [ ] **6. Git.** Inicialize o repositório na pasta do projeto.
- [ ] **7. README.** Crie o `README.md` com o objetivo do projeto em 3 frases.
- [ ] **8. Primeiro commit.** Registre o estado inicial com uma mensagem clara.

### Pronto quando

O terminal mostra a versão do Python, `main.py` roda e o histórico do Git tem 1 commit.

### Se algo der errado

Me mande: o que você tentou, o comando digitado e a mensagem de erro completa. Com isso eu consigo orientar sem adivinhar.

---

## Parte B · Fase 1: menu e registro em micro-passos

Cada passo tem um teste. **Só avance quando o teste passar.**

| Passo | O que fazer | Teste |
|---|---|---|
| 1 | Mostrar o menu na tela e ler a opção digitada | Digita `3` e o programa encerra |
| 2 | Fazer o menu **repetir** até a pessoa escolher sair | Escolhe `1`, volta ao menu; escolhe `3`, sai |
| 3 | Reagir a cada opção, com aviso para opção inexistente | Digitar `9` mostra "opção inválida" e volta |
| 4 | Opção 1: pedir valor, categoria e descrição e **guardar** | Registrar um gasto e ver a confirmação |
| 5 | Opção 2: mostrar todos os gastos guardados | Com 3 registrados, aparecem 3 |

### Pensando cada passo

**Passo 1 · O menu**
Desenhe no papel como o menu aparece. Quantas linhas? Quais números? O `input` devolve texto ou número? Isso importa na comparação do passo 3.

**Passo 2 · Repetir**
Qual estrutura repete **enquanto algo for verdade**? Qual é a condição de parada? (Dica: não é `for`, porque você não sabe quantas vezes a pessoa vai usar o menu.)

**Passo 3 · Reagir às opções**
Você já usou `if/else`. Aqui precisa de mais de duas saídas, então pesquise `elif`. E o que mostrar quando a pessoa digita algo que não existe no menu?

**Passo 4 · Registrar**
Como guardar **um gasto** com várias informações? Pense numa ficha com campos (valor, categoria, descrição, data). E como guardar **vários** gastos? Pesquise **dicionário** para a ficha e **lista com `append`** para a coleção. Atenção ao valor: use o tipo certo e lembre da vírgula decimal.

**Passo 5 · Listar**
Você já sabe percorrer coisas com `for`. O que mostrar quando ainda não há nenhum gasto? Como numerar as linhas para ficar legível?

---

## Parte C · Experimentos antes de codar

Os conceitos novos da Fase 1 são `while`, `elif` e dicionário/lista. Estude cada um **fora do projeto**, num arquivo de rascunho, como você fez com o `range`:

1. Um programa que pergunta "Continuar? (s/n)" repetidamente e só para quando digitar `n`.
2. Um dicionário com dados de uma pessoa (nome, idade, cidade), imprimindo cada campo.
3. Uma lista vazia, 3 itens adicionados com `append`, percorrida com `for`.

Quando os três funcionarem, você tem todas as peças da Fase 1.

---

## Parte D · Hábitos para o primeiro dia

- **Rode a cada 3 a 5 linhas.**
- **Leia o erro de baixo para cima:** a última linha diz o tipo e o motivo; a linha acima aponta onde.
- **Preveja antes de rodar.** Se a surpresa for grande, você achou algo que ainda não entende.
- **Commit ao fim de cada passo que funcionou**, com mensagem do tipo "Passo 2: menu repete até sair".
- **Diário:** uma linha ao final do dia (o que aprendi, onde travei). Modelo no arquivo 07.

---

## Meta de hoje

1. Concluir a **Fase 0** inteira.
2. Chegar até o **Passo 2** da Fase 1.
3. Ao terminar, enviar o código do `main.py`, mesmo que o passo 2 não esteja funcionando.
