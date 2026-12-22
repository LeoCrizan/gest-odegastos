# 05 · Método de estudo e tutoria

## Por que mudar o estilo de estudo

Exercícios soltos de 5 linhas ensinam a sintaxe, mas **não ensinam a decompor um problema, organizar código e fazer as peças conversarem**. É isso que dá sensação de progresso e é o que o mercado cobra. Um projeto único, que cresce por fases, resolve esse problema: cada fase se apoia na anterior e você enxerga o programa ficando maior.

## Princípios do método

1. **Aprender fazendo, não copiando.** Você escreve o código. O tutor orienta com perguntas, dicas e revisão.
2. **Um passo por vez.** Cada passo tem um teste que você consegue conferir no papel.
3. **Teste antes de avançar.** Só passe adiante quando o teste passar.
4. **Explique com suas palavras (método Feynman).** Se você não consegue explicar uma linha em duas ou três frases simples, ainda existe uma lacuna.
5. **Registre o progresso.** O diário é a sua prova de evolução, e também ajuda a lembrar onde travou.

## Como o tutor ajuda: os degraus de ajuda

Quando você travar, a ajuda sobe por degraus. A ideia é que você faça o máximo possível sozinho.

| Degrau | Tipo de ajuda | Exemplo |
|---|---|---|
| 1 | Pergunta-guia | "O que você espera que apareça na tela nessa linha?" |
| 2 | Dica conceitual | "Esse erro costuma significar que você chamou como função algo que não é função." |
| 3 | Exemplo em **outro contexto** | Mostrar a ideia com frutas ou nomes, e não com o seu projeto |
| 4 | Apontar a linha com problema | "O erro está na linha onde você lê o valor" |
| 5 | Revisão comparativa | Só **depois** de você ter a sua versão funcionando: comparar abordagens |

## Como pedir ajuda (modelo)

Envie sempre três coisas:

1. **O que você queria que acontecesse.**
2. **O código que você escreveu** (copie e cole o trecho relevante, ou o arquivo inteiro se for pequeno).
3. **O que apareceu**: a mensagem de erro completa ou o que saiu na tela.

Se possível, acrescente também **o que você já tentou**. Isso evita repetir sugestões.

## Como ler um erro no Python

1. Olhe a **última linha**: ela diz o tipo (`ValueError`, `TypeError`, `NameError`...) e o motivo.
2. Olhe as linhas acima: elas mostram **onde** o erro aconteceu (arquivo e número da linha).
3. Releia a linha indicada e a anterior: muitas vezes o problema está ali, ou em algo que ela usa.

Erros comuns de quem está começando:

| Erro | Causa frequente |
|---|---|
| `SyntaxError` | Faltou `:` ou parêntese, ou há um símbolo sobrando |
| `IndentationError` | Recuo (espaços no início) inconsistente |
| `NameError` | Usou uma variável antes de criar, ou escreveu o nome diferente |
| `TypeError` | Misturou tipos (texto com número) ou chamou algo como função |
| `ValueError` | O valor existe mas não pode ser convertido (por exemplo, `float('1,5')`) |
| `IndexError` / `KeyError` | Posição ou chave que não existe |

## Hábitos de programação

- **Rode a cada 3 a 5 linhas.** Escrever 40 linhas sem testar é a causa de quase todo desespero de iniciante.
- **Preveja antes de rodar.** Escreva ou pense no que vai aparecer. Se a surpresa for grande, você achou algo que ainda não entende.
- **Use `print` para investigar.** Mostrar o valor de uma variável no meio do código ajuda a achar o problema.
- **Nomes que se explicam.** `total_por_categoria` é melhor que `t`. Daqui a um mês você agradece.
- **Evite números e textos "mágicos" soltos.** Dê nome a valores que podem mudar.
- **Commit pequeno e frequente**, com mensagem que diz o que foi feito.

## Rotina sugerida de uma sessão (1 a 2 horas)

1. **Revisar** (5 min): ler o diário da última sessão e o próximo passo.
2. **Planejar** (5 min): escolher **um** passo e escrever no papel o teste esperado.
3. **Construir** (40 a 90 min): código em pequenos ciclos de escrever, rodar e conferir.
4. **Fechar** (10 min): commit, linha no diário, definir o próximo passo.

## Checklist de revisão do código (antes de dizer "terminei" um passo)

- [ ] Funciona com o caso normal?
- [ ] Funciona com os casos extremos (vazio, zero, muito grande)?
- [ ] Entradas inválidas não derrubam o programa?
- [ ] Os nomes das variáveis explicam o que guardam?
- [ ] Dá para explicar cada linha em voz alta?
- [ ] Há código repetido que poderia virar função?
- [ ] O commit foi feito?

## Quando travar muito tempo

Regra prática dos **20 minutos**: se você ficou 20 minutos na mesma dificuldade sem avançar, é hora de pedir ajuda. Antes disso, tente:

1. Reduzir o problema ao menor exemplo possível, num arquivo à parte.
2. Explicar o problema em voz alta, como se falasse com outra pessoa.
3. Imprimir os valores intermediários.
4. Reler o erro, devagar, de baixo para cima.

## Sobre ritmo e motivação

- Progresso em programação é irregular: dias de tudo travado e dias de tudo fluindo. Isso é normal.
- Olhe o histórico de commits e o diário quando bater a sensação de "não estou avançando". Eles mostram o que não se enxerga no dia a dia.
- Termine cada sessão num ponto em que você saiba **exatamente o próximo passo**. Isso reduz a barreira para recomeçar.
