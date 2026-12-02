# 🧩 MACSLang — Compilador para Windows x86 (Trabalho A3)

Compilador da primeira versão da **MACSLang**, linguagem **imperativa e estruturada** com tipagem estática. Ele lê um arquivo `.macs`, passa pelas **4 fases exigidas** (léxico, sintático, semântico e gerador de código) e produz um executável **Windows x86 de 32 bits**.

- **UC:** Teoria da Computação e Compiladores · UniBH · Prof. Otaviano Martins Monteiro
- **Integrantes:** *(preencher)*
- **Implementação:** C11 + MSVC (`cl.exe`) para o compilador e para o executável final Windows x86

> **Como usar este guia:** clique nos botões coloridos abaixo. Cada um abre o arquivo de código no GitHub **já com as linhas destacadas**.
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

Cada fase é um **módulo separado** em C, como o enunciado exige. A saída de uma é a entrada da próxima:

```text
fonte .macs ──► tokens ──► árvore (AST) ──► árvore verificada ──► código C11 ──► .exe x86
                FASE 1       FASE 2             FASE 3               FASE 4        cl.exe
                Léxico       Sintático          Semântico            Gerador
```

| Fase | Módulo | Botão |
|---|---|---|
| 1️⃣ Analisador léxico | `src/lexer.c` | [![lexer.c](https://img.shields.io/badge/lexer.c-abrir_arquivo-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c) |
| 2️⃣ Analisador sintático | `src/parser.c` | [![parser.c](https://img.shields.io/badge/parser.c-abrir_arquivo-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) |
| 3️⃣ Analisador semântico | `src/semantico.c` | [![semantico.c](https://img.shields.io/badge/semantico.c-abrir_arquivo-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c) |
| 4️⃣ Gerador de código | `src/gerador.c` | [![gerador.c](https://img.shields.io/badge/gerador.c-abrir_arquivo-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c) |
| 🧵 Liga as fases e chama o `cl.exe` | `src/main.c` | [![main.c](https://img.shields.io/badge/main.c-abrir_arquivo-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c) |

**Onde `main.c` chama cada fase** (cada etapa encadeada em `compilar`):

[![Chama a Fase 1 (léxico)](https://img.shields.io/badge/Chama_a_Fase_1_(léxico)-linhas_92–96-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c#L92-L96)
[![Chama a Fase 2 (sintático)](https://img.shields.io/badge/Chama_a_Fase_2_(sintático)-linhas_98–102-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c#L98-L102)
[![Chama a Fase 3 (semântico)](https://img.shields.io/badge/Chama_a_Fase_3_(semântico)-linhas_104–108-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c#L104-L108)
[![Chama a Fase 4 (gerador)](https://img.shields.io/badge/Chama_a_Fase_4_(gerador)-linhas_110–130-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c#L110-L130)

**Requisitos da linguagem (do enunciado) e onde cada um é tratado:**

| Requisito do enunciado | Fase | Botão |
|---|---|---|
| Tipos `int`, `float`, `char`, `bool`, `string` | Léxico | [![Tipos e palavras reservadas](https://img.shields.io/badge/Tipos_e_palavras_reservadas-linhas_10–42-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c#L10-L42) |
| `var nome: tipo = valor;` | Sintático | [![Declaração de variável](https://img.shields.io/badge/Declaração_de_variável-linhas_150–172-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L150-L172) |
| `print(...)` e `input(...)` | Sintático | [![print e input](https://img.shields.io/badge/print_e_input-linhas_125–148-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L125-L148) |
| `if / else` | Sintático | [![Condicional](https://img.shields.io/badge/Condicional-linhas_98–112-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L98-L112) |
| `while` | Sintático | [![Laço while](https://img.shields.io/badge/Laço_while-linhas_114–123-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L114-L123) |
| `for (init; cond; incr)` | Sintático | [![Laço for](https://img.shields.io/badge/Laço_for-linhas_174–205-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L174-L205) |
| `func nome(p: tipo): tipo { return ...; }` | Sintático | [![Declaração de função](https://img.shields.io/badge/Declaração_de_função-linhas_55–82-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L55-L82) |
| **Tipagem estática** | Semântico | [![Verificação de tipos](https://img.shields.io/badge/Verificação_de_tipos-linhas_245–305-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c#L245-L305) |
| Alvo **x86 / Windows** | Gerador + Windows | [![Linker x86](https://img.shields.io/badge/Linker_x86-linhas_160–245-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/windows.c#L160-L245) |

---

## 2. 🔤 Fase 1 — Analisador Léxico

**Arquivo:** [![lexer.c](https://img.shields.io/badge/lexer.c-abrir_arquivo-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c)

Lê o texto do programa **caractere por caractere** e o transforma numa lista dinâmica de **tokens** (palavra reservada, identificador, número, texto, operador, símbolo). Cada token guarda **linha e coluna**. Espaços e comentários (`//` e `/* */`) são ignorados.

[![Analisador léxico completo](https://img.shields.io/badge/Analisador_léxico_completo-linhas_1–265-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c#L1-L265)

| O que faz | Botão |
|---|---|
| Define **palavras reservadas**, tipos, operadores duplos (`==`, `<=`, `&&`...) e símbolos | [![Tabelas de tokens](https://img.shields.io/badge/Tabelas_de_tokens-linhas_10–42-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c#L10-L42) |
| Struct **Token** (`tipo`, `texto`, `linha`, `coluna`) e `TipoToken` | [![Struct Token](https://img.shields.io/badge/Struct_Token-linhas_15–48-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/compilador.h#L15-L48) |
| Anda pelo buffer e **atualiza linha e coluna** (`olhar` / `avancar`) | [![olhar e avancar](https://img.shields.io/badge/olhar_e_avancar-linhas_44–72-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c#L44-L72) |
| **Laço principal** (`analisar_lexico`): pula espaços/comentários e extrai tokens | [![Função analisar_lexico](https://img.shields.io/badge/Função_analisar__lexico-linhas_215–265-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c#L215-L265) |
| Pula comentários de linha (`//`) e bloco (`/* ... */`) | [![Comentários](https://img.shields.io/badge/Comentários-linhas_74–108-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c#L74-L108) |
| Reconhece **identificador** ou palavra reservada | [![Identificadores](https://img.shields.io/badge/Identificadores-linhas_110–132-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c#L110-L132) |
| Reconhece número **inteiro** e **real** (`3` e `3.14`) | [![Números](https://img.shields.io/badge/Números-linhas_134–156-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c#L134-L156) |
| Reconhece **operadores** e símbolos; **símbolo inválido gera erro léxico** | [![Operadores e erro](https://img.shields.io/badge/Operadores_e_erro-linhas_185–213-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c#L185-L213) |
| Lê `"texto"` e `'c'` com escapes (`\n`, `\t`...) | [![Literais](https://img.shields.io/badge/Literais-linhas_158–183-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c#L158-L183) |

**Como funciona:**
1. `analisar_lexico()` percorre o texto-fonte mantendo índice, linha e coluna.
2. Espaços e comentários (`//` e `/* */`) são descartados antes da leitura de cada token.
3. Conforme o caractere inicial, classifica palavras reservadas, identificadores, números, literais ou operadores.
4. Operadores de **dois caracteres** são testados antes dos simples (para `<=` não virar `<` e `=`).
5. Se o caractere não pertence à linguagem (ex.: `@`), dispara erro léxico com linha e coluna exatas.
6. Ao final do arquivo, adiciona um token `TOK_EOF` para sinalizar o fim da entrada ao parser.

**Ver na prática:**

```bat
macsc.exe exemplos\fatorial.macs --tokens
```

---

## 3. 🌳 Fase 2 — Analisador Sintático

**Arquivo:** [![parser.c](https://img.shields.io/badge/parser.c-abrir_arquivo-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c)

Recebe os tokens e confere se a **ordem** respeita a gramática da MACSLang. Se estiver certa, monta a **árvore sintática abstrata (AST)**. É um parser **descendente recursivo**: cada construção da linguagem possui uma função em C.

[![Analisador sintático completo](https://img.shields.io/badge/Analisador_sintático_completo-linhas_1–315-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L1-L315)

| O que faz | Botão |
|---|---|
| **Ponto de entrada**: separa funções de comandos globais e devolve o `Programa` | [![Função analisar_sintatico](https://img.shields.io/badge/Função_analisar__sintatico-linhas_290–315-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L290-L315) |
| `aceitar` (consome se for o esperado) e `exigir` (**erro sintático** se faltar) | [![aceitar e exigir](https://img.shields.io/badge/aceitar_e_exigir-linhas_18–45-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L18-L45) |
| Lê um **tipo** (`int`, `float`, `char`, `bool`, `string`) | [![ler_tipo](https://img.shields.io/badge/ler__tipo-linhas_47–53-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L47-L53) |
| **Funções**: `func nome(p: tipo): tipo { }` | [![funcao](https://img.shields.io/badge/funcao-linhas_55–82-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L55-L82) |
| **Blocos** `{ ... }` e seleção de comandos | [![bloco e comando](https://img.shields.io/badge/bloco_e_comando-linhas_84–96-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L84-L96) |
| Estruturas `if / else`, `while` e `for` | [![Controle de fluxo](https://img.shields.io/badge/Controle_de_fluxo-linhas_98–123-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L98-L123) |
| `var nome: tipo = valor;` e atribuições | [![declaracao e atribuicao](https://img.shields.io/badge/declaracao_e_atribuicao-linhas_150–172-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L150-L172) |
| **Expressões** com precedência (`*` antes de `+`), unários e chamadas | [![expressao](https://img.shields.io/badge/expressao-linhas_207–288-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c#L207-L288) |
| **Nós da árvore AST** (alocação e estruturas `Comando` / `Expressao`) | [![arvore.c](https://img.shields.io/badge/arvore.c-abrir_arquivo-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/arvore.c#L1-L95) |

**Como funciona (precedência):** a cascata de funções de expressão resolve operadores de maior precedência antes dos mais fracos, por isso `2 + 3 * 4` gera:

```text
Saida
└─ Binario +
   ├─ Literal 2
   └─ Binario *
      ├─ Literal 3
      └─ Literal 4
```

**Ver na prática:**

```bat
macsc.exe exemplos\fatorial.macs --ast
```

---

## 4. 🔍 Fase 3 — Analisador Semântico

**Arquivo:** [![semantico.c](https://img.shields.io/badge/semantico.c-abrir_arquivo-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c)

Percorre a AST conferindo o que a sintaxe **não** consegue validar: **tipos**, **escopos**, variáveis e funções declaradas, quantidade e tipo de argumentos, tipo do `return` e retorno garantido em todos os caminhos de uma função.

[![Analisador semântico completo](https://img.shields.io/badge/Analisador_semântico_completo-linhas_1–440-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c#L1-L440)

| O que faz | Botão |
|---|---|
| **Registra todas as funções antes** de checar os corpos (permite recursão e chamar função declarada depois) | [![Registro de funções](https://img.shields.io/badge/Registro_de_funções-linhas_375–410-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c#L375-L410) |
| Verifica cada função, o bloco principal e exige `return` em **todos os caminhos** | [![analisar_semantico](https://img.shields.io/badge/analisar__semantico-linhas_412–440-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c#L412-L440) |
| **Tabela de símbolos** em pilha de escopos: declarar (erro se repetida) e resolver variável | [![Escopos e símbolos](https://img.shields.io/badge/Escopos_e_símbolos-linhas_25–95-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c#L25-L95) |
| **Compatibilidade de tipos** na atribuição e condição `bool` em `if`, `while` e `for` | [![Compatibilidade e condições](https://img.shields.io/badge/Compatibilidade_e_condições-linhas_97–135-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c#L97-L135) |
| Valida **cada comando** (`var`, `input`, `print`, `return`, `if`, `while`, `for`) | [![verificar_comando](https://img.shields.io/badge/verificar__comando-linhas_137–243-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c#L137-L243) |
| Descobre o **tipo de cada expressão**, literais, chamadas e operadores binários | [![verificar_expressao](https://img.shields.io/badge/verificar__expressao-linhas_245–373-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c#L245-L373) |

**Regras de tipo dos operadores:**

| Operador | Aceita | Resultado |
|---|---|---|
| `+` | `string` com qualquer tipo | `string` (concatenação) |
| `+ - * /` | `int` / `float` | `float` se algum for `float`, senão `int` |
| `%` | `int` com `int` | `int` |
| `< <= > >=` | números | `bool` |
| `== !=` | tipos iguais ou dois números | `bool` |
| `&& \|\|` | `bool` com `bool` | `bool` |

**Ver na prática:**

```bat
macsc.exe exemplos\fatorial.macs --check
```

---

## 5. ⚙️ Fase 4 — Gerador de Código

**Arquivo:** [![gerador.c](https://img.shields.io/badge/gerador.c-abrir_arquivo-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c)

Percorre a AST **já verificada** e escreve o programa equivalente em **C11**. Depois, o compilador chama o `cl.exe` (MSVC) com `/MACHINE:X86` para gerar o `.exe` Windows x86 de 32 bits.

[![Gerador de código completo](https://img.shields.io/badge/Gerador_de_código_completo-linhas_1–320-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c#L1-L320)

| O que faz | Botão |
|---|---|
| **Mapa de tipos** MACSLang → C (`int` → `int64_t`, `string` → `const char *`...) | [![Tipos C](https://img.shields.io/badge/Tipos_C-linhas_10–35-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c#L10-L35) |
| **Monta o arquivo C**: includes, protótipos, funções e o `main` | [![gerar_codigo_c](https://img.shields.io/badge/gerar__codigo__c-linhas_270–320-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c#L270-L320) |
| **Cada comando** vira C (`if`, `while`, `for`, `return`, `print`, `input`, `var`) | [![Emitir comandos](https://img.shields.io/badge/Emitir_comandos-linhas_140–268-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c#L140-L268) |
| **Expressões**, literais, concatenação e comparação de strings | [![Emitir expressões](https://img.shields.io/badge/Emitir_expressões-linhas_37–138-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c#L37-L138) |
| **Runtime em C**: leitura de dados (`input`) e concatenação de strings | [![macs_runtime.c](https://img.shields.io/badge/macs__runtime.c-abrir_arquivo-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/runtime/macs_runtime.c#L1-L220) [![macs_runtime.h](https://img.shields.io/badge/macs__runtime.h-abrir_arquivo-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/runtime/macs_runtime.h#L1-L30) |

**Exemplo real** — o `for` do fatorial vira exatamente isto em C (`--emit-c`):

```c
int64_t macs_funcao_1(int64_t macs_var_1)
{
    int64_t macs_var_2 = INT64_C(1);
    for (int64_t macs_var_3 = INT64_C(2); (macs_var_3 <= macs_var_1); macs_var_3 = (macs_var_3 + INT64_C(1)))
    {
        macs_var_2 = (macs_var_2 * macs_var_3);
    }
    return macs_var_2;
}
```

**Ver na prática:**

```bat
macsc.exe exemplos\fatorial.macs --emit-c build\fatorial.c
```

---

## 6. 🧵 Orquestração: `main.c` e integração Windows x86

| O que faz | Botão |
|---|---|
| Opções de linha de comando (`--tokens`, `--ast`, `--check`, `--emit-c`, `-o`) | [![Opções CLI](https://img.shields.io/badge/Opções_CLI-linhas_15–85-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c#L15-L85) |
| **Fluxo principal (`main`)**: executa as 4 fases em ordem e libera memória | [![main](https://img.shields.io/badge/main-linhas_87–175-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c#L87-L175) |
| Localiza o ambiente MSVC e chama o **`cl.exe`** com `/MACHINE:X86` | [![Integração MSVC](https://img.shields.io/badge/Integração_MSVC-linhas_110–245-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/windows.c#L110-L245) |
| **Confere no cabeçalho PE do `.exe`** que a arquitetura é x86 (`0x014C`) | [![verificar_pe_x86](https://img.shields.io/badge/verificar__pe__x86-linhas_247–305-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/windows.c#L247-L305) |
| Utilitários de strings, leitura de arquivos e formatação de erros (`apoio.c`) | [![apoio.c](https://img.shields.io/badge/apoio.c-abrir_arquivo-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/apoio.c#L1-L160) |

---

## 7. ❌ Qual fase pega cada erro

Cada arquivo de `exemplos/invalidos/` tem **um único erro**, de propósito, para mostrar uma fase por vez:

| Arquivo | Erro | Fase que barra | Botão |
|---|---|---|---|
| `simbolo.macs` | caractere `@` | 🔵 Léxico | [![simbolo.macs](https://img.shields.io/badge/simbolo.macs-abrir_arquivo-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/exemplos/invalidos/simbolo.macs) |
| `pontuacao.macs` | `;` ausente | 🟢 Sintático | [![pontuacao.macs](https://img.shields.io/badge/pontuacao.macs-abrir_arquivo-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/exemplos/invalidos/pontuacao.macs) |
| `tipo.macs` | texto atribuído a `int` | 🟠 Semântico | [![tipo.macs](https://img.shields.io/badge/tipo.macs-abrir_arquivo-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/exemplos/invalidos/tipo.macs) |

```bat
macsc.exe exemplos\invalidos\simbolo.macs --check
macsc.exe exemplos\invalidos\pontuacao.macs --check
macsc.exe exemplos\invalidos\tipo.macs --check
```

Saídas esperadas:

```text
Erro léxico na linha 2, coluna 9: símbolo inesperado '@'
Erro sintático na linha 3, coluna 1: esperado ';'; encontrado 'print'
Erro semântico na linha 2, coluna 18: não é possível passar um valor string para int
```

Quando uma fase falha, a compilação **para ali** e as seguintes não rodam.

---

## 8. 🗂️ Mapa dos arquivos do projeto

| Arquivo | Para que serve |
|---|---|
| [![main.c](https://img.shields.io/badge/main.c-abrir_arquivo-blueviolet?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/main.c) | Entrada do compilador, liga as fases e chama o `cl.exe` |
| [![lexer.c](https://img.shields.io/badge/lexer.c-abrir_arquivo-blue?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/lexer.c) | **Fase 1** — análise léxica |
| [![parser.c](https://img.shields.io/badge/parser.c-abrir_arquivo-green?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/parser.c) | **Fase 2** — análise sintática |
| [![semantico.c](https://img.shields.io/badge/semantico.c-abrir_arquivo-orange?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/semantico.c) | **Fase 3** — análise semântica |
| [![gerador.c](https://img.shields.io/badge/gerador.c-abrir_arquivo-red?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/gerador.c) | **Fase 4** — geração de código C11 |
| [![arvore.c](https://img.shields.io/badge/arvore.c-abrir_arquivo-lightgrey?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/arvore.c) | Nós e gerenciamento da árvore sintática (AST) |
| [![apoio.c](https://img.shields.io/badge/apoio.c-abrir_arquivo-lightgrey?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/apoio.c) | Funções auxiliares de memória, texto e erros |
| [![compilador.h](https://img.shields.io/badge/compilador.h-abrir_arquivo-lightgrey?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/compilador.h) | Estruturas compartilhadas entre todas as fases |
| [![windows.c](https://img.shields.io/badge/windows.c-abrir_arquivo-lightgrey?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/src/windows.c) | Toolchain MSVC (`cl.exe`) e validação PE x86 |
| [![macs_runtime.c](https://img.shields.io/badge/macs__runtime.c-abrir_arquivo-lightgrey?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/runtime/macs_runtime.c) / [![macs_runtime.h](https://img.shields.io/badge/macs__runtime.h-abrir_arquivo-lightgrey?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/runtime/macs_runtime.h) | Rotinas C usadas pelo executável (entrada e strings) |
| [![fatorial.macs](https://img.shields.io/badge/fatorial.macs-abrir_arquivo-success?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/exemplos/fatorial.macs) | Exemplo do enunciado |
| [![calculadora.macs](https://img.shields.io/badge/calculadora.macs-abrir_arquivo-success?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/exemplos/calculadora.macs) | Exemplo com `if/else` |
| [![media.macs](https://img.shields.io/badge/media.macs-abrir_arquivo-success?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/exemplos/media.macs) | Exemplo com `string`, `float`, `bool`, `char` |
| [![testar.ps1](https://img.shields.io/badge/testar.ps1-abrir_arquivo-success?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/testes/testar.ps1) | Suíte automatizada de testes |
| [![COMO_FUNCIONA.md](https://img.shields.io/badge/COMO__FUNCIONA.md-abrir_arquivo-informational?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/docs/COMO_FUNCIONA.md) | Guia: um programa pequeno passando pelas 4 fases |
| [![EXPLICACAO_DO_CODIGO.md](https://img.shields.io/badge/EXPLICACAO__DO__CODIGO.md-abrir_arquivo-informational?style=for-the-badge)](https://github.com/MassAredes/macslang-a3-python/blob/feature/macslang-c/docs/EXPLICACAO_DO_CODIGO.md) | Explicação do código bloco por bloco |

---

## 9. ▶️ Como executar e testar

### 9.1 Preparar o terminal e compilar o `macsc.exe`

Precisa das ferramentas de C do **Visual Studio com suporte a x86**.

1. No menu Iniciar, abra **x86 Native Tools Command Prompt for VS** (use o atalho **x86**, não x64).
2. Entre na pasta do projeto e compile o compilador:

```bat
cd /d "caminho\da\pasta\macslang-a3-python"
compilar.bat
where cl
```

### 9.2 Compilar e rodar o fatorial

```bat
macsc.exe exemplos\fatorial.macs
build\fatorial.exe
```

Digite `5` e Enter. A última linha deve ser `O fatorial de 5 é 120`. Para provar que o executável é x86:

```bat
dumpbin /headers build\fatorial.exe | findstr /i machine
```

Procure `14C machine (x86)`.

### 9.3 Ver cada fase separada

| Comando | Mostra |
|---|---|
| `macsc.exe exemplos\fatorial.macs --tokens` | 🔵 Saída da Fase 1 (uma linha por token) |
| `macsc.exe exemplos\fatorial.macs --ast` | 🟢 Árvore da Fase 2 |
| `macsc.exe exemplos\fatorial.macs --check` | 🟠 `OK` se as Fases 1 a 3 passaram, ou o erro com linha e coluna |
| `macsc.exe exemplos\fatorial.macs --emit-c build\f.c` | 🔴 O C gerado pela Fase 4 |
| `macsc.exe exemplos\fatorial.macs -o build\demo.exe` | Escolhe o nome do `.exe` |

### 9.4 Programas de teste

| Programa | Entrada | Resultado esperado |
|---|---|---|
| `exemplos/fatorial.macs` | `5` | `O fatorial de 5 é 120` |
| `exemplos/calculadora.macs` | `7` ou `-3` | `Dobro: 14` ou `Número negativo. Dobro: -6` |
| `exemplos/media.macs` | `Ana Maria`, `6`, `7`, `8` | `Ana Maria teve média 7`, `Situação: A`, `Aprovado: true` |

### 9.5 Testes automáticos

```bat
powershell -ExecutionPolicy Bypass -File testes\testar.ps1
```

### 💡 Roteiro sugerido para a apresentação

1. Mostrar o `fatorial.macs` e rodar `--tokens` → explicar a **Fase 1**.
2. Rodar `--ast` → explicar a **Fase 2** e a precedência.
3. Rodar `--check` nos 3 inválidos → mostrar que cada **fase** barra um erro diferente.
4. Rodar `--emit-c`, abrir o `.c`, compilar, executar com `5` e mostrar `14C machine (x86)` → **Fase 4**.

---

<sub>Tecnologias: C11 · MSVC (`cl.exe`) · Windows x86</sub>