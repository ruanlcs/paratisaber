---
title: "Linguagem R: introdução para estatística e análise de dados"
description: Aprenda o básico da linguagem R, com vetores, data frames, estatística descritiva, funções e pacotes como dplyr e ggplot2, além de exemplos e exercícios.
---

**R** é uma linguagem de programação criada especificamente para **estatística e
análise de dados**. Ela é software livre e foi desenvolvida nos anos 1990, na
Universidade de Auckland, na Nova Zelândia. Hoje é muito usada na academia, em
pesquisa e em áreas que dependem de análise estatística, como bioestatística,
economia e ciências sociais.

A grande força de R é o conjunto de **pacotes** criados pela comunidade, que cobre
desde estatística clássica até visualização e aprendizado de máquina. Esta página
apresenta os fundamentos da linguagem e mostra como analisar um conjunto simples de
dados.

:::note[R ou Python?]
As duas linguagens são ótimas para dados. R nasceu com foco estatístico e brilha em
análise e visualização. [Python](/programacao/python/) é mais generalista e serve
também para web, automação e IA. Muitos analistas usam as duas, escolhendo conforme
a tarefa.
:::

## Conceitos fundamentais

### Ferramentas

Para começar, instale o **R** e o **RStudio**, um ambiente gratuito que reúne em uma
só tela o editor de código, o console, os gráficos e a lista de variáveis. O RStudio
torna muito mais confortável escrever código, ver resultados e explorar dados.

### Variáveis e tipos

Em R, atribuímos valores com `<-` (o sinal `=` também funciona, mas `<-` é o
costume da comunidade). Os tipos mais usados são o numérico, o texto (*character*) e
o lógico (`TRUE` ou `FALSE`):

```r
idade <- 25          # numérico
nome <- "Ana"        # texto
aprovado <- TRUE     # lógico
print(nome)
```

:::caution
Em R, o **primeiro elemento de um vetor tem índice 1**, e não 0 como na maioria das
linguagens. Quem vem da [lógica de programação](/programacao/logica/) ou de Python
precisa prestar atenção a isso.
:::

## Como funciona

### Vetores

O **vetor** é a estrutura fundamental de R: uma sequência de valores do mesmo tipo.
A função `c()` (de *combine*) cria um vetor:

```r
notas <- c(7, 8, 9, 6)

mean(notas)    # média: 7.5
max(notas)     # maior: 9
length(notas)  # quantidade: 4
notas[1]       # primeiro elemento: 7
```

Uma característica marcante de R é a **vetorização**: operações aplicadas a um
vetor valem para todos os elementos de uma vez, sem precisar de laço.

```r
notas * 2            # 14 16 18 12
notas[notas >= 7]    # 7 8 9 (só as notas maiores ou iguais a 7)
```

### Data frames

O **data frame** é uma tabela, com linhas e colunas, e é a estrutura mais usada para
dados reais. Cada coluna é um vetor, e as colunas podem ter tipos diferentes:

```r
alunos <- data.frame(
  nome = c("Ana", "Bruno", "Carla"),
  nota = c(8.5, 6.0, 9.2)
)

head(alunos)                 # mostra as primeiras linhas
nrow(alunos)                 # número de linhas: 3
mean(alunos$nota)            # média da coluna nota: 7.9
alunos[alunos$nota >= 7, ]   # filtra as linhas com nota maior ou igual a 7
```

O `$` acessa uma coluna pelo nome. A última linha usa uma condição dentro dos
colchetes para escolher as linhas, e deixa vazio o que vem depois da vírgula para
manter todas as colunas.

### Estatística descritiva

R traz prontas as principais medidas estatísticas. Com o vetor `notas` de antes:

```r
summary(notas)   # mínimo, quartis, mediana, média e máximo
sd(notas)        # desvio padrão: 1.290994
median(notas)    # mediana: 7.5
```

O resultado de `summary(notas)` é:

```text
   Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
   6.00    6.75    7.50    7.50    8.25    9.00 
```

### Decisões, laços e funções

As estruturas de controle são parecidas com as de outras linguagens, usando chaves
para delimitar os blocos:

```r
media <- mean(notas)
if (media >= 7) {
  print("Aprovado")
} else {
  print("Reprovado")
}

for (i in 1:3) {
  print(i * 2)      # imprime 2, 4 e 6
}
```

Funções são criadas com `function`:

```r
media_ponderada <- function(notas, pesos) {
  sum(notas * pesos) / sum(pesos)
}

media_ponderada(c(8, 6), c(2, 1))   # 7.333333
```

## Pacotes

A força de R está nos seus **pacotes**. Instala-se um pacote uma vez e carrega-se
sempre que for usá-lo:

```r
install.packages("dplyr")   # instala uma vez
library(dplyr)              # carrega para usar
```

Dois pacotes aparecem em quase toda análise. O **dplyr**, parte do conjunto
**tidyverse**, filtra, agrupa e resume dados de forma legível. O **ggplot2** cria
gráficos elegantes por camadas.

```r
library(dplyr)
library(ggplot2)

alunos |>
  filter(nota >= 7) |>
  summarise(media = mean(nota))     # média dos aprovados: 8.85

ggplot(alunos, aes(x = nome, y = nota)) +
  geom_col()                         # gráfico de barras das notas
```

O símbolo `|>` (o *pipe*) passa o resultado de uma etapa para a próxima, o que torna
a análise uma sequência de passos fácil de ler. Ele está disponível a partir da
versão 4.1 de R.

## Exemplo: analisando as notas de uma turma

Com os pacotes acima, uma análise típica segue um caminho: criar ou importar os
dados, filtrar o que interessa, calcular uma medida e visualizar. No exemplo acima,
partimos de três alunos, filtramos os que tiraram nota de pelo menos 7, calculamos a
média deles (8,85) e desenhamos um gráfico com todas as notas. Em um projeto real,
o primeiro passo seria importar os dados de um arquivo, como um CSV, com a função
`read.csv()`.

## Onde R é usado

R é muito usado em **pesquisa acadêmica**, onde análises estatísticas rigorosas e
reprodutíveis são essenciais, e em **bioestatística e saúde**, para estudos
clínicos. Também aparece em **economia e finanças**, em **ciências sociais** e em
equipes de **análise de dados** que precisam de visualizações de alta qualidade. Os
conceitos se conectam com [Dados, atributos e métricas](/analise/dados-atributos-metricas/)
e com a [mineração de dados](/analise/mineracao-de-dados/).

## Revisão

- **R** é uma linguagem livre feita para estatística e análise de dados.
- A atribuição usa `<-`, e os índices começam em **1**.
- O **vetor** é a estrutura básica, e as operações são **vetorizadas**.
- O **data frame** é a tabela de dados, com colunas acessadas por `$`.
- Funções como `mean`, `median`, `sd` e `summary` fazem a estatística descritiva.
- **Pacotes**, como dplyr e ggplot2, ampliam a linguagem.

## Exercícios

Tente responder antes de abrir o gabarito.

**1.** Dado `notas <- c(7, 8, 9, 6)`, qual é o valor de `notas[2]`?

<details>
<summary>Ver resposta</summary>

**8.** Em R, o primeiro elemento tem índice 1, então o segundo elemento é 8.

</details>

**2.** O que faz a expressão `notas * 2` com o vetor `c(7, 8, 9, 6)`?

<details>
<summary>Ver resposta</summary>

Multiplica cada elemento por 2 e devolve `14 16 18 12`. É a **vetorização**:
a operação vale para todos os elementos de uma vez.

</details>

**3.** Qual a diferença entre um vetor e um data frame?

<details>
<summary>Ver resposta</summary>

O **vetor** é uma sequência de valores do mesmo tipo. O **data frame** é uma tabela,
com linhas e colunas, em que cada coluna é um vetor e as colunas podem ter tipos
diferentes.

</details>

**4.** Qual é o resultado de `mean(c(10, 20, 30))`?

<details>
<summary>Ver resposta</summary>

**20**, pois (10 + 20 + 30) / 3 = 20.

</details>

**5.** Como se instala e como se carrega um pacote em R?

<details>
<summary>Ver resposta</summary>

Instala-se uma vez com `install.packages("nome")` e carrega-se sempre que for
usá-lo com `library(nome)`.

</details>

## Referências

- [Site oficial do R Project](https://www.r-project.org/)
- Wickham, H.; Grolemund, G. *R for Data Science*. O'Reilly.
- [Documentação do tidyverse](https://www.tidyverse.org/)
- [Documentação do ggplot2](https://ggplot2.tidyverse.org/)
