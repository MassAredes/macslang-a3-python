# 🧩 MACSLang — Compilador para Windows x86 (Trabalho A3)

Compilador da primeira versão da **MACSLang**, linguagem **imperativa e estruturada** com tipagem estática. Ele lê um arquivo `.macs`, passa pelas **4 fases exigidas** (léxico, sintático, semântico e gerador de código) e produz um executável **Windows x86 de 32 bits**.

- **UC:** Teoria da Computação e Compiladores · UniBH · Prof. Otaviano Martins Monteiro
- **Integrantes:** _(preencher)_
- **Implementação:** Python 3.10+ (só biblioteca padrão) + MSVC (`cl.exe`) para o executável final

> **Como usar este guia:** clique nos botões coloridos abaixo. Cada um abre o arquivo de código **já com as linhas destacadas**. 🔵 Léxico · 🟢 Sintático · 🟠 Semântico · 🔴 Gerador · 🟣 Orquestração

---

## 📑 Índice

1. [Visão geral: as 4 fases](#1--visão-geral-as-4-fases)
2. [Fase 1 — Analisador Léxico](#2--fase-1--analisador-léxico)
3. [Fase 2 — Analisador Sintático](#3--fase-2--analisador-sintático)
4. [Fase 3 — Analisador Semântico](#4--fase-3--analisador-semântico)
5. [Fase 4 — Gerador de Código](#5--fase-4--gerador-de-código)
6. [Orquestração: `main.py` liga tudo](#6--orquestração-mainpy-liga-tudo)
7. [Qual fase pega cada erro](#7--qual-fase-pega-cada-erro)
8. [Mapa dos arquivos do projeto](#8--mapa-dos-arquivos-do-projeto)
9. [Como executar e testar](#9--como-executar-e-testar)

---

## 1. 🔀 Visão geral: as 4 fases

Cada fase é um **módulo separado**, como o enunciado exige. A saída de uma é a entrada da próxima:

```text
 fonte .macs ──► tokens ──► árvore (AST) ──► árvore verificada ──► código C11 ──► .exe x86
                 FASE 1       FASE 2             FASE 3               FASE 4        cl.exe
                 Léxico       Sintático          Semântico            Gerador
```

| Fase | Módulo | Botão |
|---|---|---|
| 1️⃣ Analisador léxico | `lexer.py` | [![lexer.py](https://img.shields.io/badge/lexer.py-abrir_arquivo-blue?style=for-the-badge)](lexer.py) |
| 2️⃣ Analisador sintático | `parser.py` | [![parser.py](https://img.shields.io/badge/parser.py-abrir_arquivo-green?style=for-the-badge)](parser.py) |
| 3️⃣ Analisador semântico | `semantico.py` | [![semantico.py](https://img.shields.io/badge/semantico.py-abrir_arquivo-orange?style=for-the-badge)](semantico.py) |
| 4️⃣ Gerador de código | `gerador_c.py` | [![gerador_c.py](https://img.shields.io/badge/gerador__c.py-abrir_arquivo-red?style=for-the-badge)](gerador_c.py) |
| 🧵 Liga as fases e chama o `cl.exe` | `main.py` | [![main.py](https://img.shields.io/badge/main.py-abrir_arquivo-blueviolet?style=for-the-badge)](main.py) |

**Onde `main.py` chama cada fase** (cada uma tem um comentário `# Fase N` no código):

[![Chama a Fase 1 (léxico)](https://img.shields.io/badge/Chama_a_Fase_1_(léxico)-linhas_97–103-blueviolet?style=for-the-badge)](main.py#L97-L103)
[![Chama a Fase 2 (sintático)](https://img.shields.io/badge/Chama_a_Fase_2_(sintático)-linhas_105–109-blueviolet?style=for-the-badge)](main.py#L105-L109)
[![Chama a Fase 3 (semântico)](https://img.shields.io/badge/Chama_a_Fase_3_(semântico)-linhas_111–115-blueviolet?style=for-the-badge)](main.py#L111-L115)
[![Chama a Fase 4 (gerador)](https://img.shields.io/badge/Chama_a_Fase_4_(gerador)-linhas_117–132-blueviolet?style=for-the-badge)](main.py#L117-L132)

**Requisitos da linguagem (do enunciado) e onde cada um é tratado:**

| Requisito do enunciado | Fase | Botão |
|---|---|---|
| Tipos `int`, `float`, `char`, `bool`, `string` | Léxico | [![Tipos e palavras reservadas](https://img.shields.io/badge/Tipos_e_palavras_reservadas-linhas_6–13-blue?style=for-the-badge)](lexer.py#L6-L13) |
| `var nome: tipo = valor;` | Sintático | [![Declaração de variável](https://img.shields.io/badge/Declaração_de_variável-linhas_128–134-green?style=for-the-badge)](parser.py#L128-L134) |
| `print(...)` e `input(...)` | Sintático | [![print e input](https://img.shields.io/badge/print_e_input-linhas_104–125-green?style=for-the-badge)](parser.py#L104-L125) |
| `if / else` | Sintático | [![Condicional](https://img.shields.io/badge/Condicional-linhas_90–95-green?style=for-the-badge)](parser.py#L90-L95) |
| `while` | Sintático | [![Laço while](https://img.shields.io/badge/Laço_while-linhas_96–99-green?style=for-the-badge)](parser.py#L96-L99) |
| `for (init; cond; incr)` | Sintático | [![Laço for](https://img.shields.io/badge/Laço_for-linhas_140–158-green?style=for-the-badge)](parser.py#L140-L158) |
| `func nome(p: tipo): tipo { return ...; }` | Sintático | [![Declaração de função](https://img.shields.io/badge/Declaração_de_função-linhas_59–73-green?style=for-the-badge)](parser.py#L59-L73) |
| **Tipagem estática** | Semântico | [![Verificação de tipos](https://img.shields.io/badge/Verificação_de_tipos-linhas_145–162-orange?style=for-the-badge)](semantico.py#L145-L162) |
| Alvo **x86 / Windows** | Gerador + main | [![Linker x86](https://img.shields.io/badge/Linker_x86-linhas_60–64-blueviolet?style=for-the-badge)](main.py#L60-L64) |

---

## 2. 🔤 Fase 1 — Analisador Léxico

**Arquivo:** [![lexer.py](https://img.shields.io/badge/lexer.py-abrir_arquivo-blue?style=for-the-badge)](lexer.py)

Lê o texto do programa **caractere por caractere** e o transforma numa lista de **tokens** (palavra reservada, identificador, número, texto, operador, símbolo). Cada token guarda **linha e coluna**. Espaços e comentários (`//` e `/* */`) são ignorados.

[![Classe Lexer completa](https://img.shields.io/badge/Classe_Lexer_completa-linhas_24–132-blue?style=for-the-badge)](lexer.py#L24-L132)

| O que faz | Botão |
|---|---|
| Define **palavras reservadas**, tipos, operadores duplos (`==`, `<=`, `&&`...) e símbolos | [![Tabelas de tokens](https://img.shields.io/badge/Tabelas_de_tokens-linhas_6–13-blue?style=for-the-badge)](lexer.py#L6-L13) |
| O **Token** (tipo, texto, linha, coluna) | [![Classe Token](https://img.shields.io/badge/Classe_Token-linhas_7–13-blue?style=for-the-badge)](erros.py#L7-L13) |
| Andar pelo texto e **contar linha/coluna** | [![olhar e avancar](https://img.shields.io/badge/olhar_e_avancar-linhas_31–43-blue?style=for-the-badge)](lexer.py#L31-L43) |
| **Laço principal**: pula espaço/comentário e chama `ler_token` | [![Função analisar](https://img.shields.io/badge/Função_analisar-linhas_45–63-blue?style=for-the-badge)](lexer.py#L45-L63) |
| Pula comentários `/* ... */` | [![Comentário de bloco](https://img.shields.io/badge/Comentário_de_bloco-linhas_65–73-blue?style=for-the-badge)](lexer.py#L65-L73) |
| Reconhece **identificador** ou palavra reservada | [![Identificadores](https://img.shields.io/badge/Identificadores-linhas_78–82-blue?style=for-the-badge)](lexer.py#L78-L82) |
| Reconhece número **inteiro** e **real** (`3` e `3.14`) | [![Números](https://img.shields.io/badge/Números-linhas_83–92-blue?style=for-the-badge)](lexer.py#L83-L92) |
| Reconhece **operadores** e símbolos; **símbolo inválido gera erro léxico** | [![Operadores e erro](https://img.shields.io/badge/Operadores_e_erro-linhas_96–105-blue?style=for-the-badge)](lexer.py#L96-L105) |
| Lê `"texto"` e `'c'` com escapes (`\n`, `\t`...) | [![Literais](https://img.shields.io/badge/Literais-linhas_110–132-blue?style=for-the-badge)](lexer.py#L110-L132) |

**Como funciona:**
1. `analisar()` (linha 45) percorre o texto com um índice.
2. Espaços e comentários são descartados; o resto vai para `ler_token()`.
3. `ler_token()` olha o primeiro caractere: letra vira identificador/reservada, dígito vira número, aspas viram literal, o resto é operador.
4. Operadores de **dois caracteres** são testados antes (para `<=` não virar `<` e `=`).
5. Se o caractere não pertence à linguagem (ex.: `@`), levanta `ErroCompilacao("léxico", ...)` na linha 105.
6. No final, adiciona um token `EOF` para o parser saber onde acabou.

**Ver na prática:**

```bat
python main.py exemplos\fatorial.macs --tokens
```

---

## 3. 🌳 Fase 2 — Analisador Sintático

**Arquivo:** [![parser.py](https://img.shields.io/badge/parser.py-abrir_arquivo-green?style=for-the-badge)](parser.py)

Recebe os tokens e confere se a **ordem** respeita a gramática da MACSLang. Se estiver certa, monta a **árvore sintática abstrata (AST)**. É um parser **descendente recursivo**: cada construção da linguagem tem uma função.

[![Classe Parser completa](https://img.shields.io/badge/Classe_Parser_completa-linhas_15–208-green?style=for-the-badge)](parser.py#L15-L208)

| O que faz | Botão |
|---|---|
| **Ponto de entrada**: separa funções de comandos soltos e devolve o `Programa` | [![Função analisar](https://img.shields.io/badge/Função_analisar-linhas_44–52-green?style=for-the-badge)](parser.py#L44-L52) |
| `aceitar` (consome se for o esperado) e `exigir` (**erro sintático** se faltar) | [![aceitar e exigir](https://img.shields.io/badge/aceitar_e_exigir-linhas_28–37-green?style=for-the-badge)](parser.py#L28-L37) |
| **Tabela de precedência** dos operadores (`*` antes de `+`) | [![Precedência](https://img.shields.io/badge/Precedência-linhas_8–12-green?style=for-the-badge)](parser.py#L8-L12) |
| Lê um **tipo** (`int`, `float`...) | [![ler_tipo](https://img.shields.io/badge/ler__tipo-linhas_54–57-green?style=for-the-badge)](parser.py#L54-L57) |
| **Funções**: `func nome(p: tipo): tipo { }` | [![funcao](https://img.shields.io/badge/funcao-linhas_59–73-green?style=for-the-badge)](parser.py#L59-L73) |
| **Blocos** `{ ... }` | [![bloco](https://img.shields.io/badge/bloco-linhas_75–81-green?style=for-the-badge)](parser.py#L75-L81) |
| **Escolhe o comando** pelo primeiro token | [![comando](https://img.shields.io/badge/comando-linhas_83–126-green?style=for-the-badge)](parser.py#L83-L126) |
| `if / else` | [![Condicional](https://img.shields.io/badge/Condicional-linhas_90–95-green?style=for-the-badge)](parser.py#L90-L95) |
| `while` | [![Laço while](https://img.shields.io/badge/Laço_while-linhas_96–99-green?style=for-the-badge)](parser.py#L96-L99) |
| `for` | [![Laço for](https://img.shields.io/badge/Laço_for-linhas_140–158-green?style=for-the-badge)](parser.py#L140-L158) |
| `var nome: tipo = valor;` e atribuição | [![declaracao e atribuicao](https://img.shields.io/badge/declaracao_e_atribuicao-linhas_128–138-green?style=for-the-badge)](parser.py#L128-L138) |
| **Expressões** com precedência | [![expressao](https://img.shields.io/badge/expressao-linhas_166–177-green?style=for-the-badge)](parser.py#L166-L177) |
| Operadores unários (`!`, `-`) | [![unario](https://img.shields.io/badge/unario-linhas_179–183-green?style=for-the-badge)](parser.py#L179-L183) |
| Literais, variáveis e `( ... )` | [![primario](https://img.shields.io/badge/primario-linhas_185–197-green?style=for-the-badge)](parser.py#L185-L197) |
| Chamada de função | [![chamada](https://img.shields.io/badge/chamada-linhas_199–208-green?style=for-the-badge)](parser.py#L199-L208) |
| **Nós da árvore** (Programa, Funcao, Para, Binario...) | [![nos.py](https://img.shields.io/badge/nos.py-abrir_arquivo-green?style=for-the-badge)](nos.py) |

**Como funciona (precedência):** a tabela `PRECEDENCIA` lista os operadores do mais fraco ao mais forte. `expressao(nivel)` resolve primeiro o nível mais forte, por isso `2 + 3 * 4` vira:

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
python main.py exemplos\fatorial.macs --ast
```

---

## 4. 🔍 Fase 3 — Analisador Semântico

**Arquivo:** [![semantico.py](https://img.shields.io/badge/semantico.py-abrir_arquivo-orange?style=for-the-badge)](semantico.py)

Percorre a AST conferindo o que a sintaxe **não** consegue conferir: **tipos**, **escopos**, variáveis e funções declaradas, quantidade e tipo de argumentos, tipo do `return` e se toda função retorna em todos os caminhos.

[![Classe Semantico completa](https://img.shields.io/badge/Classe_Semantico_completa-linhas_20–217-orange?style=for-the-badge)](semantico.py#L20-L217)

| O que faz | Botão |
|---|---|
| **Registra todas as funções antes** de checar os corpos (permite recursão e chamar função declarada depois) | [![analisar (início)](https://img.shields.io/badge/analisar_(início)-linhas_31–36-orange?style=for-the-badge)](semantico.py#L31-L36) |
| Verifica cada função e exige `return` em **todos os caminhos** | [![analisar (funções)](https://img.shields.io/badge/analisar_(funções)-linhas_38–44-orange?style=for-the-badge)](semantico.py#L38-L44) |
| Verifica o **código fora de funções** (vai para o `main` do C) | [![analisar (programa)](https://img.shields.io/badge/analisar_(programa)-linhas_46–49-orange?style=for-the-badge)](semantico.py#L46-L49) |
| **Tabela de símbolos** em pilha de escopos: declarar (erro se repetida) | [![declarar](https://img.shields.io/badge/declarar-linhas_54–63-orange?style=for-the-badge)](semantico.py#L54-L63) |
| Procura o nome do escopo mais interno para o mais externo (**erro se não declarada**) | [![resolver_variavel](https://img.shields.io/badge/resolver__variavel-linhas_65–73-orange?style=for-the-badge)](semantico.py#L65-L73) |
| **Compatibilidade de tipos** na atribuição (`int` pode ir para `float`) | [![conferir_atribuicao](https://img.shields.io/badge/conferir__atribuicao-linhas_75–79-orange?style=for-the-badge)](semantico.py#L75-L79) |
| `if`, `while` e `for` exigem condição **bool** | [![conferir_condicao](https://img.shields.io/badge/conferir__condicao-linhas_81–83-orange?style=for-the-badge)](semantico.py#L81-L83) |
| Valida **cada comando** (var, input, print, return, if, while, for) | [![verificar_comando](https://img.shields.io/badge/verificar__comando-linhas_93–143-orange?style=for-the-badge)](semantico.py#L93-L143) |
| Descobre o **tipo de cada expressão** | [![verificar_expressao](https://img.shields.io/badge/verificar__expressao-linhas_145–162-orange?style=for-the-badge)](semantico.py#L145-L162) |
| Tipo dos literais; **inteiro fora de 64 bits** é erro | [![verificar_literal](https://img.shields.io/badge/verificar__literal-linhas_164–183-orange?style=for-the-badge)](semantico.py#L164-L183) |
| Chamada: função existe? quantidade e tipos dos argumentos? | [![verificar_chamada](https://img.shields.io/badge/verificar__chamada-linhas_185–197-orange?style=for-the-badge)](semantico.py#L185-L197) |
| **Tipos de cada operador** (`+ - * / % < == && ||`) | [![verificar_binario](https://img.shields.io/badge/verificar__binario-linhas_199–217-orange?style=for-the-badge)](semantico.py#L199-L217) |
| Mensagem de **erro semântico** | [![erro](https://img.shields.io/badge/erro-linhas_51–52-orange?style=for-the-badge)](semantico.py#L51-L52) |

**Como funciona (escopos):**
1. Cada `{ }` empilha um dicionário novo em `self.escopos` (linha 96) e desempilha ao sair (linha 98).
2. `resolver_variavel` procura do último para o primeiro, então um bloco interno pode reutilizar um nome externo.
3. Cada variável recebe um nome único para o C (`macs_var_1`, `macs_var_2`...), evitando conflito com palavras do C.
4. O tipo calculado de cada expressão é gravado na árvore (`expressao.tipo`, linha 161) para o gerador usar.

**Regras de tipo dos operadores** (resumo de `verificar_binario`):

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
python main.py exemplos\fatorial.macs --check
```

---

## 5. ⚙️ Fase 4 — Gerador de Código

**Arquivo:** [![gerador_c.py](https://img.shields.io/badge/gerador__c.py-abrir_arquivo-red?style=for-the-badge)](gerador_c.py)

Percorre a AST **já verificada** e escreve o programa equivalente em **C11**. Depois, o `main.py` chama o `cl.exe` (MSVC) com `/MACHINE:X86` para gerar o `.exe` Windows x86.

[![Classe GeradorC completa](https://img.shields.io/badge/Classe_GeradorC_completa-linhas_32–180-red?style=for-the-badge)](gerador_c.py#L32-L180)

| O que faz | Botão |
|---|---|
| **Mapa de tipos** MACSLang → C (`int` → `int64_t`, `string` → `const char *`...) | [![Tipos C](https://img.shields.io/badge/Tipos_C-linhas_6–13-red?style=for-the-badge)](gerador_c.py#L6-L13) |
| **Monta o arquivo C**: protótipos, funções e o `main` | [![gerar](https://img.shields.io/badge/gerar-linhas_40–65-red?style=for-the-badge)](gerador_c.py#L40-L65) |
| Assinatura de cada função | [![assinatura](https://img.shields.io/badge/assinatura-linhas_67–72-red?style=for-the-badge)](gerador_c.py#L67-L72) |
| Blocos `{ }` com indentação | [![bloco](https://img.shields.io/badge/bloco-linhas_74–80-red?style=for-the-badge)](gerador_c.py#L74-L80) |
| **Cada comando** vira C (`if`, `while`, `for`, `return`, `input`) | [![comando](https://img.shields.io/badge/comando-linhas_82–112-red?style=for-the-badge)](gerador_c.py#L82-L112) |
| `var` e atribuição | [![declaracao_ou_atribuicao](https://img.shields.io/badge/declaracao__ou__atribuicao-linhas_114–124-red?style=for-the-badge)](gerador_c.py#L114-L124) |
| `print` com o formato certo para cada tipo | [![imprimir](https://img.shields.io/badge/imprimir-linhas_126–135-red?style=for-the-badge)](gerador_c.py#L126-L135) |
| **Expressões** e literais | [![expressao e literal](https://img.shields.io/badge/expressao_e_literal-linhas_142–166-red?style=for-the-badge)](gerador_c.py#L142-L166) |
| Operadores, **concatenação de string** e comparação de strings | [![binario](https://img.shields.io/badge/binario-linhas_168–180-red?style=for-the-badge)](gerador_c.py#L168-L180) |
| **Runtime em C**: leitura de dados e concatenação | [![macs_runtime.c](https://img.shields.io/badge/macs__runtime.c-abrir_arquivo-red?style=for-the-badge)](runtime/macs_runtime.c) [![macs_runtime.h](https://img.shields.io/badge/macs__runtime.h-abrir_arquivo-red?style=for-the-badge)](runtime/macs_runtime.h) |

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

**Como funciona:**
1. `gerar()` escreve primeiro os **protótipos**, depois os corpos das funções.
2. Os comandos soltos do `.macs` entram dentro de `int main(void)` (linhas 52–60).
3. Cada nó da árvore tem um caso em `comando()` ou `expressao()`.
4. Parênteses em volta de cada operação preservam a ordem que o parser definiu.
5. O `int` da MACSLang é de **64 bits** mesmo no x86 (`INT64_C`, linha 165).

**Ver na prática:**

```bat
python main.py exemplos\fatorial.macs --emit-c build\fatorial.c
```

---

## 6. 🧵 Orquestração: `main.py` liga tudo

| O que faz | Botão |
|---|---|
| Opções de linha de comando (`--tokens`, `--ast`, `--check`, `--emit-c`, `-o`) | [![ler_argumentos](https://img.shields.io/badge/ler__argumentos-linhas_21–32-blueviolet?style=for-the-badge)](main.py#L21-L32) |
| **Função `compilar`**: roda as 4 fases em ordem | [![compilar](https://img.shields.io/badge/compilar-linhas_93–132-blueviolet?style=for-the-badge)](main.py#L93-L132) |
| Chama o **`cl.exe`** com `/MACHINE:X86` | [![gerar_executavel](https://img.shields.io/badge/gerar__executavel-linhas_49–78-blueviolet?style=for-the-badge)](main.py#L49-L78) |
| **Confere no cabeçalho do `.exe`** que a arquitetura é x86 (`0x014C`) | [![verificar_x86](https://img.shields.io/badge/verificar__x86-linhas_35–46-blueviolet?style=for-the-badge)](main.py#L35-L46) |
| Captura `ErroCompilacao` e mostra **fase, linha e coluna** | [![main](https://img.shields.io/badge/main-linhas_135–151-blueviolet?style=for-the-badge)](main.py#L135-L151) [![Classe ErroCompilacao](https://img.shields.io/badge/Classe_ErroCompilacao-linhas_16–20-blueviolet?style=for-the-badge)](erros.py#L16-L20) |

---

## 7. ❌ Qual fase pega cada erro

Cada arquivo de `exemplos/invalidos/` tem **um único erro**, de propósito, para mostrar uma fase por vez:

| Arquivo | Erro | Fase que barra | Botão |
|---|---|---|---|
| `simbolo.macs` | caractere `@` | 🔵 Léxico | [![simbolo.macs](https://img.shields.io/badge/simbolo.macs-abrir_arquivo-blue?style=for-the-badge)](exemplos/invalidos/simbolo.macs) |
| `pontuacao.macs` | `;` ausente | 🟢 Sintático | [![pontuacao.macs](https://img.shields.io/badge/pontuacao.macs-abrir_arquivo-green?style=for-the-badge)](exemplos/invalidos/pontuacao.macs) |
| `tipo.macs` | texto atribuído a `int` | 🟠 Semântico | [![tipo.macs](https://img.shields.io/badge/tipo.macs-abrir_arquivo-orange?style=for-the-badge)](exemplos/invalidos/tipo.macs) |

```bat
python main.py exemplos\invalidos\simbolo.macs --check
python main.py exemplos\invalidos\pontuacao.macs --check
python main.py exemplos\invalidos\tipo.macs --check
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
| [![main.py](https://img.shields.io/badge/main.py-abrir_arquivo-blueviolet?style=for-the-badge)](main.py) | Entrada do compilador, liga as fases e chama o `cl.exe` |
| [![lexer.py](https://img.shields.io/badge/lexer.py-abrir_arquivo-blue?style=for-the-badge)](lexer.py) | **Fase 1** — análise léxica |
| [![parser.py](https://img.shields.io/badge/parser.py-abrir_arquivo-green?style=for-the-badge)](parser.py) | **Fase 2** — análise sintática |
| [![semantico.py](https://img.shields.io/badge/semantico.py-abrir_arquivo-orange?style=for-the-badge)](semantico.py) | **Fase 3** — análise semântica |
| [![gerador_c.py](https://img.shields.io/badge/gerador__c.py-abrir_arquivo-red?style=for-the-badge)](gerador_c.py) | **Fase 4** — geração de código C11 |
| [![nos.py](https://img.shields.io/badge/nos.py-abrir_arquivo-lightgrey?style=for-the-badge)](nos.py) | Nós da árvore sintática |
| [![erros.py](https://img.shields.io/badge/erros.py-abrir_arquivo-lightgrey?style=for-the-badge)](erros.py) | `Token` e `ErroCompilacao` compartilhados |
| [![macs_runtime.c](https://img.shields.io/badge/macs__runtime.c-abrir_arquivo-lightgrey?style=for-the-badge)](runtime/macs_runtime.c) / [![macs_runtime.h](https://img.shields.io/badge/macs__runtime.h-abrir_arquivo-lightgrey?style=for-the-badge)](runtime/macs_runtime.h) | Rotinas C usadas pelo executável (entrada e strings) |
| [![fatorial.macs](https://img.shields.io/badge/fatorial.macs-abrir_arquivo-success?style=for-the-badge)](exemplos/fatorial.macs) | Exemplo do enunciado |
| [![calculadora.macs](https://img.shields.io/badge/calculadora.macs-abrir_arquivo-success?style=for-the-badge)](exemplos/calculadora.macs) | Exemplo com `if/else` |
| [![media.macs](https://img.shields.io/badge/media.macs-abrir_arquivo-success?style=for-the-badge)](exemplos/media.macs) | Exemplo com `string`, `float`, `bool`, `char` |
| [![test_compilador.py](https://img.shields.io/badge/test__compilador.py-abrir_arquivo-success?style=for-the-badge)](testes/test_compilador.py) | Testes automáticos |
| [![COMO_FUNCIONA.md](https://img.shields.io/badge/COMO__FUNCIONA.md-abrir_arquivo-informational?style=for-the-badge)](docs/COMO_FUNCIONA.md) | Guia: um programa pequeno passando pelas 4 fases |
| [![EXPLICACAO_DO_CODIGO.md](https://img.shields.io/badge/EXPLICACAO__DO__CODIGO.md-abrir_arquivo-informational?style=for-the-badge)](docs/EXPLICACAO_DO_CODIGO.md) | Explicação do código bloco por bloco |

---

## 9. ▶️ Como executar e testar

### 9.1 Preparar o terminal

Precisa de **Python 3.10+** e das ferramentas de C do **Visual Studio com suporte a x86**.

1. No menu Iniciar, abra **x86 Native Tools Command Prompt for VS** (use o atalho **x86**, não x64).
2. Entre na pasta do projeto:

```bat
cd /d "caminho\da\pasta\macslang-a3-python-main"
python --version
where cl
```

> Só para ver as fases 1 a 3 e o código C, basta o Python (sem `cl.exe`).

### 9.2 Compilar e rodar o fatorial

```bat
python main.py exemplos\fatorial.macs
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
| `python main.py exemplos\fatorial.macs --tokens` | 🔵 Saída da Fase 1 (uma linha por token) |
| `python main.py exemplos\fatorial.macs --ast` | 🟢 Árvore da Fase 2 |
| `python main.py exemplos\fatorial.macs --check` | 🟠 `OK` se as Fases 1 a 3 passaram, ou o erro com linha e coluna |
| `python main.py exemplos\fatorial.macs --emit-c build\f.c` | 🔴 O C gerado pela Fase 4 |
| `python main.py exemplos\fatorial.macs -o build\demo.exe` | Escolhe o nome do `.exe` |

### 9.4 Programas de teste

| Programa | Entrada | Resultado esperado |
|---|---|---|
| `exemplos/fatorial.macs` | `5` | `O fatorial de 5 é 120` |
| `exemplos/calculadora.macs` | `7` ou `-3` | `Dobro: 14` ou `Número negativo. Dobro: -6` |
| `exemplos/media.macs` | `Ana Maria`, `6`, `7`, `8` | `Ana Maria teve média 7`, `Situação: A`, `Aprovado: true` |

### 9.5 Testes automáticos

```bat
python -m unittest discover -s testes -v
```

No terminal x86 a suíte também compila os exemplos, roda os executáveis e confere o cabeçalho x86. Sem `cl.exe`, a parte nativa é pulada.

### 💡 Roteiro sugerido para a apresentação

1. Mostrar o `fatorial.macs` e rodar `--tokens` → explicar a **Fase 1**.
2. Rodar `--ast` → explicar a **Fase 2** e a precedência.
3. Rodar `--check` nos 3 inválidos → mostrar que cada **fase** barra um erro diferente.
4. Rodar `--emit-c`, abrir o `.c`, compilar, executar com `5` e mostrar `14C machine (x86)` → **Fase 4**.

---

<sub>Tecnologias: Python 3 · MSVC (`cl.exe`) · C11 · Windows x86</sub>
