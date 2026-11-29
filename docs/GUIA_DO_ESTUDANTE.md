# Guia do estudante: como entender o compilador

Este projeto foi organizado para parecer uma implementação feita por um estudante no início do estudo de compiladores. A ideia não é usar um método industrial complexo: o programa é dividido em etapas pequenas, com estruturas comuns de C e percursos diretos pelos dados.

## Primeira regra

Um compilador não entende o programa inteiro de uma vez. Ele transforma o texto várias vezes:

```text
texto
  -> lista de tokens
  -> árvore de comandos e expressões
  -> árvore com tipos conferidos
  -> texto em C
  -> executável Windows
```

Cada seta corresponde a uma parte estudável do projeto.

## Comece por estes três arquivos

1. `src/lexer.c`: transforma texto em categorias como nome, número e símbolo.
2. `src/parser.c`: transforma a sequência em uma árvore com `expressão`, `comando`, `função` e `bloco`.
3. `src/gerador.c`: transforma essa árvore em texto C.

Depois veja `src/semantico.c`, que verifica tipos e nomes já usados em declarações.

## A ideia de cada estrutura

### Token

Um token é uma parte pequena do fonte:

```text
var
n
:
int
=
5
;
```

Cada token guarda o texto e a posição da linha e da coluna.

### Expressão

Uma expressão produz um valor:

```text
5
n + 2
fatorial(5)
```

Ela é guardada em uma árvore. Em `n + 2 * 3`, o nó `*` aparece abaixo do nó `+`, representando a multiplicação antes da soma.

### Comando

Um comando diz o que fazer:

```text
var n: int = 5;
print(n);
if (n > 0) { print(n); }
```

A estrutura `Cmd` guarda a classe do comando e os dados necessários para executar ou gerar a tradução.

### Símbolo

Um símbolo é o registro de um nome declarado:

```text
nome = n
tipo = int
identificador interno = número usado pelo C
```

A tabela de símbolos existe durante a análise semântica. Ela começa no bloco atual e procura nos blocos externos quando necessário.

## Como ler o código

Abra um arquivo e procure a função principal:

| Arquivo | Função principal | Entrada | Saída |
|---|---|---|---|
| `lexer.c` | `lexar()` | texto do fonte | vetor de tokens |
| `parser.c` | `analisar_sintaxe()` | vetor de tokens | programa com árvore |
| `semantico.c` | `analisar_semantica()` | programa | tipos e nomes conferidos |
| `gerador.c` | `gerar_c()` | programa conferido | código C11 |
| `windows.c` | `gerar_executavel()` | programa conferido | arquivo `.exe` |

Não tente aprender todos os detalhes ao mesmo tempo. Primeiro acompanhe um exemplo pequeno pelos modos:

```bat
build\macsc.exe exemplos\fatorial.macs --tokens
build\macsc.exe exemplos\fatorial.macs --ast
build\macsc.exe exemplos\fatorial.macs --check
build\macsc.exe exemplos\fatorial.macs --emit-c build\fatorial.c
```

## Conceitos usados, sem exagero

- **Estrutura de dados:** vetores, ponteiros e listas ligadas;
- **Recursão:** usada para ler expressões e percorrer blocos;
- **Precedência:** decide quais operações aparecem mais abaixo na árvore;
- **Escopo:** limita o uso de nomes a blocos;
- **Tipagem:** impede operações incompatíveis antes da geração;
- **Tradução:** transforma cada nó da árvore em C;
- **Trabalho com plataforma:** o módulo Windows localiza o `cl.exe` e chama o vinculador.

## O que pode ser simplificado em uma apresentação

Não é necessário explicar todo `_CrtDumpMemoryLeaks`, preservação de arquivo ou validação PE como conceito central. Eles são recursos adicionais de robustez. Para a apresentação, explique:

1. o programa passa pelas quatro fases;
2. cada fase está em um módulo separado;
3. as estruturas ligam os dados entre os módulos;
4. o gerador cria C11;
5. o MSVC cria o executável x86;
6. a entrada e saída usam um pequeno runtime C.

O PDF exige explicar o código. Os principais pontos para mostrar são `ler_token`, `expressao`, `comando`, `verificar_expr`, `verificar_cmd` e `gerar_c`.
