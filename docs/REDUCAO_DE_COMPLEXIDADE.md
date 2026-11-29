# Escolhas para manter o projeto simples

O projeto continua completo para cumprir os PDFs, mas evita apresentar recursos avançados como conceito central.

## Organização mantida

- quatro fases em arquivos separados;
- tipos e nós definidos em um único cabeçalho;
- funções pequenas dentro de cada fase;
- C11 e não uma nova máquina virtual;
- MSVC para completar a tradução até um executável Windows x86.

## Recursos simples usados na implementação

- vetores dinâmicos básicos para tokens;
- listas ligadas para nós e comandos;
- ponteiros para representar os filhos da árvore;
- tabelas simples para palavras reservadas e tipos;
- recursão apenas nos lugares naturais da gramática;
- precedência representada por números pequenos;
- runtime separado com funções de entrada e saída.

## Recursos adicionais e opcionais

Alguns detalhes existem para robustez acadêmica:

- controle de vazamentos no modo `memoria`;
- proteção contra arquivos anteriores quando a saída está em uso;
- validação do cabeçalho PE para confirmar x86;
- suporte a caminhos Unicode no Windows;
- limites para aninhamento excessivo;
- validação completa de UTF-8 no fonte.

Esses recursos não são necessários para entender o fluxo principal. Em uma explicação oral, podem ser tratados como testes de robustez.

## Estratégia correta para estudar

Não comece pelo arquivo `windows.c`. Comece pelo fluxo principal:

```text
main -> lexer -> parser -> semantico -> gerador -> windows
```

Depois estude os arquivos auxiliares:

- `compilador.h`;
- `apoio.c`;
- `arvore.c`;
- `plataforma.h`;
- `runtime/macs_runtime.c`.
