# 🧩 MACSLang — Compilador para Windows x86 (Trabalho A3)

Compilador da primeira versão da **MACSLang**, linguagem **imperativa e estruturada** com tipagem estática. Ele lê um arquivo `.macs`, passa pelas **4 fases exigidas** (léxico, sintático, semântico e gerador de código) e produz um executável **Windows x86 de 32 bits**.

- **UC:** Teoria da Computação e Compiladores · UniBH · Prof. Otaviano Martins Monteiro
- **Integrantes:** *(preencher)*
- **Implementação:** C11 + MSVC (`cl.exe`) para geração do executável Windows x86

> **Como usar este guia:** clique nos botões coloridos abaixo para abrir diretamente o arquivo ou trecho correspondente no repositório.  
> 🔵 Léxico · 🟢 Sintático · 🟠 Semântico · 🔴 Gerador · 🟣 Orquestração

---

## 📑 Índice

1. [Visão geral: as 4 fases](#1--visão-geral-as-4-fases)
2. [Fase 1 — Analisador Léxico](#2--fase-1--analisador-léxico)
3. [Fase 2 — Analisador Sintático](#3--fase-2--analisador-sintático)
4. [Fase 3 — Analisador Semântico](#4--fase-3--analisador-semântico)
5. [Fase 4 — Gerador de Código](#5--fase-4--gerador-de-código)
6. [Orquestração: `main.c` e integração Windows x86](#6--orquestração-mainc-e-integração-windows-x86)
7. [Qual fase pega cada erro](#7--qual-fase-pega-cada-erro)
8. [Mapa dos arquivos do projeto](#8--mapa-dos-arquivos-do-projeto)
9. [Como executar e testar](#9--como-executar-e-testar)

---

## 1. 🔀 Visão geral: as 4 fases

Cada fase é implementada em um **módulo separado**, conforme o enunciado exige, onde a saída de uma etapa alimenta a próxima:

```text
fonte .macs ──► tokens ──► árvore (AST) ──► árvore verificada ──► código / saída ──► .exe x86
                FASE 1       FASE 2             FASE 3               FASE 4          cl.exe
                Léxico       Sintático          Semântico            Gerador
```

| Fase | Módulo | Botão |
|---|---|---|
| 1️⃣ Analisador léxico | `src/lexer.c` | [![lexer.c](https://img.shields.io/badge/lexer.c-abrir_arquivo-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c) |
| 2️⃣ Analisador sintático | `src/parser.c` | [![parser.c](https://img.shields.io/badge/parser.c-abrir_arquivo-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| 3️⃣ Analisador semântico | `src/semantico.c` | [![semantico.c](https://img.shields.io/badge/semantico.c-abrir_arquivo-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c) |
| 4️⃣ Gerador de código | `src/gerador.c` | [![gerador.c](https://img.shields.io/badge/gerador.c-abrir_arquivo-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c) |
| 🧵 Liga as fases e chama o `cl.exe` | `src/main.c` | [![main.c](https://img.shields.io/badge/main.c-abrir_arquivo-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c) |

**Onde `main.c` orquestra cada fase:**

[![Chama a Fase 1 (léxico)](https://img.shields.io/badge/Chama_a_Fase_1_(l%C3%A9xico)-ver_c%C3%B3digo-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c)
[![Chama a Fase 2 (sintático)](https://img.shields.io/badge/Chama_a_Fase_2_(sint%C3%A1tico)-ver_c%C3%B3digo-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c)
[![Chama a Fase 3 (semântico)](https://img.shields.io/badge/Chama_a_Fase_3_(sem%C3%A2ntico)-ver_c%C3%B3digo-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c)
[![Chama a Fase 4 (gerador)](https://img.shields.io/badge/Chama_a_Fase_4_(gerador)-ver_c%C3%B3digo-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c)

**Requisitos da linguagem (do enunciado) e onde cada um é tratado:**

| Requisito do enunciado | Fase | Botão |
|---|---|---|
| Tipos `int`, `float`, `char`, `bool`, `string` | Léxico | [![Tipos e palavras reservadas](https://img.shields.io/badge/Tipos_e_palavras_reservadas-lexer.c-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c) |
| `var nome: tipo = valor;` | Sintático | [![Declaração de variável](https://img.shields.io/badge/Declara%C3%A7%C3%A3o_de_vari%C3%A1vel-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| `print(...)` e `input(...)` | Sintático | [![print e input](https://img.shields.io/badge/print_e_input-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| `if / else` | Sintático | [![Condicional](https://img.shields.io/badge/Condicional-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| `while` | Sintático | [![Laço while](https://img.shields.io/badge/La%C3%A7o_while-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| `for (init; cond; incr)` | Sintático | [![Laço for](https://img.shields.io/badge/La%C3%A7o_for-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| `func nome(p: tipo): tipo { return ...; }` | Sintático | [![Declaração de função](https://img.shields.io/badge/Declara%C3%A7%C3%A3o_de_fun%C3%A7%C3%A3o-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| **Tipagem estática** | Semântico | [![Verificação de tipos](https://img.shields.io/badge/Verifica%C3%A7%C3%A3o_de_tipos-semantico.c-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c) |
| Alvo **x86 / Windows** | Gerador + Windows | [![Alvo x86](https://img.shields.io/badge/Alvo_Windows_x86-windows.c-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/windows.c) |

---

## 2. 🔤 Fase 1 — Analisador Léxico

**Arquivo:** [![lexer.c](https://img.shields.io/badge/lexer.c-abrir_arquivo-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c)

Lê o texto do programa **caractere por caractere** e o transforma numa lista de **tokens** (palavra reservada, identificador, número, texto, operador, símbolo). Cada token guarda **linha e coluna**. Espaços e comentários (`//` e `/* */`) são ignorados.

[![Analisador Léxico completo](https://img.shields.io/badge/Analisador_L%C3%A9xico_completo-lexer.c-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c)

| O que faz | Botão |
|---|---|
| Define **palavras reservadas**, tipos, operadores duplos (`==`, `<=`, `&&`...) e símbolos | [![Tabelas de tokens](https://img.shields.io/badge/Tabelas_de_tokens-lexer.c-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c) |
| Estruturas de **Token** e tipos compartilhados | [![compilador.h](https://img.shields.io/badge/Estruturas_Token-compilador.h-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/compilador.h) |
| Anda pelo texto e controla **linha e coluna** | [![Avanço e posição](https://img.shields.io/badge/Linha_e_coluna-lexer.c-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c) |
| **Laço principal**: ignora espaços/comentários e extrai o próximo token | [![Laço principal](https://img.shields.io/badge/Leitura_de_tokens-lexer.c-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c) |
| Reconhece **identificador** ou palavra reservada | [![Identificadores](https://img.shields.io/badge/Identificadores-lexer.c-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c) |
| Reconhece número **inteiro** e **real** (`3` e `3.14`) | [![Números](https://img.shields.io/badge/N%C3%BAmeros-lexer.c-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c) |
| Reconhece **operadores** e símbolos; **símbolo inválido gera erro léxico** | [![Operadores e erro](https://img.shields.io/badge/Operadores_e_erro-lexer.c-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c) |
| Lê `"texto"` e `'c'` com escapes (`\n`, `\t`...) | [![Literais](https://img.shields.io/badge/Literais-lexer.c-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c) |

**Como funciona:**
1. O lexer percorre o buffer do código-fonte mantendo índice, linha e coluna.
2. Espaços em branco e comentários (`//` e `/* */`) são descartados antes de iniciar cada token.
3. Conforme o caractere inicial, classifica palavras reservadas, identificadores, números, literais ou operadores.
4. Operadores compostos de dois caracteres (como `<=`, `==`, `&&`) são verificados antes dos simples.
5. Qualquer caractere fora do alfabeto da MACSLang (ex.: `@`) interrompe a compilação com **erro léxico** indicando linha e coluna.

---

## 3. 🌳 Fase 2 — Analisador Sintático

**Arquivo:** [![parser.c](https://img.shields.io/badge/parser.c-abrir_arquivo-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c)

Recebe os tokens e confere se a **ordem** respeita a gramática da MACSLang. Se estiver certa, monta a **árvore sintática abstrata (AST)**. É um parser **descendente recursivo**: cada construção da linguagem possui uma rotina dedicada.

[![Analisador Sintático completo](https://img.shields.io/badge/Analisador_Sint%C3%A1tico_completo-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c)

| O que faz | Botão |
|---|---|
| **Ponto de entrada**: organiza declarações de funções e comandos do programa | [![Análise do programa](https://img.shields.io/badge/An%C3%A1lise_do_programa-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| Consome tokens esperados e dispara **erro sintático** quando falta pontuação | [![Verificação de tokens](https://img.shields.io/badge/Consumo_e_erros-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| **Funções**: `func nome(p: tipo): tipo { }` | [![Declaração de função](https://img.shields.io/badge/Fun%C3%A7%C3%B5es-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| **Blocos** `{ ... }` e seleção de comandos | [![Blocos e comandos](https://img.shields.io/badge/Blocos_e_comandos-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| Estruturas de controle: `if / else`, `while` e `for` | [![Controle de fluxo](https://img.shields.io/badge/if_%2F_while_%2F_for-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| `var nome: tipo = valor;` e atribuições | [![Variáveis](https://img.shields.io/badge/Declara%C3%A7%C3%A3o_e_atribui%C3%A7%C3%A3o-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| **Expressões** respeitando precedência (`*` antes de `+`), unários e chamadas | [![Expressões](https://img.shields.io/badge/Express%C3%B5es-parser.c-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| **Nós da AST** (criação e gerenciamento da árvore) | [![arvore.c](https://img.shields.io/badge/arvore.c-abrir_arquivo-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/arvore.c) |

**Como funciona (precedência):** a hierarquia de chamadas do parser resolve operadores de maior precedência antes dos de menor precedência, fazendo `2 + 3 * 4` gerar a estrutura:

```text
Saida
└─ Binario +
   ├─ Literal 2
   └─ Binario *
      ├─ Literal 3
      └─ Literal 4
```

---

## 4. 🔍 Fase 3 — Analisador Semântico

**Arquivo:** [![semantico.c](https://img.shields.io/badge/semantico.c-abrir_arquivo-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c)

Percorre a AST conferindo o que a sintaxe **não** consegue validar: **tipos**, **escopos**, variáveis e funções declaradas, quantidade e tipo de argumentos, tipo do `return` e retorno garantido em funções.

[![Analisador Semântico completo](https://img.shields.io/badge/Analisador_Sem%C3%A2ntico_completo-semantico.c-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c)

| O que faz | Botão |
|---|---|
| **Registra assinaturas das funções** antes de validar corpos (permite recursão e chamadas posteriores) | [![Registro de funções](https://img.shields.io/badge/Registro_de_fun%C3%A7%C3%B5es-semantico.c-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c) |
| **Tabela de símbolos** e pilha de escopos (bloqueia redeclaração e uso sem declaração) | [![Tabela de símbolos](https://img.shields.io/badge/Escopos_e_s%C3%ADmbolos-semantico.c-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c) |
| **Compatibilidade de tipos** em atribuições, argumentos e retorno | [![Compatibilidade de tipos](https://img.shields.io/badge/Compatibilidade_de_tipos-semantico.c-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c) |
| Exige condição **bool** em `if`, `while` e `for` | [![Condições booleanas](https://img.shields.io/badge/Condi%C3%A7%C3%B5es_bool-semantico.c-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c) |
| Validação de **expressões e operadores** (`+ - * / % < == && \|\|`) | [![Operadores e expressões](https://img.shields.io/badge/Operadores_e_express%C3%B5es-semantico.c-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c) |

**Regras de tipo dos operadores:**

| Operador | Aceita | Resultado |
|---|---|---|
| `+` | `string` com `string` / textos | `string` (concatenação) |
| `+ - * /` | `int` / `float` | `float` se algum for `float`, senão `int` |
| `%` | `int` com `int` | `int` |
| `< <= > >=` | números | `bool` |
| `== !=` | tipos iguais ou dois números | `bool` |
| `&& \|\|` | `bool` com `bool` | `bool` |

---

## 5. ⚙️ Fase 4 — Gerador de Código

**Arquivo:** [![gerador.c](https://img.shields.io/badge/gerador.c-abrir_arquivo-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c)

Percorre a AST **já verificada** e emite o código equivalente em **C11** vinculado ao runtime da MACSLang. Em seguida, o compilador aciona o toolchain MSVC (`cl.exe`) para produzir o executável final **Windows x86 (32 bits)**.

[![Gerador de Código completo](https://img.shields.io/badge/Gerador_de_C%C3%B3digo_completo-gerador.c-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c)

| O que faz | Botão |
|---|---|
| **Mapeamento de tipos** MACSLang → C (`int`, `float`, `char`, `bool`, `string`) | [![Mapeamento de tipos](https://img.shields.io/badge/Mapeamento_de_tipos-gerador.c-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c) |
| Emissão de **protótipos, funções e `main`** | [![Estrutura do programa](https://img.shields.io/badge/Fun%C3%A7%C3%B5es_e_main-gerador.c-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c) |
| Tradução de **comandos** (`if`, `while`, `for`, `return`, `print`, `input`) | [![Comandos](https://img.shields.io/badge/Comandos-gerador.c-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c) |
| Tradução de **expressões**, chamadas e operações com strings | [![Expressões](https://img.shields.io/badge/Express%C3%B5es-gerador.c-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c) |
| **Runtime em C**: rotinas de entrada (`input`) e manipulação de strings | [![macs_runtime.c](https://img.shields.io/badge/macs__runtime.c-abrir_arquivo-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/runtime/macs_runtime.c) [![macs_runtime.h](https://img.shields.io/badge/macs__runtime.h-abrir_arquivo-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/runtime/macs_runtime.h) |

---

## 6. 🧵 Orquestração: `main.c` e integração Windows x86

| O que faz | Botão |
|---|---|
| **Ponto de entrada (`main.c`)**: lê argumentos e encadeia Léxico → Sintático → Semântico → Gerador | [![main.c](https://img.shields.io/badge/main.c-abrir_arquivo-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c) |
| **Integração Windows / x86 (`windows.c`)**: localização/execução do `cl.exe` e geração do `.exe` 32 bits | [![windows.c](https://img.shields.io/badge/windows.c-abrir_arquivo-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/windows.c) |
| **Utilitários (`apoio.c`)**: manipulação de strings, buffers e mensagens de erro | [![apoio.c](https://img.shields.io/badge/apoio.c-abrir_arquivo-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/apoio.c) |
| **Script de build (`compilar.bat`)**: compila o próprio compilador MACSLang | [![compilar.bat](https://img.shields.io/badge/compilar.bat-abrir_arquivo-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/compilar.bat) |

---

## 7. ❌ Qual fase pega cada erro

Cada arquivo em `exemplos/invalidos/` contém **um único erro** proposital para demonstrar cada fase bloqueando problemas específicos:

| Arquivo | Erro | Fase que barra | Botão |
|---|---|---|---|
| `simbolo.macs` | caractere `@` | 🔵 Léxico | [![simbolo.macs](https://img.shields.io/badge/simbolo.macs-abrir_arquivo-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/exemplos/invalidos/simbolo.macs) |
| `pontuacao.macs` | `;` ausente | 🟢 Sintático | [![pontuacao.macs](https://img.shields.io/badge/pontuacao.macs-abrir_arquivo-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/exemplos/invalidos/pontuacao.macs) |
| `tipo.macs` | texto atribuído a `int` | 🟠 Semântico | [![tipo.macs](https://img.shields.io/badge/tipo.macs-abrir_arquivo-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/exemplos/invalidos/tipo.macs) |

Quando uma fase detecta um erro, a compilação **interrompe imediatamente** naquela etapa e exibe a fase, linha e coluna do problema.

---

## 8. 🗂️ Mapa dos arquivos do projeto

| Arquivo | Para que serve |
|---|---|
| [![main.c](https://img.shields.io/badge/src%2Fmain.c-abrir_arquivo-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c) | Entrada do compilador e orquestração das 4 fases |
| [![lexer.c](https://img.shields.io/badge/src%2Flexer.c-abrir_arquivo-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c) | **Fase 1** — análise léxica |
| [![parser.c](https://img.shields.io/badge/src%2Fparser.c-abrir_arquivo-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) | **Fase 2** — análise sintática |
| [![semantico.c](https://img.shields.io/badge/src%2Fsemantico.c-abrir_arquivo-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c) | **Fase 3** — análise semântica |
| [![gerador.c](https://img.shields.io/badge/src%2Fgerador.c-abrir_arquivo-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c) | **Fase 4** — geração de código |
| [![arvore.c](https://img.shields.io/badge/src%2Farvore.c-abrir_arquivo-lightgrey?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/arvore.c) | Estrutura e manipulação da árvore sintática (AST) |
| [![apoio.c](https://img.shields.io/badge/src%2Fapoio.c-abrir_arquivo-lightgrey?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/apoio.c) | Funções auxiliares de memória, texto e diagnóstico |
| [![compilador.h](https://img.shields.io/badge/src%2Fcompilador.h-abrir_arquivo-lightgrey?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/compilador.h) | Estruturas compartilhadas entre todas as fases |
| [![plataforma.h](https://img.shields.io/badge/src%2Fplataforma.h-abrir_arquivo-lightgrey?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/plataforma.h) | Definições de compatibilidade de plataforma |
| [![windows.c](https://img.shields.io/badge/src%2Fwindows.c-abrir_arquivo-lightgrey?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/windows.c) | Integração com toolchain MSVC (`cl.exe`) para Windows x86 |
| [![macs_runtime.c](https://img.shields.io/badge/runtime%2Fmacs__runtime.c-abrir_arquivo-lightgrey?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/runtime/macs_runtime.c) / [![macs_runtime.h](https://img.shields.io/badge/runtime%2Fmacs__runtime.h-abrir_arquivo-lightgrey?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/runtime/macs_runtime.h) | Rotinas C linkadas ao executável gerado (entrada e strings) |
| [![fatorial.macs](https://img.shields.io/badge/fatorial.macs-abrir_arquivo-success?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/exemplos/fatorial.macs) | Exemplo do enunciado com laço `for` e função |
| [![calculadora.macs](https://img.shields.io/badge/calculadora.macs-abrir_arquivo-success?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/exemplos/calculadora.macs) | Exemplo com `if/else` |
| [![media.macs](https://img.shields.io/badge/media.macs-abrir_arquivo-success?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/exemplos/media.macs) | Exemplo com `string`, `float`, `bool`, `char` |
| [![integracao.macs](https://img.shields.io/badge/integracao.macs-abrir_arquivo-success?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/testes/integracao.macs) / [![testar.ps1](https://img.shields.io/badge/testar.ps1-abrir_arquivo-success?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/testes/testar.ps1) | Teste de integração e script automatizado |
| [![COMO_FUNCIONA.md](https://img.shields.io/badge/COMO__FUNCIONA.md-abrir_arquivo-informational?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/docs/COMO_FUNCIONA.md) | Guia: um programa pequeno passando pelas 4 fases |
| [![EXPLICACAO_DO_CODIGO.md](https://img.shields.io/badge/EXPLICACAO__DO__CODIGO.md-abrir_arquivo-informational?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/docs/EXPLICACAO_DO_CODIGO.md) | Explicação detalhada do código bloco por bloco |
| [![GRAMATICA.md](https://img.shields.io/badge/GRAMATICA.md-abrir_arquivo-informational?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/docs/GRAMATICA.md) | Especificação formal da gramática da MACSLang |
| [![RELATORIO.md](https://img.shields.io/badge/RELATORIO.md-abrir_arquivo-informational?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/docs/RELATORIO.md) | Relatório técnico do trabalho |

---

## 9. ▶️ Como executar e testar

### 9.1 Preparar o terminal

É necessário ter o **Visual Studio Build Tools / Visual Studio** com suporte a **C/C++ x86** instalado.

1. No menu Iniciar, abra **x86 Native Tools Command Prompt for VS** (use o prompt **x86**, não x64).
2. Entre na pasta do projeto e compile o compilador:

```bat
cd /d "caminho\da\pasta\macslang-a3-python"
compilar.bat
where cl
```

### 9.2 Compilar e rodar os exemplos

Use o executável do compilador gerado pelo `compilar.bat` para compilar os arquivos `.macs` em `exemplos/` e verificar a arquitetura x86 do `.exe` resultante:

```bat
dumpbin /headers build\fatorial.exe | findstr /i machine
```

Procure na saída por `14C machine (x86)` para comprovar que o binário gerado é Windows x86 de 32 bits.

### 9.3 Programas de teste

| Programa | Entrada | Resultado esperado |
|---|---|---|
| `exemplos/fatorial.macs` | `5` | `O fatorial de 5 é 120` |
| `exemplos/calculadora.macs` | `7` ou `-3` | `Dobro: 14` ou `Número negativo. Dobro: -6` |
| `exemplos/media.macs` | `Ana Maria`, `6`, `7`, `8` | `Ana Maria teve média 7`, `Situação: A`, `Aprovado: true` |

### 9.4 Testes automatizados

```powershell
powershell -ExecutionPolicy Bypass -File testes\testar.ps1
```

### 💡 Roteiro sugerido para a apresentação

1. Mostrar `exemplos/fatorial.macs` e exibir a saída da **Fase 1** (tokens) em `src/lexer.c`.
2. Exibir a estrutura gerada na **Fase 2** (AST) e a precedência de operadores em `src/parser.c`.
3. Testar os 3 arquivos de `exemplos/invalidos/` para demonstrar cada **fase** barrando um tipo específico de erro.
4. Compilar `fatorial.macs`, executar com entrada `5` e confirmar `14C machine (x86)` via `dumpbin`.

---

<sub>Tecnologias: C11 · MSVC (`cl.exe`) · Windows x86</sub>  
Repositório: [https://github.com/MassAredes/macslang-a3-python/tree/feature/macslang-c](https://github.com/MassAredes/macslang-a3-python/tree/feature/macslang-c)