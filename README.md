# Pylox

A small scripting language, inspired by Lox with its own syntax. The
interpreter is written in pure Python (standard library only); a bytecode
virtual machine in C is planned later.

This is a learn-by-building project, developed in short iterations: every
iteration ends with something you can run.

**Status:** Iteration 1 in progress.

## Setup

Requires [uv](https://docs.astral.sh/uv/). From the project root:

```sh
uv sync                      # create .venv with Python 3.13
uv run python -m pylox       # start the REPL
uv run python -m unittest    # run the tests
```

## Target language

```text
# Sum 0..4
let total = 0
let i = 0

while i < 5 {
    total = total + i
    i = i + 1
}

if total >= 10 {
    print("done")
} else {
    print(total)
}
```

## How it works

```text
source -> Lexer -> tokens -> Parser -> AST -> Interpreter -> result
```

## Iterations

Each iteration is one vertical slice through lexer, parser, and interpreter.
Build only what the current iteration needs.

- [ ] 1. **Calculator** — `1 + 2 * (3 - 1)` prints `5`
- [ ] 2. **Comparisons, booleans, strings** — `"a" + "b" == "ab"` prints `true`
- [ ] 3. **Variables and statements** — `let x = 1` then `print(x + 1)`; run a script file
- [ ] 4. **Blocks and scope** — inner `let` shadows outer, `{ }` limits lifetime
- [ ] 5. **Control flow** — `if` / `else`, `while`; the target program runs
- [ ] 6. **Functions and closures** — `fn`, `return`, captured variables
- [ ] 7. **Collections** — arrays and dictionaries
- [ ] Later — pattern matching, pipelines, a bytecode compiler (Python),
      a VM and garbage collector (C), generators, tail calls, type inference

## Definition of done

An iteration is done when:

1. its demo works in the REPL (`uv run python -m pylox`);
2. all tests pass (`uv run python -m unittest`);
3. this README is updated and the work is committed.

## Design documents

Long-term design reference. Where they differ from the iteration list above,
the iteration list decides what to build next.

- [Language design](docs/language.md) — syntax, lexical rules, open decisions
- [Architecture](docs/architecture.md) — components, Python/C split, bytecode contract
- [Roadmap](docs/roadmap.md) — milestones beyond the core interpreter
- [Lesson plan](docs/lessons.md) — estimated lesson sizes per milestone

## Website

`site/` is a static bilingual project page (open `site/index.html`; no build
step). The GitHub Actions workflow publishes it to GitHub Pages when `site/`
changes on `main`. Update `completed` in `site/data.js` to advance its progress
map.

## License

[MIT](LICENSE)
