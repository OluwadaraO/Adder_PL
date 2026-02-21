# Adder Compiler

This project implements a compiler for the **Adder** language. The compiler translates Adder expressions into x86-64 assembly code and produces an executable that evaluates the expression and prints the result.

## Language Features
Adder supports:
- 32-bit signed integers
- Unary operations:
  - `add1`
  - `sub1`
  - `negate`
- Arbitrarily nested expressions

## Compiler Pipeline
1. **Parsing**
   - Uses the `sexp` crate to parse s-expressions.
   - Builds an abstract syntax tree (AST) using the `Expr` enum.

2. **Code Generation**
   - Recursively traverses the AST.
   - Generates x86-64 assembly instructions.
   - Leaves the final result in the `rax` register.

3. **Runtime**
   - A Rust runtime (`runtime/start.rs`) invokes the generated assembly and prints the result.

4. **Build System**
   - A Makefile automates compilation, assembly, and linking using `cargo`, `nasm`, and `rustc`.

## Testing
The `test/` directory contains test cases covering:
- Integer literals (including negatives)
- Each unary operator
- Nested expressions
- Edge cases such as zero and double negation

## How to Run
To compile and run a test:
```bash
make test/example.run
./test/example.run

