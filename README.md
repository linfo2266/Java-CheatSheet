# Java Cheat Sheet — LINFO2266

A collaborative Java cheat sheet, written in LaTeX, to prepare for the **machine exam** of LINFO2266.

The goal is simple: **one single page** (A4 landscape) with the **Java syntax and language structure** you might forget under exam pressure (how to declare a generic class, the switch-expression syntax, try-with-resources, how to implement `Iterable`, ...).

Students are encouraged to **contribute through Pull Requests**: add what is missing, fix what is wrong, make it clearer.

## ⚠️ One page, no more

The cheat sheet is **strictly limited to one page**. The CI fails if the PDF has more than one page.
This means every line has to earn its place: if you add something, consider what could be shortened or removed.
Concise and useful beats exhaustive.

## Scope

During the machine exam you complete methods in an existing Java project (like the course exercises: A*, branch and bound, DP, constraint programming, ...). The cheat sheet should contain what you need to **write that kind of code**, nothing more.

✅ **In scope**:
- basic syntax: numbers, casts, `Math`, `Integer.MAX_VALUE` / `Double.MAX_VALUE`, common traps
- control flow, arrays (incl. 2D)
- writing a small class, `equals` / `hashCode`, `Comparable`, `instanceof`
- generics as used in the course (`Node<S>`, ...)
- `try` / `catch`, `throw`
- lambdas and comparators
- `java.util` data structures: `List`, stack, queue, `PriorityQueue`, `HashMap` / `HashSet`, `BitSet`

❌ **Out of scope**:
- Java features never needed in the course code (string manipulation, `switch`, records, I/O, ...)
- course theory (algorithm explanations, complexity proofs, ...)
- algorithm implementations or solutions to exercises / past exams

Before adding something, ask yourself: *"Would I actually type this during the exam?"* When in doubt, open an issue first.

## Repository layout

```
cheatsheet.tex          # main file: layout, styles and \input of the sections
sections/
  01-basics.tex
  02-control-flow.tex
  ...
  08-data-structures.tex
.github/workflows/      # CI: compiles the PDF and checks it fits on 1 page
```

Each topic lives in its own file under `sections/`, so that several people can work in parallel without merge conflicts.

## Building the PDF

You need a LaTeX distribution (TeX Live, MiKTeX or MacTeX) with `latexmk`:

```bash
latexmk -pdf cheatsheet.tex
```

Clean build files with `latexmk -C`.

No local LaTeX? Use [Overleaf](https://www.overleaf.com/) (upload the repo as a zip), or just open your PR: the CI compiles the PDF and attaches it as a downloadable artifact in the *Actions* tab.

## How to contribute

1. **Fork** this repository and create a branch: `git checkout -b add-switch-patterns`
2. Edit the relevant file in `sections/` (or create a new one and add an `\input{sections/...}` line in `cheatsheet.tex`).
3. Build the PDF locally and check that it still looks good **and still fits on one page**.
4. Commit, push, and **open a Pull Request** with a short description of what you changed.

### Writing conventions

- Write code in a `lstlisting` block; it is automatically styled as Java:
  ```latex
  \begin{lstlisting}
  for (int i = 0; i < n; i++) { ... }
  \end{lstlisting}
  ```
- Use `\code{...}` for short inline snippets: `\code{a.equals(b)}`.
- Keep it **short**: this is a one-page cheat sheet, not a tutorial. Prefer one good example over a paragraph of text, and don't repeat things that are obvious.
- Make sure your snippets are **valid Java** (use `...` for omitted parts).
- Write in **English**.
- Mention the Java version for recent features (e.g. `// Java 16+`).
- One topic per PR makes review much easier.

## License

Content is shared for educational purposes. By contributing you agree that your contribution is shared under the same terms as the rest of the repository.
