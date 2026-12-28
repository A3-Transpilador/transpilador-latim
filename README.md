<h1 align="center">Transpilador Latim</h1>

<p align="center">
  Uma linguagem em latim que vira Python.
</p>

<p align="center">
  <strong>Português</strong> · <a href="README.en.md">English</a> · <a href="Documentacao%20Transpilador%20Latim.pdf">Documentação (PDF)</a> · <a href="slide.pdf">Slides</a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
</p>

Você escreve em latim, e o transpilador confere os tipos e gera um arquivo Python pronto para rodar.

```text
principium
  numerus n.
  pro (n = 1 usque 3) {
    scribe(n * 2).
  }
finis
```

Vira:

```python
for n in range(1, (3) + 1):
    print((lambda x: round(x, 2) if isinstance(x, float) else x)((n * 2)))
```

Trabalho em grupo da disciplina de Teoria da Computação e Compiladores, na UNIFACS.

## Como funciona

```mermaid
flowchart LR
    S["Código .latim"] --> P["Análise sintática<br/>Lark, LALR"]
    P --> T["Árvore sintática"]
    T --> V["Análise semântica"]
    V -->|tudo certo| G["Geração de código"]
    V -->|erro| E["Para e explica"]
    G --> Y["saida.py"]
```

| Etapa | Arquivo |
|---|---|
| Gramática | [`src/grammar.lark`](src/grammar.lark) |
| Árvore sintática | [`src/models.py`](src/models.py), [`src/parser_service.py`](src/parser_service.py) |
| Regras semânticas | [`src/semantic_service.py`](src/semantic_service.py) |
| Geração de Python | [`src/generator_service.py`](src/generator_service.py) |

## A linguagem

Todo programa fica entre `principium` e `finis`, e cada comando simples termina com ponto. Comentários começam com `//`.

| Tipo | Python |
|---|---|
| `numerus` | `int` |
| `decimalis` | `float` |
| `textus` | `str` |
| `veritas` | `bool` (`verum`, `falsum`) |
| `inanis` | `None` (`nihil`) |
| `collectio` | `list` |

| Comando | Exemplo |
|---|---|
| Declarar | `numerus a, b.` |
| Atribuir | `a = 5 + 2 * 3.` |
| Ler e escrever | `lege(a).` · `scribe(a).` |
| Condição | `si (a > 0) { ... } aliter { ... }` |
| Repetir por contagem | `pro (i = 1 usque 10) { ... }` |
| Repetir enquanto | `dum (a > 0) { ... }` |
| Executar e repetir | `fac { ... } dum (a > 0).` |

## Decisões que podiam ter sido outras

<details>
<summary><strong>O erro aparece antes de rodar</strong></summary>
<br>

Python só reclamaria de somar texto com número quando a linha executasse. Aqui, variável sem declaração e tipo trocado param na compilação:

```text
[ERRO DE COMPILAÇÃO] Erro Semântico: Tipo inválido para 'idade'. Declarada como 'numerus', mas recebeu uma expressão do tipo 'textus'.
```

</details>

<details>
<summary><strong>Inteiro cabe em decimal, mas não o contrário</strong></summary>
<br>

Um `decimalis` aceita um `numerus`. Toda divisão resulta em `decimalis`, então guardar o resultado em um `numerus` é erro de tipo, e não um arredondamento escondido.

</details>

<details>
<summary><strong>O `pro` inclui o último número</strong></summary>
<br>

`pro (i = 1 usque 3)` passa por 1, 2 e 3. O `range` do Python pararia no 2, então o gerador soma um ao limite.

</details>

## Como rodar

Você precisa de Python 3.

```bash
git clone https://github.com/A3-Transpilador/transpilador-latim.git
cd transpilador-latim
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Pelo terminal:

```bash
python3 main.py programa.latim
python3 saida.py
```

Ou pela interface gráfica, com editor, console e o Python gerado:

```bash
python3 gui.py
```

A interface usa o Tkinter. Se ele faltar no Ubuntu, Debian ou WSL, instale com `sudo apt-get install python3-tk`.

Os arquivos `teste_*.latim` são exemplos prontos. O `teste_erro.latim` e o `erro_semantico.latim` falham de propósito. Para os testes do parser:

```bash
python3 -m pytest
```

## O que isso não resolve

- Todo o código é convertido para minúsculas antes da análise, inclusive os textos: `scribe("Salve").` imprime `salve`.
- Não há funções, `e`/`ou` nas condições, nem acesso a um item da lista.
- Os testes automatizados cobrem o parser. A análise semântica e a geração são conferidas pelos exemplos.

## Equipe

- **Gabriel Almeida Passos Souza**
- **Rafael Silva Rangel de Almeida** · [Portfólio](https://portifolio.rafaelrangelalmeida.com/#latim) · [GitHub](https://github.com/Rafael19722)
- **Vitor Pio Vieira**
