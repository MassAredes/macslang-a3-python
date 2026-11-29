# Gramática resumida da MACSLang

Este documento apresenta a estrutura da linguagem em uma forma curta, adequada para estudo e apresentação. A gramática completa é construída pelas funções de `src/parser.c`.

## Tipos

- `int`: número inteiro de 64 bits;
- `float`: número decimal;
- `char`: um único caractere ASCII;
- `bool`: `true` ou `false`;
- `string`: texto entre aspas duplas.

## Programa

Um programa pode conter declarações, estruturas de controle, chamadas e funções:

```text
programa = { função | comando }*
```

Os comandos principais são executados antes das funções ou em seguida à definição delas. Para efeitos de execução, o compilador organiza o que foi escrito em uma função `main` no C gerado.

## Declaração

```text
var nome: tipo;
var nome: tipo = expressão;
```

Exemplo:

```text
var idade: int = 20;
var nome: string;
```

O nome não pode ser declarado duas vezes no mesmo bloco.

## Entrada e saída

```text
print(expressão);
input(variável);
```

Exemplos:

```text
print("Resultado:");
print(idade);
input(idade);
```

## Atribuição

```text
nome = expressão;
```

O tipo do valor atribuído deve coincidir com o tipo da variável. O único valor numérico convertido automaticamente é `int` para `float`.

## Condicionais

```text
if (condição) {
    comandos
} else {
    comandos
}
```

O `else` é opcional. A condição precisa produzir `bool`.

## Laços

```text
while (condição) {
    comandos
}
```

```text
for (inicialização; condição; incremento) {
    comandos
}
```

As três partes do `for` são permitidas, inclusive vazias.

## Funções

```text
func nome(parâmetro: tipo): tipo_retorno {
    comandos
    return expressão;
}
```

Exemplo:

```text
func dobro(n: int): int {
    return n * 2;
}
```

A chamada é escrita assim:

```text
dobro(7)
```

Uma função precisa ser chamada com a quantidade e os tipos corretos de argumentos. Funções que declaram um retorno precisam retornar em todos os caminhos que garantem execução.

## Expressões

A linguagem aceita literais, variáveis, chamadas e operadores:

```text
literal
nome
nome(argumentos)
! expressão
- expressão
expressão operador expressão
(expressão)
```

Precedência, da menor para a maior:

| Prioridade | Operadores |
|---|---|
| 1 | `||` |
| 2 | `&&` |
| 3 | `==`, `!=` |
| 4 | `<`, `>`, `<=`, `>=` |
| 5 | `+`, `-` |
| 6 | `*`, `/`, `%` |

Operadores da mesma prioridade são avaliados da esquerda para a direita. Parênteses podem ser usados para alterar a ordem.

## Comentários

```text
// comentário até o fim da linha

/* comentário
   em várias linhas */
```

## Símbolos simples

```text
+ - * / % = ! < > ( ) { } : ; ,
```

Símbolos compostos reconhecidos: `==`, `!=`, `<=`, `>=`, `&&`, `||`.
