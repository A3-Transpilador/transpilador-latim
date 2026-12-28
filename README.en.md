<h1 align="center">Latin Transpiler</h1>

<p align="center">
  A Latin programming language that becomes Python.
</p>

<p align="center">
  <a href="README.md">Português</a> · <strong>English</strong> · <a href="Documentacao%20Transpilador%20Latim.pdf">Documentation (PDF, Portuguese)</a> · <a href="slide.pdf">Slides (Portuguese)</a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
</p>

You write in Latin, and the transpiler checks the types and generates a Python file ready to run.

```text
principium
  numerus n.
  pro (n = 1 usque 3) {
    scribe(n * 2).
  }
finis
```

Becomes:

```python
for n in range(1, (3) + 1):
    print((lambda x: round(x, 2) if isinstance(x, float) else x)((n * 2)))
```

Group project for the Theory of Computation and Compilers course at UNIFACS, in Brazil.

## How it works

```mermaid
flowchart LR
    S[".latim code"] --> P["Parsing<br/>Lark, LALR"]
    P --> T["Syntax tree"]
    T --> V["Semantic analysis"]
    V -->|valid| G["Code generation"]
    V -->|error| E["Stops and explains"]
    G --> Y["saida.py"]
```

| Stage | File |
|---|---|
| Grammar | [`src/grammar.lark`](src/grammar.lark) |
| Syntax tree | [`src/models.py`](src/models.py), [`src/parser_service.py`](src/parser_service.py) |
| Semantic rules | [`src/semantic_service.py`](src/semantic_service.py) |
| Python generation | [`src/generator_service.py`](src/generator_service.py) |

## The language

Every program sits between `principium` and `finis`, and each simple command ends with a period. Comments start with `//`.

| Type | Python |
|---|---|
| `numerus` | `int` |
| `decimalis` | `float` |
| `textus` | `str` |
| `veritas` | `bool` (`verum`, `falsum`) |
| `inanis` | `None` (`nihil`) |
| `collectio` | `list` |

| Command | Example |
|---|---|
| Declare | `numerus a, b.` |
| Assign | `a = 5 + 2 * 3.` |
| Read and write | `lege(a).` · `scribe(a).` |
| Condition | `si (a > 0) { ... } aliter { ... }` |
| Counted loop | `pro (i = 1 usque 10) { ... }` |
| While loop | `dum (a > 0) { ... }` |
| Do-while loop | `fac { ... } dum (a > 0).` |

## Decisions that could have gone another way

<details>
<summary><strong>Errors show up before running</strong></summary>
<br>

Python would only complain about adding text to a number once the line ran. Here, undeclared variables and wrong types stop at compile time:

```text
[ERRO DE COMPILAÇÃO] Erro Semântico: Tipo inválido para 'idade'. Declarada como 'numerus', mas recebeu uma expressão do tipo 'textus'.
```

</details>

<details>
<summary><strong>An integer fits in a decimal, but not the other way</strong></summary>
<br>

A `decimalis` accepts a `numerus`. Every division yields a `decimalis`, so storing the result in a `numerus` is a type error rather than hidden rounding.

</details>

<details>
<summary><strong>`pro` includes the last number</strong></summary>
<br>

`pro (i = 1 usque 3)` goes through 1, 2 and 3. Python's `range` would stop at 2, so the generator adds one to the limit.

</details>

## Running it

You need Python 3.

```bash
git clone https://github.com/A3-Transpilador/transpilador-latim.git
cd transpilador-latim
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

From the terminal:

```bash
python3 main.py programa.latim
python3 saida.py
```

Or with the graphical interface, which has an editor, a console and the generated Python:

```bash
python3 gui.py
```

The interface uses Tkinter. If it is missing on Ubuntu, Debian or WSL, install it with `sudo apt-get install python3-tk`.

The `teste_*.latim` files are ready-made examples. `teste_erro.latim` and `erro_semantico.latim` fail on purpose. For the parser tests:

```bash
python3 -m pytest
```

## What this does not solve

- All code is lowercased before parsing, including text: `scribe("Salve").` prints `salve`.
- There are no functions, no `and`/`or` in conditions, and no access to a single list item.
- Automated tests cover the parser. Semantic analysis and code generation are checked through the examples.

## Team

- **Gabriel Almeida Passos Souza**
- **Rafael Silva Rangel de Almeida** · [Portfolio](https://portifolio.rafaelrangelalmeida.com/en/#latim) · [GitHub](https://github.com/Rafael19722)
- **Vitor Pio Vieira**
