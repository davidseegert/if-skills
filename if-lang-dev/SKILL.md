---
name: if-lang-dev
description: >-
  Development guide for contributors and agents modifying the `if-lang` engine,
  compilers, CLI/Web/MUD/WASM targets, linter/LSP, editor extensions,
  documentation, or skills across the multi-repository workspace. Use when
  adding, changing, or fixing language features or engine behavior.
---

# `if-lang` Language & Engine Development Guide

Use this checklist whenever modifying `if-lang` syntax, built-in words, runtime semantics, or tooling so every backend, test suite, doc, and skill stays in sync.

---

## 1. Multi-Repository Layout

`interactive-fiction/` is an umbrella folder (not a git repository itself). Each subproject has its own repository/lifecycle:

| Directory | Git Repo | Role |
| :--- | :---: | :--- |
| `interactive-fiction/if-lang/` | Yes | Core Go engine, shared IR, C/ES5 JS/Z-code/Glulx compilers, CLI, Web/MUD servers, WASM, encryptor, linter, LSP, conformance tests |
| `interactive-fiction/if-website/` | Yes | Hugo documentation site (`content/docs/`, `static/grammars/`, `static/if.tmLanguage.json`) |
| `interactive-fiction/if-vscode/` | Yes | VS Code extension (`syntaxes/if.tmLanguage.json`, LSP client, `update.sh`; no bundled `if-lsp` — resolves workspace or `PATH` `if-lsp` / `if --lsp`) |
| `interactive-fiction/if-zed/` | Yes | Zed extension (`tree-sitter-if/grammar.js`, `languages/if/`, `grammars/if.wasm`) |
| `interactive-fiction/if-skill/` | Yes | Agent skills (`if-lang/SKILL.md`, `if-lang-dev/SKILL.md`) |

**Git reminder:** Check `git status` and commit inside each modified sub-repository (`if-lang/`, `if-website/`, `if-vscode/`, `if-zed/`, `if-skill/`) individually.

---

## 2. Core Engineering Rules

1. **Zero external Go dependencies:** Go standard library only in `if-lang/`. Never add third-party modules to `go.mod`.
2. **Vanilla JS/CSS only:** No frontend frameworks or npm build pipelines in `pkg/web/` or `pkg/wasm/`.
3. **Human-readable plain-text state:** Persist named saves and inspectable game state as key-value `.if` files (`save/<game>/_current.if` in dev/debug and persistent session modes; normal production CLI active state uses `MemoryStorage`/`HybridStorage` in RAM while save slots remain on disk).
4. **Clean formatting & test fixtures:** Run `gofmt` on all edited Go files. Never leave `data_test/` or `save_test/` mutated after tests.

---

## 3. Mandatory Feature Parity Checklist

When adding or changing a language feature, word, prefix, or behavior, update **all** applicable layers:

### A. Interpreter & Runtime (`if-lang/pkg/engine/`)
- Parser / AST / execution: `interpreter.go`, `scripting.go`, `abstraction.go`, `parser.go`, `parserAbstraction.go`, `variable.go`.
- Built-in words & commands: `words.go`, `inputCommands.go`, `user_commands.go`, `mud_commands.go`.
- Errors & localization: `i18n.go`, `i18n_keys.go`, `i18n/en.json`, `i18n/de.json`.

### B. Shared IR & Compiled Targets (`if-lang/pkg/`)
- **Shared IR:** `pkg/ir/` (`ast.go`, `loader.go`).
- **Output command registry:** `pkg/tagreg/` (`tagreg.go`) — recognized `<# ... #>` presentation commands (palette, style flags, parsing helpers).
- **ANSI C89 (`--c`):** `pkg/cgen/` (`compiler.go`, `runtime.go`) & `cmd/if-c/`.
- **ES5 JavaScript (`--js`):** `pkg/jsgen/` (`compiler.go`, `runtime.go`, `cli.go`, `jsgen_test.go`) & `cmd/if-js/`.
- **Z-machine (`--zcode`):** `pkg/zcode/` (`compiler.go`, `runtime.go`, `runtime_parser.go`, `asm.go`) & `cmd/if-zcode/`.
- **Glulx 3.1.2 (`--glulx`):** `pkg/glulx/` (`compiler.go`, `runtime.go`, `runtime_parser.go`, `asm.go`) & `cmd/if-glulx/`.
- If a target has genuine platform limits (e.g., Z-machine constraints), record the exclusion in `testdata/conformance/<case>/meta.json` (`"skip"`) and document it in `if-website/content/docs/deployment/`.

### C. Runtime & Deployment Modes
- **CLI & Embedded (`-tags embedded`):** `pkg/cli/`, `cmd/if-cli/`, `pkg/engine/fs_embedded.go`, `pkg/encrypt/`.
- **Single-Player Web Server:** `pkg/server/`, `pkg/web/` (`handler.go`, `static/if.js`, `static/index.html`).
- **Multiplayer MUD:** `pkg/mudserver/`, `pkg/mudclient/`, `pkg/engine/mud_commands.go`, `pkg/engine/shared_state.go`, `pkg/engine/world_store.go` — verify thread safety, turn serialization (`LockTurn`), `_world/` sharding, and per-user state isolation (`storage` / `MudManager`).
- **WebAssembly (WASM):** `cmd/if-wasm/`, `pkg/wasm/`, `pkg/engine/storage_wasm.go` (build via `interactive-fiction/wasm.sh`).
- **Unified Dev Binary (`-tags dev`):** `cmd/if/`, `pkg/engine/dev_on.go`, `pkg/engine/dev_off.go`.

### D. Static Linter & LSP (`if-lang/pkg/lint/`, `if-lang/pkg/lsp/`)
- **Linter (`if --check`):** `if-lang/pkg/lint/` — update `words_meta.go` (new built-in words, stack signatures, `PopCount`/`PushCount`, system variables), `validator.go`, and `indexer.go`.
- **LSP (`if --lsp` / `if-lsp`):** `if-lang/pkg/lsp/` (`features.go`, `server.go`) — keep hover, completion, and diagnostics aligned.

### E. Editor Syntax Extensions (`if-vscode/`, `if-zed/`, `if-website/`)
Whenever syntax, prefixes, keywords, or built-in words change, update **all** syntax definitions:
- **VS Code (`if-vscode/`):** update `syntaxes/if.tmLanguage.json` (and `language-configuration.json` if needed), then repackage via `if-vscode/update.sh` (`npx @vscode/vsce package`). No LSP binary is bundled; test against an installed `if`/`if-lsp` on `PATH` or in the workspace.
- **Zed (`if-zed/`):** update `tree-sitter-if/grammar.js`, regenerate the parser / `grammars/if.wasm`, and update `languages/if/` queries (`highlights.scm`, `indents.scm`, `outline.scm`, `brackets.scm`, `config.toml`) as needed.
- **Website grammar mirror (`if-website/`):** sync `static/if.tmLanguage.json` and `static/grammars/if.tmLanguage.json`.

### F. Tests & Conformance Suite
- **Unit & integration tests:** Update or add tests in `pkg/engine/*_test.go`, `pkg/cgen/cgen_test.go`, `pkg/jsgen/jsgen_test.go`, `pkg/zcode/zcode_test.go`, `pkg/glulx/*_test.go`, `pkg/lint/lint_test.go`, `pkg/lsp/lsp_test.go`, and `pkg/engine/mud_race_test.go`.
- **Cross-backend conformance:** Add or update a fixture in `if-lang/testdata/conformance/<case>/` (`input.txt`, expected output, optional `meta.json`) so `pkg/conformance/conformance_test.go` verifies identical behavior across `engine`, `cgen`, `jsgen`, `zcode`, and `glulx`.
- **User-facing story tests (`.iftest`):** `if --test` runs `*.iftest` files from a `test/` folder next to the game `data/` folder (recursive; `--test-dir` or a positional file/folder overrides). Implementation lives in `if-lang/pkg/engine/testmode.go` (`RunTestCLI`/`RunTestFiles`, `TEST`/`INPUT`/`OUTPUT`/`EXPECT` directives — words only, no `>`/`<` shorthands — `:` arrange lines, `?`/`~` gating; fresh engine + in-memory storage per test) and is wired in `if-lang/cmd/if/main.go`. Cover runner changes in `pkg/engine/testmode_test.go`. The runner executes the Go engine only; compiled-backend parity stays with the conformance suite above.

### G. Documentation (`if-website/` & `MANUAL.md`)
- Update `if-website/content/docs/reference/` (e.g., `basic-syntax.md`, `words.md`, `variables.md`, `commands.md`, `objects.md`, `loops.md`, `if-else.md`, `choices.md`, `callbacks.md`, `system-variables.md`), `if-website/content/docs/quick-reference.md`, and `if-website/content/docs/deployment/` as needed.
- Update `interactive-fiction/if-lang/MANUAL.md`.

### H. Agent Skills (`if-skill/`)
- Update `interactive-fiction/if-skill/if-lang/SKILL.md` whenever user-facing syntax, built-in words, operand orders, variable scoping, placeholders, callbacks, output tags, or CLI flags change.
- Update `interactive-fiction/if-skill/if-lang-dev/SKILL.md` whenever repository layout, compiler targets, or build/test workflows change.

---

## 4. Verification Commands

Run from `interactive-fiction/`:

```bash
# Full Go test suite (unit + conformance across engine, cgen, zcode, glulx)
./test.sh
# or:
go test -C if-lang ./...

# Conformance suite specifically
go test -C if-lang -v ./pkg/conformance/...

# Race detector (mandatory for MUD, state cache, or concurrency changes)
go test -C if-lang -race ./...

# Build all targets (runs tests, builds if, if-lsp, cli, server, mud, encrypt, zcode, glulx, c, js)
./build.sh

# Verify embedded & WASM targets when touching FS, storage, web, or encryption code
go build -C if-lang -tags embedded ./cmd/if-cli
./wasm.sh if-demos/kontor          # or any game folder / project containing data/
```
