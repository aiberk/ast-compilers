# AST Compilers

> **Origin:** Implementations from graduate-level coursework

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![x86-64](https://img.shields.io/badge/x86--64_Assembly-0071C5?style=flat)

Selected code from a multi-phase compiler for MiniC/MiniJava built with JavaCC. Features a C-to-Python transpiler, an x86-64 code generator with stack frame management, and a type checker with error recovery.

## Tech Stack

Java, JavaCC (parser generator), x86-64 assembly, visitor pattern

## What's Inside

| Folder                                             | What It Shows                                                                     |
| :------------------------------------------------- | :-------------------------------------------------------------------------------- |
| [c-to-python-transpiler](./c-to-python-transpiler) | AST visitor that emits Python from a C syntax tree with indentation tracking      |
| [x86-code-generator](./x86-code-generator)         | AST-to-assembly with stack frames, register formals, and label-based control flow |
| [type-checker](./type-checker)                     | Bottom-up type propagation with symbol table lookup and error recovery            |

Each folder has its own README with problem, solution, and design decisions.