---
title: "Python para iniciantes: sintaxe, estruturas de dados e funções"
description: Aprenda Python do zero, com variáveis, operadores, decisões, laços, listas, dicionários, funções, tratamento de erros e uma introdução a pandas, com exemplos e exercícios.
---

**Python** é uma das linguagens de programação mais populares do mundo e uma ótima
porta de entrada para quem está começando. Foi criada por Guido van Rossum e
lançada em 1991, e tem uma sintaxe simples e legível, próxima da linguagem humana.
É usada em análise de dados, inteligência artificial, automação de tarefas,
desenvolvimento web e muito mais.

Esta página apresenta os fundamentos da linguagem, com exemplos que você pode
executar e modificar. A ideia é sair daqui sabendo ler e escrever programas simples
e entender como Python se aplica à análise de dados.

:::note[Pré-requisito]
Se você ainda não viu os conceitos de algoritmo, variável e laço, comece pela
[Lógica de programação](/programacao/logica/). Aqui vamos aplicar esses conceitos
em uma linguagem real.
:::

## Conceitos fundamentais

### Como executar Python

Python é uma linguagem **interpretada**: o código é lido e executado linha por
linha, sem uma etapa separada de compilação. Para começar, instale a linguagem pelo
site oficial (python.org) e use um editor como o VS Code, ou um ambiente de
notebooks como o Jupyter. Você também pode testar comandos direto no terminal,
digitando `python`.

### Primeiro programa

```python
print("Olá, mundo!")
```

O `print()` exibe algo na tela. Repare que não há ponto e vírgula no fim, nem chaves.
Para escrever comentários, que o Python ignora, use o símbolo `#`:

```python
# Isto é um comentário
print("Isto é executado")   # comentário no fim da linha
```

### Variáveis e tipos

Em Python, você não precisa declarar o tipo de uma variável: ele é descoberto pelo
valor que ela recebe. Os tipos básicos são os inteiros (`int`), os reais (`float`),
os textos (`str`) e os booleanos (`bool`):

```python
idade = 25          # int (inteiro)
preco = 19.90       # float (real)
nome = "Ana"        # str (texto)
ativo = True        # bool (verdadeiro ou falso)

print(type(idade))  # <class 'int'>
```

Quando é preciso mudar de tipo, usamos funções de conversão como `int()`, `float()`
e `str()`. Por exemplo, `int("42")` devolve o número 42.

### Operadores

Além de `+`, `-` e `*`, Python tem operadores que merecem atenção:

| Operador | Operação | Exemplo | Resultado |
| --- | --- | --- | --- |
| `/` | Divisão (sempre resulta em float) | `7 / 2` | `3.5` |
| `//` | Divisão inteira | `7 // 2` | `3` |
| `%` | Resto da divisão | `7 % 2` | `1` |
| `**` | Potência | `2 ** 3` | `8` |

Para combinar condições, usamos as palavras `and`, `or` e `not`, e para comparar,
`==`, `!=`, `>`, `<`, `>=` e `<=`. Lembre que `=` atribui um valor, e `==` compara.

### Textos

Textos podem ser formatados com as *f-strings*, que colocam o valor de variáveis
dentro do texto, e manipulados com vários métodos:

```python
nome = "Ana"
idade = 25

print(f"{nome} tem {idade} anos")   # Ana tem 25 anos
print(nome.upper())                 # ANA
print(len(nome))                    # 3
print("Python"[0:2])                # Py
```

### Entrada e saída

```python
nome = input("Qual é o seu nome? ")
print("Olá,", nome)
```

O `input()` **sempre devolve texto**, mesmo que o usuário digite um número. Para usar
o valor em contas, é preciso converter:

```python
idade = int(input("Sua idade: "))
```

## Como funciona

### Decisões

Python usa a **indentação** (os espaços no começo da linha) para delimitar os blocos,
no lugar de chaves. Por isso a indentação não é só estética: ela faz parte da
sintaxe.

```python
idade = 20

if idade >= 18:
    print("Maior de idade")
elif idade >= 12:
    print("Adolescente")
else:
    print("Criança")
```

### Repetição

O `while` repete enquanto a condição for verdadeira. O `for` percorre uma sequência,
como uma lista, um texto ou um intervalo gerado por `range`:

```python
contador = 1
while contador <= 5:
    print(contador)
    contador += 1

for i in range(1, 6):    # de 1 até 5 (o 6 não entra)
    print(i)
```

Dentro dos laços, `break` interrompe a repetição, e `continue` pula para a próxima
volta.

### Estruturas de dados

| Estrutura | O que é | Exemplo |
| --- | --- | --- |
| Lista (`list`) | Coleção ordenada e **mutável** | `[1, 2, 3]` |
| Tupla (`tuple`) | Coleção ordenada e **imutável** | `(1, 2, 3)` |
| Dicionário (`dict`) | Pares de chave e valor | `{"nome": "Ana"}` |
| Conjunto (`set`) | Coleção sem repetição | `{1, 2, 3}` |

As **listas** são as mais usadas. Os índices começam em 0, e índices negativos
contam a partir do fim:

```python
notas = [7, 8, 9]
notas.append(6)          # adiciona no fim: [7, 8, 9, 6]

print(notas[0])          # 7 (primeiro)
print(notas[-1])         # 6 (último)
print(notas[1:3])        # [8, 9] (fatia: do índice 1 até antes do 3)
print(sorted(notas))     # [6, 7, 8, 9]
print(len(notas))        # 4
```

Os **dicionários** guardam valores acessados por uma chave, como uma ficha:

```python
aluno = {"nome": "Ana", "idade": 20}
aluno["curso"] = "TI"          # adiciona uma chave

print(aluno["nome"])           # Ana
for chave, valor in aluno.items():
    print(chave, valor)
```

Já um **conjunto** descarta repetições: `set([1, 2, 2, 3])` resulta em `{1, 2, 3}`.

### Compreensão de listas

Uma forma compacta e muito usada de criar listas a partir de outras é a
**compreensão de listas** (*list comprehension*):

```python
notas = [7, 8, 9, 6]

dobro = [n * 2 for n in notas]             # [14, 16, 18, 12]
aprovadas = [n for n in notas if n >= 7]   # [7, 8, 9]
```

### Funções

Funções são criadas com `def`. Os parâmetros podem ter **valores padrão**, usados
quando o chamador não informa nada:

```python
def somar(a, b):
    return a + b

def saudacao(nome, saudacao="Olá"):
    return f"{saudacao}, {nome}!"

print(somar(7, 3))             # 10
print(saudacao("Ana"))         # Olá, Ana!
print(saudacao("Ana", "Oi"))   # Oi, Ana!
```

### Módulos

Python vem com muitas funções prontas organizadas em **módulos**, que se usam com
`import`. Existem ainda milhares de pacotes de terceiros, instalados com o `pip`:

```python
import math

print(math.sqrt(16))   # 4.0
```

### Tratamento de erros

Quando algo dá errado, como converter um texto que não é número, Python gera um
**erro (exceção)**. Com `try` e `except`, o programa trata o erro em vez de parar:

```python
try:
    numero = int(input("Digite um número: "))
    print("O dobro é", numero * 2)
except ValueError:
    print("Isso não é um número.")
```

## Exemplo completo

Calcular a média de três notas e informar o resultado, juntando funções, decisão e
formatação:

```python
def media(notas):
    return sum(notas) / len(notas)

notas = [7, 8, 9]
m = media(notas)

if m >= 7:
    print(f"Média {m:.1f} - Aprovado")
else:
    print(f"Média {m:.1f} - Reprovado")
```

A função `media` soma as notas com `sum` e divide pela quantidade com `len`. Com as
notas 7, 8 e 9, a média é 8,0 e o programa imprime `Média 8.0 - Aprovado`. O
`:.1f` pede uma casa decimal.

## Python para análise de dados

Um dos maiores usos de Python é a análise de dados, com bibliotecas como **NumPy**,
para cálculos numéricos eficientes, **pandas**, para manipular tabelas
(*DataFrames*), e **Matplotlib**, para gráficos. Veja um exemplo com pandas, que
precisa de `pip install pandas`:

```python
import pandas as pd

alunos = pd.DataFrame({
    "nome": ["Ana", "Bruno", "Carla"],
    "nota": [8.5, 6.0, 9.2],
})

print(alunos["nota"].mean())          # média das notas, cerca de 7.9
print(alunos[alunos["nota"] >= 7])    # só os alunos com nota 7 ou mais (Ana e Carla)
```

O DataFrame do pandas é equivalente ao *data frame* de [R](/programacao/r/), e as
duas linguagens fazem análises parecidas. Essas bibliotecas são a base de áreas como
[Machine Learning](/machine-learning/), [Big Data](/big-data/) e
[mineração de dados](/analise/mineracao-de-dados/).

## Boas práticas

Siga a **PEP 8**, o guia de estilo oficial do Python: nomes descritivos em letras
minúsculas com sublinhado (`media_final`), indentação de 4 espaços e linhas curtas.
Código legível é código fácil de manter. Para projetos, é comum criar um **ambiente
virtual** (`venv`), que isola as bibliotecas de cada projeto e evita conflito de
versões.

## Onde Python é usado

Python aparece em **análise de dados** e **ciência de dados**, em **inteligência
artificial**, em **automação** de tarefas repetitivas (renomear arquivos, gerar
relatórios, preencher planilhas), em **desenvolvimento web** e em **scripts de
infraestrutura**. Por ser fácil de ler, também é muito usada para ensinar
programação.

## Revisão

- **Python** é uma linguagem interpretada, de sintaxe simples e muito versátil.
- Não é preciso declarar tipos, mas é preciso respeitar a **indentação**.
- `/` sempre resulta em float, `//` é a divisão inteira e `%` é o resto.
- O `input()` devolve **texto**, e é preciso converter para usar como número.
- **Listas** são mutáveis e **tuplas** são imutáveis. **Dicionários** guardam pares
  chave e valor.
- Funções usam `def`, e erros são tratados com `try` e `except`.
- Bibliotecas como **pandas** fazem de Python uma ferramenta central para dados.

## Exercícios

Tente responder antes de abrir o gabarito.

**1.** Quais são os resultados de `7 // 2` e de `7 % 2`?

<details>
<summary>Ver resposta</summary>

`7 // 2` é a divisão inteira e resulta em **3**. `7 % 2` é o resto da divisão e
resulta em **1**.

</details>

**2.** O que o `input()` devolve? O que fazer para usar o valor digitado em uma
conta?

<details>
<summary>Ver resposta</summary>

Sempre devolve **texto** (`str`). Para usar em contas, é preciso converter, como em
`int(input("Sua idade: "))`.

</details>

**3.** Dada `notas = [7, 8, 9, 6]`, quais são os valores de `notas[-1]` e de
`notas[1:3]`?

<details>
<summary>Ver resposta</summary>

`notas[-1]` é o último elemento, **6**. `notas[1:3]` é a fatia do índice 1 até antes
do 3, ou seja, **[8, 9]**.

</details>

**4.** Qual a diferença entre uma lista e uma tupla?

<details>
<summary>Ver resposta</summary>

A **lista** é mutável: seus elementos podem ser alterados, adicionados e removidos.
A **tupla** é imutável: depois de criada, não pode ser modificada.

</details>

**5.** Por que a indentação é importante em Python?

<details>
<summary>Ver resposta</summary>

Porque Python usa a indentação para delimitar os blocos de código (no lugar de
chaves). Ela faz parte da sintaxe, e uma indentação errada muda o significado do
programa ou gera erro.

</details>

**6.** Qual é o resultado de `[n * 2 for n in [1, 2, 3]]`?

<details>
<summary>Ver resposta</summary>

**[2, 4, 6]**. A compreensão de listas cria uma nova lista com o dobro de cada
elemento.

</details>

## Referências

- [Tutorial oficial de Python](https://docs.python.org/pt-br/3/tutorial/)
- [PEP 8: guia de estilo para código Python](https://peps.python.org/pep-0008/)
- [Documentação do pandas](https://pandas.pydata.org/docs/)
- Matthes, E. *Curso Intensivo de Python*. Novatec.
- Sweigart, A. *Automatize Tarefas Maçantes com Python*. Novatec.
