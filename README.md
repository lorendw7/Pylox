# Pylox

A small scripting language with an interpreter written in pure Python
(standard library only). Inspired by Lox, with its own syntax.

This is a learn-by-building project: every step below adds one piece of the
interpreter and teaches one idea from compiler theory.

**Status:** not started. No code yet.

## The language (first version)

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

- `let` declares a variable; `=` reassigns it.
- Integers, double-quoted strings, `+ - * /`, `== != < <= > >=`.
- `{ }` makes a block; newlines end statements (no semicolons).
- `#` starts a comment.
- `print` is a built-in function, not a keyword.

Details (decimals, escapes, booleans, scope rules) are decided when the step
that needs them arrives.

## How it works

```text
source text -> Lexer -> tokens -> Parser -> AST -> Interpreter -> output
```

1. **Lexer** — turns characters into tokens: `let x = 10` becomes
   `LET IDENTIFIER(x) ASSIGN NUMBER(10) EOF`.
2. **Parser** — turns tokens into a tree (AST) that shows structure and
   operator precedence.
3. **Interpreter** — walks the tree and runs it.

## Roadmap

- [ ] 1. Tokens and the lexer
- [ ] 2. Expressions: AST and a recursive-descent parser
- [ ] 3. Evaluating expressions
- [ ] 4. Statements, variables, and scope
- [ ] 5. `if` / `while`
- [ ] 6. Running files and a REPL
- [ ] 7. Functions and closures (`fn`)
- [ ] 8. Arrays and dictionaries
- [ ] Later: bytecode VM, garbage collection, functional features

Each step ships with its own tests.

## License

[MIT](LICENSE)
