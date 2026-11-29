# Roteiro rápido para apresentar o trabalho

## Antes da apresentação

Abra o **x86 Native Tools Command Prompt** e execute:

```bat
cd /d "caminho\da\pasta\macslang-a3-c"
compilar.bat
```

Depois confirme:

```bat
build\macsc.exe exemplos\fatorial.macs --check
build\macsc.exe exemplos\fatorial.macs
build\fatorial.exe
```

Digite `5`.

## Demonstração recomendada

### 1. Arquitetura em uma frase

"A linguagem MACSLang é transformada em uma sequência de tokens, depois em uma árvore, depois em C11 e finalmente em um executável Windows x86."

### 2. Léxico

```bat
build\macsc.exe exemplos\fatorial.macs --tokens
```

Aponte para um nome, um número, uma palavra reservada e o marcador `EOF`.

### 3. Sintático

```bat
build\macsc.exe exemplos\fatorial.macs --ast
```

Mostre uma função, um parâmetro, uma declaração e o nó `Para`. Explique que os campos `esq` e `dir` representam os lados de uma expressão.

### 4. Semântico

```bat
build\macsc.exe exemplos\fatorial.macs --check
build\macsc.exe exemplos\invalidos\tipo.macs --check
```

Explique: o código válido passa; o inválido informa fase, linha e coluna.

### 5. Geração

```bat
build\macsc.exe exemplos\fatorial.macs --emit-c build\fatorial.c
```

Abra o C gerado e mostre uma variável interna, um `for` ou `while` e uma chamada ao runtime.

### 6. Execução

```bat
build\macsc.exe exemplos\fatorial.macs -o build\fatorial.exe
build\fatorial.exe
```

Digite `5` e mostre `120`.

### 7. Arquitetura do resultado

```bat
dumpbin /headers build\fatorial.exe | findstr /i machine
```

Procure `14C machine (x86)`.

## Perguntas que podem aparecer

### Por que existem quatro módulos?

Porque o PDF pede fases independentes. Uma fase recebe uma representação e entrega outra.

### Por que C em vez de gerar assembly diretamente?

O enunciado permite C e dispensa código intermediário e otimização. C11 é uma saída de geração simples. O próprio MSVC converte o C para assembly e código de máquina.

### Como funciona a precedência?

O parser usa prioridades. Operadores com prioridade maior são colocados mais abaixo na árvore.

### Como o programa sabe que uma variável existe?

A análise semântica guarda os nomes em uma tabela por escopo.

### Como o for vira C?

Os campos `inicio`, `expr` e `passo` da AST são escritos dentro de `for ( ...; ...; ... )`.

### Como o programa gera texto para o usuário?

O módulo `runtime/macs_runtime.c` fornece leitura, conversão e concatenação.

### Qual é a parte mais importante do código?

Para explicar o projeto, use nesta ordem:

1. `src/main.c` — inicia o fluxo;
2. `src/lexer.c` — cria tokens;
3. `src/parser.c` — cria a árvore;
4. `src/semantico.c` — confere nomes e tipos;
5. `src/gerador.c` — escreve C;
6. `src/windows.c` — chama o compilador MSVC;
7. `runtime/macs_runtime.c` — apoio ao programa gerado.
