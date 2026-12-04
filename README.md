# Crossbones

Turns a Python codebase into a crossword that teaches you the code.
Every answer is a real symbol from the repo, and a verifier guarantees the puzzle can't invent things.

- **Live app:** https://crossbones-zeta.vercel.app/
- **Demo puzzle:** https://crossbones-zeta.vercel.app/crossword.html

![Crossbones landing page](screenshots/landing.png)
*The landing page: paste any public Python repo, or try an example.*

![Solving the click puzzle](screenshots/click.png)
*Solving a clue reveals where the symbol lives, down to the file and line.*

![The verifier rejecting a fake answer](screenshots/verifier.png)
*The verifier rejects BANANASPLIT, a word that isn't in the repo.*

## Who it's for
- **New engineers** learning the codebase they've just joined.
- **Open-source contributors** learning a library before their first pull request.
- **Students and instructors** turning a library into a self-checking exercise.
- **Maintainers** showing what's inside a project, with a nudge to write good docstrings, since docstrings become the clues.

Each clue describes what a function or class does. Solving it reveals where it lives, down to the file and line number, so the finished puzzle doubles as a map of the code.

## The stitch (Frankenstein)
Three things that don't belong together, joined by a fourth:
1. **Static analysis:** `extractor.py` pulls function, class and file names from a repo using Python's `ast`.
2. **A crossword layout algorithm:** `placer.py` crosses each word onto the grid where it fits, tries 50 shuffled word orders, and keeps the grid that fits the most words.
3. **An LLM clue writer:** `clues.py` writes one-line clues (gpt-oss-20b on Groq), cached in `clues_cache.json`.
4. **The verifier:** `verifier.py` checks that every answer is a real symbol, every grid word matches its answer, no clue contains its own answer, and every crossing agrees.

## Two ways to use it
- **Demo page** (`/crossword.html`): a puzzle built from the `click` library, with LLM-written clues and a live verification report. Try the "fake answer" button to watch the checks reject an invented word.
- **Web app** (`/`): paste any public GitHub Python repo, or click an example, and get a fresh puzzle built by the same extractor, placer and verifier. Live puzzles use template clues from docstrings; the demo page shows the LLM-written clues. If any check fails, no puzzle is shown.

## Run it locally
Requires Python 3 (standard library only).

```
python crossbones.py <path-to-a-python-repo>
```

This prints the verified grid and clues and writes `crossword.html` (and `clues_cache.json`) into the folder you run it from. Run it outside this project folder if you don't want to overwrite the demo page.

On Windows, use `py` instead of `python` if `python` isn't found.

Optional LLM clues: set `GROQ_API_KEY` in your terminal first. Clues are cached, so reruns are free.

## See the verifier reject a fake answer
```
python demo_verifier.py <path-to-a-python-repo>
```

## Tests
Property-based tests use `hypothesis` (tests only). Everything else is standard library.

```
python -m pip install hypothesis
python -m unittest discover tests
```
 
## How Kiro was used
- **Spec-driven development** (`.kiro/specs/`): requirements, design and a 13-step task list, all complete. Kiro built the placer, the verifier and their tests from the task list, run in batches in Supervised mode.
- **Steering** (`.kiro/steering/`): project rules that kept Kiro on a standard-library, unittest-only, "answers must be real symbols" track. We later allowed `hypothesis` in `tests/` only, for property-based testing.
- **Agent hook** (`.kiro/hooks/`): a save-triggered hook that runs the unittest suite when `placer.py` or `verifier.py` changes, created through Kiro's Hook UI.
- **Property-based testing:** `hypothesis` checks that every placer grid spells its answers, that the verifier accepts every placer grid, and that corrupting any letter is always rejected. 30 tests pass.
- **MCP** (`mcp_server.py`, `.kiro/settings/mcp.json`): a standard-library MCP server exposes `is_real_symbol` so Kiro can confirm a symbol is real and reject a made-up one while it works.

## Project layout
| Path | What it does |
|---|---|
| `crossbones.py` | Command-line entry point |
| `extractor.py` | Pulls symbols from Python files with `ast` |
| `placer.py` | Builds the crossword grid |
| `clues.py` | Writes clues (Groq or docstring templates) |
| `verifier.py` | The four checks |
| `html_export.py` | Builds the playable puzzle page |
| `api/generate.py` | Vercel function behind the web app |
| `index.html`, `crossword.html` | Landing page and demo puzzle |
| `mcp_server.py` | MCP server for Kiro |
| `tests/` | Unit, integration and property-based tests |
| `.kiro/` | Specs, steering, hook and MCP settings |

## Team
Built by Vishakha Panicker, Diana Sun and Ella Yan for Kiroween 2026.
All commits were pushed from one GitHub account because we worked from a shared Kiro setup.

## License
MIT
