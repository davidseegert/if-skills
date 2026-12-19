# `if-skill`

Agent Skills for the [`if-lang`](https://github.com/davidseegert/if-lang) Interactive Fiction ecosystem.

## Included Skills

| Skill | Path | Purpose |
| :--- | :--- | :--- |
| **`if-lang`** | [`if-lang/SKILL.md`](if-lang/SKILL.md) | Language guide & reference for agents authoring `.if` games (project layout, prefixes, right-to-left stack model & operand order, built-in words, scoping, objects/commands/aliases, control flow, callbacks, output tags, and CLI workflow). |
| **`if-lang-dev`** | [`if-lang-dev/SKILL.md`](if-lang-dev/SKILL.md) | Contributor guide for agents modifying `if-lang` itself, covering the multi-repository setup and mandatory parity across interpreter, C/ES5 JS/Z-code/Glulx compilers, CLI/Web/MUD/WASM targets, linter/LSP, VS Code & Zed syntax extensions, tests, `if-website` docs, and skills. |

## Usage

Copy or symlink the skill folder(s) you need into your workspace's `.agents/skills/` directory or your global skills directory (for example, `~/.gemini/config/skills/`):

```bash
# Workspace-level
mkdir -p .agents/skills
ln -s /path/to/if-skill/if-lang .agents/skills/if-lang
ln -s /path/to/if-skill/if-lang-dev .agents/skills/if-lang-dev

# Global
mkdir -p ~/.gemini/config/skills
ln -s /path/to/if-skill/if-lang ~/.gemini/config/skills/if-lang
ln -s /path/to/if-skill/if-lang-dev ~/.gemini/config/skills/if-lang-dev
```

## License

Licensed under the [MIT License](LICENSE).

## Ecosystem

| Repository | Description |
| :--- | :--- |
| [**if-lang**](https://github.com/davidseegert/if-lang) | Core Interactive Fiction (`.if`) engine, compilers (C, JS, Z-code, Glulx, WASM), CLI/Web/MUD servers, linter, and LSP |
| [**if-demos**](https://github.com/davidseegert/if-demos) | Playable demo games built with IF (Kontor, Duskhollow, Batavia, Neon Rain, Rabenstein, Visual Novel, Shadow of Eldermere) |
| [**if-ai**](https://github.com/davidseegert/if-ai) | Optional zero-dependency AI intent-resolution sidecar for native `if-lang` hosts |
| [**if-vscode**](https://github.com/davidseegert/if-vscode) | VS Code extension with syntax highlighting and LSP client (requires `if` or `if-lsp` on `PATH`) |
| [**if-zed**](https://github.com/davidseegert/if-zed) | Zed editor extension with tree-sitter grammar and syntax highlighting |
| [**if-skills**](https://github.com/davidseegert/if-skills) | Agent / LLM skills for authoring `.if` games and contributing to the engine |
| [**if-website**](https://github.com/davidseegert/if-website) | Documentation website ([if-lang.org](https://if-lang.org/)) |
