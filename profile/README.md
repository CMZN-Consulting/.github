# CMZN Consulting

We run a proprietary volatility desk in crypto derivatives. The desk funds [Raising](https://github.com/CMZN-Consulting/raising), our research into cooperation with language models whose weights stay fixed.

[A. Arda Uzan](https://github.com/ardauzan) is our **Volatility Desk Lead** and **Director of R&D**.

## Open-source tools

| Project                                                                     | What you can do                                                                                                                                                                                                           |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Diagonal](https://github.com/CMZN-Consulting/antigravity-diagonal)         | Assign Gemini models to plan, review and implement a change in Google Antigravity. [Follow a recorded run](https://github.com/CMZN-Consulting/antigravity-diagonal/blob/main/examples/2026-12-12-tinyroute-audit/RUN.md). |
| [Typify](https://typify.science)                                            | Define a language, check documents and export a grammar for constrained generation. [Try the catalog example](https://github.com/CMZN-Consulting/typify#check-a-catalog).                                                 |
| [Tmux Workplace](https://github.com/CMZN-Consulting/tmux-workplace)         | Build a terminal workspace from a Typify plan. Give people and agents separate seats and mailboxes. [Start with Foundation](https://github.com/CMZN-Consulting/tmux-workplace-foundation).                                |
| [Brainstorm Matrix](https://github.com/CMZN-Consulting/brainstorm-matrix)   | Give seven Claude Code sessions a brief and have them develop and check proposals.                                                                                                                                        |
| [Simulation Matrix](https://github.com/CMZN-Consulting/simulation-matrix)   | Collect independent answers before discussion and preserve disagreements in the final report.                                                                                                                             |
| [Base Model Harness](https://github.com/CMZN-Consulting/base-model-harness) | Run a base model against a local `llama.cpp` server and keep a hash-chained record of turns.                                                                                                                              |
| [Formatter](https://github.com/CMZN-Consulting/formatter)                   | Format tracked files across languages and run the same checks in CI.                                                                                                                                                      |

Both Matrix projects run independently. You can also [install them side by side](https://github.com/CMZN-Consulting/tmux-workplace-foundation/blob/main/examples/matrix-offices.md) in one [Tmux Workplace](https://tmux-workplace.com).

## Volatility desk

We manage one crypto options book. Our software hedges the book’s residual delta and quotes synthetic markets on the same underlying assets. The desk builds its own pricing models, risk systems and execution software.

Our public [Black-76 pricer](https://github.com/CMZN-Consulting/black76-zig) shows how we test numerical changes. A replacement math function can agree to six decimal places and still change a price. We compare every output bit against 3,516 reference cases.

## AI alignment research

**Can a model recognize a valid answer and still write an invalid one?** [Arda’s preregistered study](https://doi.org/10.17605/OSF.IO/WH5R9) compares five matched pairs of base and post-trained models on rules expressed in Typify.

**Can cooperation persist without changing the model’s weights?** [Raising](https://github.com/CMZN-Consulting/raising) explores what happens when a model can read a history of who did what and can decline an assignment. The [position paper](https://github.com/CMZN-Consulting/raising/blob/main/docs/paper/WhitePaper.md) sets out the hypotheses.

The [Lean 4 proof](https://github.com/CMZN-Consulting/raising/blob/main/Raising/OuterFrame.lean) establishes a narrower result. If an implementation starts within its declared constraints and each permitted step preserves them, they hold after any number of steps. Whether models cooperate is an empirical question.

[Manifesto](https://github.com/CMZN-Consulting/manifesto) · [Discuss the research or tools](https://github.com/orgs/CMZN-Consulting/discussions)

## License

© CMZN LTD. Original profile writing is available under CC BY 4.0. Other CMZN projects are proprietary unless their own repositories grant a license. [Profile license and attribution](https://github.com/CMZN-Consulting/.github/blob/main/LICENSE.md)
