# 06 · Portfólio e publicação

Este arquivo explica como transformar o projeto em **peça de portfólio** para vagas de análise de dados, especialmente para quem quer mirar oportunidades no exterior. Leia cedo: as decisões que você toma durante o projeto já devem servir a este objetivo.

---

## 1. O que quem recruta procura

Quem avalia portfólio de iniciante olha, em poucos minutos:

1. **Clareza:** o README explica o problema, como rodar e o resultado?
2. **Organização:** a estrutura de pastas faz sentido? Os nomes são claros?
3. **Evolução:** o histórico de commits mostra um raciocínio em etapas?
4. **Comunicação:** você consegue explicar o que fez e o que aprendeu?
5. **Análise:** no notebook, há perguntas, respostas e interpretação, e não só código?

Um projeto pequeno, **terminado e bem explicado** vale mais que um grande e confuso.

## 2. Boas práticas de repositório

- **Nome do repositório:** curto e descritivo (por exemplo, `gestor-gastos`).
- **Commits:** mensagens que dizem o que mudou ("Fase 3: validação de entradas"), não "ajustes" ou "teste".
- **Pastas:** `docs/`, `dados/`, `notebooks/`, como em `00_LEIA-ME_COMECE_AQUI.md`.
- **Dados de exemplo:** use dados **fictícios**. Nunca publique gastos reais, nomes de lojas ligados à sua rotina ou qualquer dado pessoal.
- **`.gitignore`:** impeça o envio de arquivos que não pertencem ao repositório (pastas temporárias, ambientes virtuais, arquivos de configuração do editor, dados reais).
- **Documentação em dois idiomas (opcional, mas valioso):** o README em português **e** em inglês, já que o foco é o mercado exterior. É um bom exercício do seu estudo de inglês.

## 3. Modelo de README

Use esta estrutura. Substitua os trechos entre colchetes.

```
# Gestor de Gastos Pessoais

[Uma frase: o que o programa faz e para quem.]

## O que ele faz
- [Funcionalidade 1]
- [Funcionalidade 2]
- [Funcionalidade 3]

## Prévia
[Print do menu no terminal]
[Print de um gráfico do notebook]

## Como executar
1. Pré-requisitos: [versão do Python e bibliotecas]
2. Como baixar o projeto: [passo]
3. Como instalar dependências: [passo]
4. Como rodar: [comando]

## Estrutura do projeto
[Árvore de pastas com uma linha explicando cada uma]

## Análise de dados
[As 3 perguntas respondidas e os principais achados, em linguagem simples]

## O que aprendi
[3 a 5 pontos: conceitos, dificuldades e como superou]

## Próximos passos
[Ideias da lista "depois da Fase 6"]
```

## 4. Como apresentar o notebook de análise

Cada pergunta do notebook deve seguir três momentos:

1. **A pergunta**, em linguagem de negócio ("Em qual categoria eu gasto mais?").
2. **O método**, curto: o que foi feito nos dados para responder.
3. **A conclusão**, em uma ou duas frases, com o número e o que ele significa.

Gráficos com **título**, **eixos nomeados** e **escala legível**. Evite enfeites sem função.

## 5. Checklist de publicação (Fase 6)

- [ ] O README segue o modelo acima.
- [ ] Há pelo menos 2 prévias (prints) visuais.
- [ ] Outra pessoa conseguiria rodar seguindo só o README (teste: peça a alguém, ou siga você mesmo numa pasta limpa).
- [ ] Nenhum dado pessoal real está no repositório.
- [ ] O `.gitignore` está configurado.
- [ ] O histórico de commits conta a história das fases.
- [ ] A pasta `docs/` está no repositório.
- [ ] O repositório tem uma descrição curta e tópicos (como `python`, `pandas`, `data-analysis`) no GitHub.
- [ ] O notebook roda do início ao fim sem erro.

## 6. Conectando com a carreira em dados

- **No LinkedIn:** acrescente o projeto na seção de projetos, com o link do repositório e 2 ou 3 linhas sobre o que ele resolve e as ferramentas usadas.
- **No currículo:** uma linha de impacto, por exemplo "Desenvolvi um gestor de gastos em Python com análise exploratória em pandas e visualizações em matplotlib".
- **Em entrevistas:** prepare uma explicação de 2 minutos: o problema, a decisão técnica de que mais se orgulha, uma dificuldade e como resolveu, e o que faria diferente.
- **Próximos projetos:** a Fase 5 treina o mesmo fluxo que você fará em outros datasets (carregar, limpar, perguntar, analisar, comunicar). Cada novo projeto de análise reaproveita esse esqueleto.

## 7. Extensão para valorizar ainda mais

Depois da Fase 6, ligar o projeto à trilha de SQL de estudo:

- guardar os gastos em um banco **SQLite**;
- escrever consultas SQL para as mesmas 3 perguntas da Fase 5;
- comparar as respostas com as do pandas.

Isso mostra que você domina **duas formas** de responder à mesma pergunta, algo muito valorizado em vagas de dados.
