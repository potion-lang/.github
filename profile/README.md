<p align="center">
  <img src="https://raw.githubusercontent.com/potion-language/potion/main/docs/potion.svg" alt="The Potion icon" width="96">
</p>

# Potion

A statically typed language that compiles to the BEAM, the Erlang and Elixir virtual machine. Pure
functions can also be compiled to native code.

**[potion-lang.org](https://potion-lang.org)**: what Potion is, how to install it, and the documentation.

**[Take the tour](https://tour.potion-lang.org)**: lessons in the browser, with programs that you can change and run.

```potion
module Greeter {
    export function hello(name: string): string {
        return "Hello ${name}";
    }
}
```

| Repository | What it is |
|---|---|
| [potion](https://github.com/potion-language/potion) | the compiler, the built-in library, the documentation, the formatter and the language server |
| [web](https://github.com/potion-language/web) | JSON APIs, HTML pages, forms, logins and WebSockets |
| [postgres](https://github.com/potion-language/postgres) | a Postgres database for checked `sql"..."` queries |
| [tour](https://github.com/potion-language/tour) | the language tour: lessons whose programs can be changed and run |
| [website](https://github.com/potion-language/website) | potion-lang.org |
| [zed-potion](https://github.com/potion-language/zed-potion) | Potion in the Zed editor |
| [tree-sitter-potion](https://github.com/potion-language/tree-sitter-potion) | the grammar, for editors |

Start with [the documentation](https://potion-lang.org/docs/) or
[the examples](https://github.com/potion-language/potion/tree/main/examples).
