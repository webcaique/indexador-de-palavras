# Indexador de palavras através de uma Árvore AVL
Eu, junto com outros dois contribuintes - [Arthur Amorim](https://github.com/artamorimsousa) e [Gabriel Ribeiro](https://github.com/GabrielRSan) -, construímos uma aplicação para o Exercício-Trabalho da disciplina Algoritmos e Estruturas de Dados I (AEDI), com o intuito de exercitar a aplicabilidade da Árvore AVL para a indexação de palavras em ordem alfabética.

**Tecnologias utilizadas**:
* Linguagem C;
* Makefile;
* Git e Github.

## Estrutura do Projeto

- `Makefile` — Regras de compilação com `gcc` (`-W -Wall -pedantic`), gerando o executável `word-indexer` e removendo os arquivos `.o` ao final;
- `src/defines.h` — Definições base (`Boolean`, `TRUE`, `FALSE`) e as structs `ListaLinhas` (índices das linhas) e `Palavra` (texto, linhas e contagem de ocorrências);
- `src/lista.h` / `src/lista.c` — Implementação de **Lista Sequencial** (`ListaSequencial`):
  - `cria_lista`, `destroi_lista`;
  - `busca` (busca linear);
  - `insere_lista` (atualiza ocorrências/linhas se a palavra já existir; caso contrário, insere via `realloc`).
- `src/arvore.h` / `src/arvore.c` — Implementação de **Árvore AVL** (`Arvore`, `No`):
  - `criar_arvore`, `imprime` (percurso in-ordem);
  - `balanco`, `atualiza_altura`, `rotacaoL` (LL/LR), `rotacaoR` (RR/RL);
  - `insere_AVL` / `insere_AVL_rec`;
  - `busca_AVL` / `busca_AVL_rec`.
- `src/main.c` — Leitura do arquivo linha a linha (limite `TAMANHO = 10000`), tokenização com `strsep`, normalização para minúsculas, construção do índice, exibição de estatísticas e loop interativo de comandos.

## Compilação

```bash
make
```

O executável gerado é `./word-indexer`.

## Uso

```bash
./word-indexer <arquivo_de_texto> <arvore|lista>
```

Após indexar o arquivo, o programa exibe:
- Nome do arquivo e tipo de índice;
- Número de linhas do arquivo;
- Total de palavras únicas indexadas;
- Altura da árvore (quando o índice é `arvore`);
- Número de comparações realizadas na construção do índice.

### Comandos interativos

- `busca <palavra>` — Procura a palavra (insensível a maiúsculas/minúsculas), imprime o total de ocorrências, as linhas correspondentes e o número de comparações.
- `fim` — Encerra o programa.

## Observações técnicas

- A tokenização ignora os delimitadores: espaço, `/`, `.`, `-`, `,`, `(`, `)`, `:`, `'`, `"`, `!`, `#`, `$`, `£`, `%`, `&`, `*`, `+`, `_`, `;`, `<`, `>`, `?`, `@`, `[`, `]`, `\`, `^`, `~`, `` ` ``, `{`, `}`, `|` e `\n`.
- A conversão para caixa baixa trata apenas caracteres ASCII `A–Z`.
- Em `src/lista.c`, `lista->array` não é inicializado como `NULL` em `cria_lista` antes do primeiro `realloc`, e `insere_lista` faz um `malloc` descartado logo antes de atribuir `e`.
- Em `src/main.c`, `free(copia_ponteiro_linha)` e `free(palavra)` são chamados após o laço de `strsep` (quando costumam ser `NULL` ou apontar para o interior do buffer `linha`). Além disso, em `busca_AVL`, caso o arquivo esteja vazio, `arv->raiz->altura` desreferencia um ponteiro nulo.
