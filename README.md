# Pylox

A small scripting language with a tree-walking interpreter in pure Python
(standard library only). Inspired by Lox, with its own syntax.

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
- [ ] Later — bytecode VM, garbage collection, functional features

## Definition of done

An iteration is done when:

1. its demo works in the REPL (`uv run python -m pylox`);
2. all tests pass (`uv run python -m unittest`);
3. this README is updated and the work is committed.

## License

[MIT](LICENSE)
