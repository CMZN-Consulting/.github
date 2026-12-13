# ⚡ CMZN Consulting

**Proprietary trading.** Crypto derivatives. Volatility.

**AI alignment research.** Raising a language model without changing its weights.

**Open source.** A language for declaring languages. Terminal workplaces built from it.

Long gamma: the world moves more than the smile prepaid. One options book.
Automation hedges the residual and quotes a synthetic market around the same
underlyings. Models, risk, and the software that carries them are built here.

```text
📚  desk options book
          │
          ├── ⚡ automated hedge
          └── 📈 synthetic quotes
                    │
                    ▼
             🎯 execution venue
```

## 📈 Desk

|     | What                                                                                                                                            |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 📚  | One options inventory. Automation does not trade options; it harvests the book.                                                                 |
| ⚡  | Hedge the residual delta. Quote a synthetic market around the same underlyings.                                                                 |
| 💰  | P&L is realised volatility beating implied, spread capture, and tail capture; maker rebates when eligible — not a directional call on the coin. |

## 🛠️ In-house

Nothing in the critical path is rented. Execution is stateless; durable state
and an append-only integrity log live beside it. Research advises; it does not
place orders. The operator surface is read-only.

## 🧪 Research

Vol surfaces, native pricing kernels, evolutionary calibration, typed ledgers.
The interesting pieces stay closed. What we can strip of alpha, we publish.

## 📦 Open source

We publish selected internals so others can inspect and use them. Each repository carries its license and third-party notices.

- **[typify](https://github.com/CMZN-Consulting/typify)**: A small self-declaring language for declaring languages (MIT).
- **[tmux-workplace](https://github.com/CMZN-Consulting/tmux-workplace)**: Builds and runs terminal workplaces from Typify site plans (Apache-2.0).
- **[tmux-workplace-foundation](https://github.com/CMZN-Consulting/tmux-workplace-foundation)**: Two-server tmux workplace starter site built with Tmux Workplace (Apache-2.0).
- **[formatter](https://github.com/CMZN-Consulting/formatter)**: Checks and formats tracked source files across our repositories (MIT).
- **[black76-zig](https://github.com/CMZN-Consulting/black76-zig)**: Black-76 option pricer in Zig (MIT).
- **[brainstorm-matrix](https://github.com/CMZN-Consulting/brainstorm-matrix)**: Seven-seat Claude Code brainstorming room in tmux panes, also exportable as a Tmux Workplace office (MIT).
- **[simulation-matrix](https://github.com/CMZN-Consulting/simulation-matrix)**: Multi-session evaluation protocol and tools, also exportable as a Tmux Workplace office (MIT).

## 🌱 Raising

A second line of work, funded by the desk: raising a language model without
changing its weights. The white paper, a Lean 4 root proof (`0 sorry`), and
the source of a Haskell replay harness (which builds only with four private
sibling repositories) are public. Raising's [Lean proof](https://github.com/CMZN-Consulting/raising/blob/8443d4a1935ae0e213a5f80d664564e98d1b4289/Raising/OuterFrame.lean)
shows that an implementation satisfying a declaration keeps its constraints
when run in a frame meeting the theorem's assumptions. The demonstration with a live model and the
yellow paper (the white paper's formal companion) are not done yet.

- **[raising](https://github.com/CMZN-Consulting/raising)**: the white paper (_Intelligence and Its Existence: The Need for Persistence, Remembering, Control, and Purpose_), Lean 4 root proof (`0 sorry`), Haskell replay demonstration, and a link to the preregistered [WH5R9](https://doi.org/10.17605/OSF.IO/WH5R9) study on OSF (MIT; paper CC BY 4.0).
- **[base-model-harness](https://github.com/CMZN-Consulting/base-model-harness)**: Bun and TypeScript harness for running a base model against a local `llama.cpp` server with an append-only, hash-chained record (Apache-2.0).
- **[manifesto](https://github.com/CMZN-Consulting/manifesto)**: five lines for people and AI models (MIT).

## 💬 Discussions

- **[Discussions](https://github.com/orgs/CMZN-Consulting/discussions)**: the organization-wide public forum for our AI, quant-finance, and open-source work. Say what you think.

## 🧰 Stack

Proprietary trading desk stack (closed source):

|     | Layer       | Languages               | Runtimes      |
| --- | ----------- | ----------------------- | ------------- |
| ⚙️  | Execution   | TypeScript, Zig         | Bun           |
| 🗄️  | State       | Erlang                  | BEAM          |
| 🧮  | Kernels     | Haskell                 | n/a           |
| 🔬  | Research    | Python, Erlang, Haskell | CPython, BEAM |
| 🖥️  | Operator UI | TypeScript, Svelte      | Bun, Browser  |

Public repositories and websites also use Racket, Lean 4, Typify, TypeScript (Bun and Solid), Zig, Haskell, Python, and POSIX shell / Bash.

## ⚖️ License

This organization profile’s original writing is available under CC BY 4.0. Other CMZN projects are proprietary unless their own repositories grant a license. © CMZN LTD. [Profile license and attribution](https://github.com/CMZN-Consulting/.github/blob/main/LICENSE.md)
