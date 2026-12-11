# `if-skill`

Agent Skills for the [`if-lang`](https://github.com/davidseegert/if-lang) Interactive Fiction ecosystem.

## Included Skills

| Skill | Path | Purpose |
| :--- | :--- | :--- |
| **`if-lang`** | [`if-lang/SKILL.md`](if-lang/SKILL.md) | Language guide & reference for agents authoring `.if` games (project layout, prefixes, right-to-left stack model & operand order, built-in words, scoping, objects/commands/aliases, control flow, callbacks, web control codes, and CLI workflow). |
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
