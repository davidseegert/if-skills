---
name: if-lang
description: >-
  Guide and reference for writing, organizing, linting, and testing Interactive
  Fiction games in the `if-lang` (`.if`) scripting language. Use when creating
  or editing `.if` game files (rooms, objects, commands, aliases, custom words,
  callbacks, or config).
---

# `if-lang` Scripting Guide

`if-lang` is a line-oriented, indentation-sensitive DSL backed by a right-to-left Forth-like value stack and plain-text state persistence (named save slots always persist; active `_current.if` is written on disk in dev/debug and persistent session modes, while normal production CLI play keeps active state in RAM).

---

## 1. Project Layout (`data/`)

```text
data/
├── rooms/
│   ├── _main.if          # Default starting room (#_main)
│   └── <room>.if         # Room scripts (#<room>)
├── objects/              # Global objects & parent templates (<object>.if) or objects.if; optional _object.if fallback template
├── commands.if           # Global player commands (or commands/<cmd>.if)
├── aliases.if            # Synonym groups separated by blank lines (or aliases/*.if)
├── variables.if          # Global persistent variables ($ name value)
├── config.if             # Engine settings ($ _start_room, $ _prompt, $ _status, etc.)
├── words.if / words/     # Global custom ^ words & ^ _... lifecycle hooks (filenames organizational)
└── server/               # Custom web UI (index.html, CSS, images, audio)
```

Automated tests live **outside** `data/`, in a sibling `test/` folder at the project root (`data/`, `save/`, `test/`), as `*.iftest` files — see §9.

---

## 2. Line Prefixes & Text Formatting

Plain lines print directly with a trailing newline. Blocks use consistent leading indentation (spaces or tabs).

| Prefix | Meaning | Example |
| :--- | :--- | :--- |
| `'` | Comment (ignored) | `' Room setup` |
| `..` | End of line: suppress newline, next line continues with a space. Mid-line: **remove space** (glues words; use before punctuation). Start of line: join to previous line. Alone on a line: blank line | `Hello ..` / `$gold .. !` / `..` |
| `\n` | Explicit extra newline token inside text | `\n` |
| `@` / `@*` | Object definition (`@ name`, `@ red_key`, `@ key, red`, `@ chair < furniture`; `@*` = unique shared object in MUD mode) | `@ brass_key, small` / `@* crown` |
| `!` | Command definition (room, object, or global — player input only) | `! take` |
| `^` | Custom word definition (`^ name [&a] [<type&b>]`), lifecycle hook (`^ _enter`), or explicit call (`@obj^word`) | `^ heal &amount` |
| `:` | Script line (clears current stack / word frame before running) | `: goto #kitchen` |
| `;` | Script line (preserves current stack; useful for multi-value returns) | `; +` |
| `?` | Conditional `if` block (condition evaluated on a fresh stack; runs indented lines if `true`) | `? player_has @key` |
| `~` | Line start: `else` (`~`) / `elseif` (`~ <cond>`, evaluated on a fresh stack); in expressions: word reference (`~word`, `~@obj^word`) | `~ = 1 $$door_open` / `: call ~heal` |
| `%` | While loop (condition evaluated on a fresh stack each check) | `% > &hp 0` |
| `%var` | Iterator loop over space-separated values or `a..b` ranges (values evaluated on a fresh stack) | `%i 1..3` / `%item "a" "b"` |
| `>` | Multiple-choice prompt with indented numbered/labeled options | `> What do you do?` |
| `$` / `$*` | Persistent variable declaration (`$ name value`; `$*` = shared across all MUD players, referenced as `$name`) or inline reference (`$name`) | `$ gold 10` / `$* gate false` |
| `&` | Temporary variable declaration (`& name value`), cleared each turn | `& roll 0` |
| `#` | Room reference | `#kitchen` |

**Inline variable interpolation:** Plain text resolves `$var`, `$$var`, `&var`, and `#room$var` **per whitespace-delimited token**. Punctuation attached directly to a variable name breaks lookup—separate it with a mid-line `..`, which **removes** the space so the punctuation glues to the value:
```if
You have $gold .. coins!
```

---

## 3. Stack Execution Model & Critical Gotchas

Script lines (`:` and `;`) evaluate tokens **from right to left** onto a typed string stack.

- **Fresh stack per directive:** `:` clears the stack before running. `?`, `~ <cond>`, `%`, and `%var` also clear the stack before evaluating their condition/value expression (then pop the boolean or iterator values), so conditions cannot read leftover stack values—carry state between lines in `&`/`$` variables. `;` is the only script line that preserves the current stack (used for multi-line stack scripting inside `^` words).
- **Own-stack expression blocks `( ... )`:** Evaluate a script sub-expression on a fresh frame and splice leftover results onto the parent stack (multiple results allowed; `()` is a no-op; nesting works). Examples: `: print + (+ 1 1) (+ 7 4)` → `13`, `: print + (dup 5)` → `10`, `: print (str_concat "a(b)" "!")` → `a(b)!`; quoted parens stay literal. Single-line only and valid in script/condition expressions (`:`/`;`, `?`/`~`, `%`/`%var`, choice conditions, `EXPECT`), not prose/raw/headers. Tokens evaluate right-to-left (source `)` opens frame, source `(` closes). Unmatched delimiters error before the line runs (lint `unmatched-paren`); `return`/`break`/`continue`/`yield` unwinds open frames and discards unfinished inner values—return computed values outside the block, e.g. `: return (+ 1 1)`.

### Operand Order (Read Left-to-Right Carefully)
Because tokens are pushed right-to-left, binary words pop their **left** operand first (`a`) and **right** operand second (`b`):
- `set`: `: set $var <value>` (or `: set $$gold + 5 $$gold`) — key first, value expression second.
- `-` and `/`: compute **`left - right`** for `-`, and **`left / right`** for `/`:
  - `: set $$gold - $$gold 3` → `$$gold - 3` (subtracts `3` from `$$gold`).
  - `: print / 10 2` → `10 / 2` = `5`.
- `>`, `<`, `>=`, `<=`: compute **`left op right`**:
  - `? >= $$gold 3` → `$$gold >= 3`.
- `random`: order-independent (engine swaps if `min > max`), inclusive.

### Strict Type Rules
- **Rooms** must have `#`: `: goto #hallway`
- **Objects** must have `@`: `: player_take @key`, `? player_has @key`, `: player_drop @key`, `: player_use @key`, `: object_hide @key`
- **`#_hidden` room sentinel**: Hides objects from all rooms; `goto #_hidden` is rejected with an error.
- **Strings** in script lines must be double-quoted: `: set $name "Lukas"`, `%x "north" "south"`
- **Booleans** are unquoted `true` or `false` (`not`, `and`, `or`, `and_all`, `or_all`, `and_n`, `or_n`; conditions expect `Boolean`).
- **Loop & routine early exit:** `break`, `continue`, and `return` exit active loops (`%`/`%var`), commands, `_enter`/`_exit` hooks, or custom words (`words/*.if`). (`return` inside a custom word exits only that custom word.)

---

## 4. Built-in Words Reference

| Category | Word | Usage / Stack Effect | Notes |
| :--- | :--- | :--- | :--- |
| **Game** | `goto` | `: goto #room` | Moves player to room (runs `_exit` / `_enter` + body) |
| | `look` | `: look` | Re-runs current room body (without `_enter`/`_exit`) |
| | `save` / `load` | `: save ["slot"]` / `: load "slot"` | Saves or loads game state |
| | `reset` / `quit` | `: reset` / `: quit` | Resets state / exits engine |
| | `stack_clear` | `: stack_clear` | Clears the stack |
| | `break` / `continue` / `return` | `: break` / `: continue` / `: return` | Early loop/command/custom-word control flow |
| | `ai` | `: ai "fallback"` | Sets runtime AI mode (`"off"` / `"fallback"` / `"always"`); read via `$$_ai_mode` (no-op without host `if-ai`) |
| **Stack** | `print` | `: print <val>` | Pops and prints value |
| | `stack` | `: stack` | Prints stack contents (debug) |
| | `stack_size` | `stack_size` → `<int>` | Pushes current stack length |
| | `dup` / `drop` / `swap` / `over` | stack manipulation | Duplicates, pops, swaps top two, or copies 2nd item |
| **Logic/Math** | `not`, `and`, `or` | `and <b1> <b2>` → `<bool>` | Boolean negation, AND, OR |
| | `and_all`, `or_all` | `and_all <b1>..<bN>` → `<bool>` | AND/OR all booleans currently on the stack (use rightmost or inside clean `:` lines) |
| | `and_n`, `or_n` | `and_n <N> <b1>..<bN>` → `<bool>` | Pop count `N`, then AND/OR `N` booleans (safe to compose mid-expression) |
| | `=`, `!=` | `= <v1> <v2>` → `<bool>` | Compares resolved values |
| | `>`, `<`, `>=`, `<=` | `>= <n1> <n2>` → `<bool>` | Numeric comparison (`n1 op n2`) |
| | `+`, `*` | `+ <n1> <n2>` → `<num>` | Addition / multiplication |
| | `-` | `- <minuend> <subtrahend>` → `<num>` | Computes `minuend - subtrahend` (`n1 - n2`, left-to-right) |
| | `/`, `mod` | `mod <n1> <n2>` → `<num>` | Computes `n1 / n2` and `n1 % n2` |
| | `min`, `max`, `floor`, `abs`, `time_ms` | `min <n1> <n2>` / `floor <n>` / `abs <n>` / `time_ms` | Min, max, floor, absolute value; `time_ms` pushes monotonic elapsed milliseconds, or `-1` on targets without a clock (Z-machine/Glulx) |
| | `random`, `pick` | `random <min> <max>` / `pick <N> <v1>..<vN>` | Random integer or random choice from N items |
| **Strings** | `str_concat`, `str_contains` | `str_concat <a> <b>` / `str_contains <h> <n>` | Concatenation and substring check |
| | `str_len`, `str_lower`, `str_upper` | `str_len <s>` / `str_lower <s>` / `str_upper <s>` | Rune length and case conversion (`ÄÖÜ`/`äöü`) |
| | `str_trim`, `str_starts_with`, `str_ends_with`, `str_split` | `str_trim <s>` / `str_starts_with <s> <prefix>` / `str_ends_with <s> <suffix>` / `%part str_split <s> <sep>` | Trim whitespace, prefix/suffix tests, split into stack pieces (first piece on top; empty sep = whole string) |
| | `to_number` | `to_number <val>` → `<num\|ERROR>` | Parses numeric strings (Z-machine integers only) |
| **Variables** | `set` | `: set $key <value>` | Writes `$` / `$$` / `#r$v` / `&tmp` (errors on `$_`) |
| | `get` | `get <key>` → `<val>` | Resolves variable key onto stack |
| | `unset` | `: unset $var` / `: unset &tmp` | Deletes stored override so authored default applies again; runtime-created vars stop existing; temp vars cleared |
| **Inventory** | `player_take` | `: player_take @item` | Adds 1 to inventory, sets `$_location` to `_inventory` |
| | `player_drop` | `: player_drop @item` | Removes 1 from inventory, sets `$_location` to current room |
| | `player_use` | `: player_use @item` | Decrements inventory count by 1 |
| | `player_has` | `player_has @item` → `<bool>` | True if in `_inventory` with `$_amount > 0`, or anywhere inside a carried container (transitive) |
| | `exists` | `exists <ref>` → `<bool>` | True if defined: `#room`, `@obj` (anywhere), or a variable (`$var`/`@obj$var`/`#room$var`, bubble-up). `&temp` holding a constructed ref string resolves first (dynamic-key test). Silent: never prints errors. |
| | `player_inventory_print` | `: player_inventory_print` | Prints inventory list (bare name per item, `name (xN)` when amount > 1; displayed names use `$ _name` or humanized canonical id, e.g. `@silver_key` → `silver key`) |
| | `room_name` / `object_name` | `room_name #room` / `object_name @obj` | Pushes display name (`$ _name` or humanized id; object names inherit `< parent` and implicit `_object`) |
| | `current_room_name` / `current_object_name` | `current_room_name` / `current_object_name` | Pushes current room / active object display name (same as `$_room_name` / `$_object_name`) |
| | `player_inventory` | `%item player_inventory` | Pushes direct inventory item refs (first on top) for `%var` loops (e.g. `: player_drop $item` drops all); bare name = stack (default) |
| **Objects** | `object_move` | `: object_move @obj #room` / `: object_move @obj @parent` | Moves object to a `#room`, `#_hidden`, `_inventory`, or inside another object; resets amount; rejects cycles |
| | `object_hide` / `object_show` | `: object_hide @obj` / `: object_show @obj` | Moves to `#_hidden` or restores to home room |
| | `object_parent` / `object_holder` | `object_parent @obj` → `<parent>` / `object_holder @obj` → `<string>` | Direct parent (`@parent`, `#room`, `_inventory`, `#_hidden`); `object_holder` pushes canonical holder username (`$_player`) for `@*` in MUD mode, `""` otherwise |
| | `object_inside` | `object_inside @obj @ancestor` → `<bool>` | True if ancestor (object/room) is anywhere in the parent chain |
| | `object_count` / `object_children_print` | `object_count @obj` → `<n>` / `: object_children_print @obj` | Direct-child count / prints direct children like `player_inventory_print` using display names |
| | `object_children` | `%item object_children @obj` | Pushes all direct-child refs (first on top); `%var` pops the whole stack into its snapshot, so e.g. take-all works with `: player_take $item` in the body. No array type needed. Bare name = stack (default) |
| | `objects_here` | `%item objects_here` | Pushes direct occupants of the current room (state-placed, authored default, room-local), first on top, sorted by display name |
| **MUD** | `mud_*` | `mud_say`, `mud_emote`, `mud_broadcast`, `mud_whisper`, `mud_give`, `mud_online`, `mud_login`, `mud_logout`, `mud_create_user`, `mud_delete_user`, `mud_change_username`, `mud_change_password` | Multiplayer script words (`$_player`, `$_player_name`, `$*`/`@*` stored in `save/<game>/_world/`, optional `$ _shared_drop_on_logout true`) |
| **Input** | `> <type$var>` | `> <text$name> Prompt` / `> <word&w> Prompt` | Pauses and reads input into `$var`/`&var` (`text`, `word`, `number`, `float`, `password`); numeric types accept optional `:min..max` range (e.g. `> <number&n:1..10>`). `password` masks input and stores a SHA-512 prehash. |

### Custom Words (`^`), References (`~`), `call`, and `word_of`
Define reusable words with `^ name [params...]` in `words.if`, `words/*.if`, rooms (including `^ _enter` / `^ _exit`), or inside `@ objects` (inherited via `< parent` and the implicit `_object` fallback, overridable by child objects).
- **Declared inputs & variadic `...`:** Declare fixed inputs with `&var` (any type) or `<type&var>` (`number`, `integer`/`int`, `float`, `string`/`text`, `boolean`/`bool`, `room`, `object`, `word`) on the `^` header. Append trailing `...` (`^ count_args ...`, `^ head &a ...`) to move 0+ remaining items from the caller's current stack frame into the word's stack (resolved in caller context before binding fixed inputs). Lifecycle callbacks (`_load`, `_enter`, etc.) cannot declare inputs or `...`. Inside variadic words, use `;` to preserve received items; `?`, `~`, `%`, and `%var` clear the stack before evaluation, so they cannot inspect the received `...` items—use `;` lines (e.g. `; set &n stack_size` or `; + &x`) for direct stack operations and keep cross-line state in `&` variables.
- **Isolated stack:** Fixed-arity words run on their own empty stack frame (`:` clears only the word's stack, `;` keeps values across lines, leftovers append back onto caller stack); variadic words start with the caller frame's remaining items and keep outer caller frames isolated. `?`, `~`, `%`, and `%var` also clear the current word stack before evaluating their expressions.
```if
' data/words.if  (usage: : add_gold 5)
^ add_gold <number&amt>
    : set $$gold + $$gold &amt
```
- **Direct calls:** bare `name` / `^name` (Object → `< parent` → `_object` → Room → Global), `^^name` (explicit global), `@obj^name`, `#room^name`, `#room@obj^name`, `@@obj^name`.
- **References & dynamic dispatch:** `~word` (and `~^^word`, `~@obj^word`, `~#room^word`) pushes a Word reference without executing; `call <~ref>` executes it (preserving remaining stack items); `word_of <@obj|#room> <~name>` resolves dynamically on runtime targets (walking `< parent` then implicit `_object`, pushes `""` if missing); `exists` checks `~` word refs too.
- **Validation:** Overriding a built-in word or duplicate `^ name` in the same scope is an error; local room/object `^` may shadow global `^`.

---

## 5. Variables, Scoping & System Variables

Declare persistent defaults with `$ name value` (top-level `variables.if`, room level, or inside `@ object`). Declare turn-scoped temporary variables with `& name value` (reset at the end of each turn).

- **`$var`** — Bubble-up read & write (`set`): Command Placeholder → Active `%var` Loop → Local Object → Room → Global Object → Global (`config.if` / `variables.if`). Declared globals in `variables.if` are updated anywhere with plain `: set $var <val>` unless shadowed locally; brand-new undeclared `$var` writes default to current scope (`#room@obj$var`, `#room$var`, or `$var`).
- **`$$var`** — Explicit global (`variables.if` / `config.if`), only needed to bypass a same-named local room/object variable.
- **`#room$var`**, **`@obj$var`**, **`@@obj$var`**, **`#room@obj$var`** — Targeted room/object variables.
- **`&var`** — In-memory temporary variable (turn lifetime).

**Read-only system variables (`$_*`):**
- `$_room` (current room, e.g. `#kitchen`), `$_object` (`@name` of the object whose command is executing — the self-reference for inherited `< parent`/`_object` templates, e.g. `: player_take $_object`), `$_name` (context display name: active object `_name` inside object context, else room `_name`; empty outside context; falls back to humanized canonical id), `$_room_name` / `$_object_name` (current room / active object display names; empty object name outside object context), `$_location` (parent pointer: `_inventory`, `#room`, `#_hidden`, or another object `@parent`/`#room@parent`; only meaningful for `@obj$_location`. Declare a starting parent with `$ _location @chest` in the object definition — state written by movement words overrides it. Scope follows the chain transitively and stops at closed containers (`$open false`); declare `$ _location` on instances, not `<` templates), `$_amount` (inventory count), `$_mud` (`"true"` / `"false"`), `$_go`, `$_js`, `$_c`, `$_z`, `$_glulx` (read-only target flags; exactly one of `$_go`/`$_js`/`$_c`/`$_z`/`$_glulx`/`$_mud` is `"true"` — `$_mud` wins over `$_go` in MUD mode), `$_input` (trimmed raw input line for the current turn), `$_focus` (last explicitly referenced object, used as a late fallback when a follow-up command omits the object; cleared on room changes).
- **Display-name metadata:** declare `$ _name "Player Label"` in a room or object definition (objects inherit through `< parent` and implicit `_object`; unset/empty falls back to humanized canonical id, e.g. `@silver_key` → `silver key`, `#dorfplatz` → `dorfplatz`). Never persisted as state and never affects parsing/matching/state keys. Explicit reads: `@obj$_name`, `#room$_name`, `#room@obj$_name`. Inventory, container contents, ambiguity/near-miss labels use display names. Conformance: `27_display_names`.
- Config keys in `config.if`: `_id` (stable game identifier, sanitized; defaults to an 8-character hash when unset; available as `$_id` and used as browser storage namespace `if:<id>:...`), `_start_room` (`"#_main"`), `_language` (`"EN"`), `_prompt` (`"> "`), `_tags` (`true`; `$ _tags false` or `--tags=false` strips all `<# ... #>` output commands), `_status` (unset/`false`; on C89/Go plain-text targets set `true` to print `^ _status` as a regular line before each prompt; Z-Machine/Glulx/JS always use native status destinations when `^ _status` exists). All `_message_*` keys (`_message_unknown_command`, `_message_empty_input`, `_message_inventory_empty`, `_message_inventory_header`, `_message_contents_empty`, `_message_current_room`, `_message_mud_disabled`, `_message_object_not_found`, `_message_cant_do_that`, `_message_missing_object`, `_message_ambiguous`) are **silent when unset** — the engine has no built-in defaults; starter `config.if` files declare English wording. Values are executable one-line `.if` text (`..` glue, `$_room`, `&_command`/`&_object`/`&_objects` temps) or a `~word` reference (e.g. `$ _message_ambiguous ~on_ambiguous` running a `^ on_ambiguous` word from `words.if` / `words/*.if`; inside it, the `ambiguous_objects` word pushes the tied objects). Near-miss messages (`kick duck` → cant-do, `take dragon` → object-not-found, bare `take` → missing-object) fall back to `_message_unknown_command` when unset.

---

## 6. Objects, Commands & Aliases

### Objects (`@`)
```if
@ brass_key, small tarnished
    A heavy brass key.
    $ polished 0

    ! take
    ! grab
        ? not player_has @brass_key
            : player_take @brass_key
            You pocket the key.
        ~
            You already have it.

@ chair < furniture
    A creaky oak chair.
```
- `_` in `@ red_key` marks mandatory words (`red` AND `key` required, any order).
- Words after `,` (`@ key, small brass`) are optional adjectives that boost match score for disambiguation.
- Stack multiple `@` lines to give one object alternative names (nicknames): consecutive `@` lines at the same indent (blank lines/comments between them do not split the group) share one body/commands/variables, each line keeping its own mandatory + optional (`,`) words. The first line is always canonical (put `< parent` there, like stacked `!` whose first line is primary) — all state (`$_location`/`$_amount`, inventory display, `$_object`) lives under the canonical name, and scripts/input may use any name interchangeably (`player_take @brolly`, `: set @umbrella$polished 1`, `player_has @regenschirm` all hit the same object). Identical in Go + C/JS/Z-code/Glulx (conformance `20_object_aliases`). Use `< parent` to inherit commands/properties from `objects/<parent>.if`. (`aliases.if` is different: it equates single *words* everywhere in the game.)
- **Implicit `_object` fallback:** every object (room-local, global, and templates) implicitly inherits from global `@ _object` (defined in `objects/_object.if` or `objects.if`) **after** its explicit `< parent` chain — `child < furniture` resolves `child → furniture → _object`. Put universal default commands/guards/vars/temp vars/`^` words/`_name` there instead of adding `< _object` everywhere. If `_object` is undefined the fallback is silently ignored; `_object` never self-inherits; `_object` is a normal global template (copy-on-write vars, `@@_object$var`, explicit `< _object` all work). Identical in Go + C/JS/Z-code/Glulx (conformance `37_object_implicit_parent`).

### Commands (`!`) & Lifecycle Hooks
- Matching is **bag-of-words** (order-independent) and resolves synonyms via `aliases.if`.
- Resolution order: (1) visible/moved-in objects in room, (2) objects in `_inventory`, (3) room commands, (4) `commands/` / `commands.if`.
- Room lifecycle hooks use `^ _enter` and `^ _exit` (not `!`). `^ _enter` runs before the room body on game start/reset and `goto`; `^ _exit` runs on the old room before `goto` switches rooms.
- Stack multiple `!` lines to share one handler body.
- Declare optional literal words after a comma (same comma syntax as object optional adjectives): `! hang <object$item>, up` matches `hang cloak`, `hang cloak up`, and `hang up cloak`. Each optional word is independently optional, works with stacked `!`, placeholders, and `@obj` refs, and a matched optional word increases specificity; under strict `ignore.if` it is consumed when present. Up to 8 optional words per header. Identical in Go + C/JS/Z-code/Glulx (conformance `40_optional_command_words`).
- Name a specific object in a pattern with `@obj` or `#room@obj`; the token expands to all stacked `@` header names, so `! take @regenschirm` also matches `take brolly`. `@obj` takes the first match (current room → `objects/` → other rooms); `#room@obj` is exact. This is name expansion only (the object need not be present); use `<object$var>` for "whichever accessible object". Use it from room/global commands or for a *different* object — a command inside `@ name` already covers all its names. Identical in Go + C/JS/Z-code/Glulx (conformance `21_object_ref_commands`).
- Capture dynamic arguments with `<number$var>`, `<word$var>`, `<object$var>`, and `<text$var>` (remaining unused tokens joined with single spaces). Use `<text>` or its shorthand `_` for an anonymous remainder placeholder that discards the captured words (other anonymous types: `<object>`, `<word>`, `<number>`, `<float>`):
  ```if
  ! buy <number$qty> <word$item>
      You ask for $qty $item .. .
  ! sayto <object$target> <text$msg>
      You say to $target .. : "$msg"
  ! explain <object$item> _
      Explained.
  ```

### Aliases (`aliases.if`)
Group synonymous words into paragraphs separated by blank lines:
```if
take
grab
pick

examine
inspect
x
```

Alias groups also support contiguous phrase aliases (`look at` under `examine`) and separable/split aliases written `first _ last` (`mach _ auf` under `oeffne`, `greife _ an` under `angreifen`): the first and last tokens are rewritten to the canonical word while tokens between them are preserved.

---

## 7. Control Flow & Choices

```if
' If / Elseif / Else (must align at identical indentation)
? = 0 $$gate_open
    The iron gate is locked.
~ = 1 $$gate_open
    The gate stands ajar.
~
    The gate lies shattered.

' While loop
& tries 3
% > &tries 0
    Tries left: &tries
    : set &tries - &tries 1

' Iterator loop
%i 1..3
    Step $i

' Multiple-choice menu (supports conditional `? <cond>`, `0` auto-numbering, and `0.<id>` hidden stable values; skips if 0 visible)
> What do you ask?
    0.ask_key Ask about the key ? player_has @rusty_key
        "Check the well," he whispers.
    0 Leave
        You step back.
```

---

## 8. Callbacks & Output Tags

- **Callbacks (`data/words.if` / `data/words/*.if`):** Leading-underscore `^` headers (engine-only, non-callable from scripts): `^ _load`, `^ _status`, `^ _before_input`, `^ _after_input`, `^ _before_output`, `^ _after_output`, `^ _before_known_command`, `^ _after_known_command`, `^ _before_unknown_command`, `^ _after_unknown_command`. `^ _status` renders natively on Z-Machine/Glulx, via host `onStatus` on JS, and as a regular line on C/Go only when `config.if` sets `$ _status true` (otherwise skipped); keep it to one short line and never use input/choices inside it.
- **Preformatted lines** (`|` prefix, after any structural indentation): everything after the `|` prints verbatim — leading whitespace is literal (not structure), a bare `\|` prints a blank line, content is never parsed as directives/objects/commands. The marker's indentation decides placement (e.g. inside a `?` branch like any other line). `$vars` still interpolate per token; `..` glue and `\n` escapes are not processed. Use for ASCII maps/tables/aligned text. Use paired `<# fixed #>` / `<# /fixed #>` presentation tags for monospace styling.
- **Presentation tags** (inline or standalone; names are case-insensitive, spaces inside `<# ... #>` optional; closing tags restore the previous value of that channel; `<# style_reset #>` clears all styles/colours and open scopes):
  - Foreground: `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`, `lightgray`, `mediumgray`, `darkgray`, `color_default`
  - Background: `bg_black`, `bg_red`, `bg_green`, `bg_yellow`, `bg_blue`, `bg_magenta`, `bg_cyan`, `bg_white`, `bg_lightgray`, `bg_mediumgray`, `bg_darkgray`, `bg_default`
  - Styles: `bold`, `italic`, `reverse`, `fixed`
  - Closing: `<# /red #>`, `<# /bg_red #>`, `<# /bold #>`, etc.; reset: `<# style_reset #>`
  - Global switch: `$ _tags true|false` in `config.if`; CLI/compilers accept `--tags=true|false`. Web renders styled spans, ANSI terminals render SGR (TTY unless `NO_COLOR`), Z-Machine uses `set_colour`/`set_text_style`, Glulx uses Glk style hints; disabled strips all `<# ... #>` commands.
- **Source text tags** (`<# ... #>`; engine output events). Presentation tags work across targets (see above); engine tags such as `<# choice #>` / `<# /choice #>` are emitted by the engine when `_tags` is enabled and dropped by targets that do not render them. **Web/media tags** are handled by the web frontend only (place alone on a line; ignored elsewhere). `$var` / `&temp` references inside a `<# ... #>` marker are interpolated in place (inline or standalone; string values unquoted) — put machine-readable payloads inside the tag (`<# state $cash $day $city #>`, not `<# state #> $cash $day $city`) so text targets strip them with the tag. Write tags spaced and lowercase as a best practice (`<# show_canvas 800 600 #>`); tag names are case-insensitive, and the unspaced form (`<#show_canvas 800 600#>`) is accepted as a lenient fallback:
  - `<# show_canvas <w> <h> #>`, `<# hide_canvas #>`, `<# clear_canvas <color> #>`
  - `<# image <path> <x> <y> #>` (draws on canvas if shown, otherwise inserts inline `<img>`, relative to `data/server/`)
  - `<# play_music <path> #>`, `<# stop_music #>`, `<# play_sound <path> #>`
  - Register custom tags/parsers in the browser shell via `IFShell.registerTag` / `IFShell.registerTagParser` / `window.IF_TAGS`.

---

## 9. Authoring & Verification Workflow

1. **Scaffold:** `if --new mygame`
2. **Validate statically:** `if --check mygame` (verifies `#room` targets, `@object` / `< parent` definitions, unknown words, stack underflows, read-only `$_` writes, orphan `~`, and `!` placeholders).
3. **Playtest:** `if -game mygame` (CLI) or `if --server -game mygame` (web UI). Dev builds support `--debug` for live `$var` inspection, `#room` teleporting, and `_stack`; `--debug` is refused at startup for encrypted (embedded) games, so debug the plain `data/` source instead.
4. **Test:** `if --test -game mygame` runs all `.iftest` files found recursively in the `test/` folder next to `data/` (override with `--test-dir <dir>` or a positional file/folder). Exit code `0` = all passed, `1` = any failure. See "Story tests (`.iftest`)" below.
5. **Compile (optional):** `if --zcode`, `if --glulx`, `if --c`, or `if --js` (ES5 UMD JS + optional bundled HTML).

### Story tests (`.iftest`)

Each test runs on a fresh engine with an in-memory save (player saves are never touched). Inside a `TEST` block, indented lines are directives (keywords are case-insensitive; uppercase is the documented style):

```if
TEST ada_bread_job
    : set $$gold 0
    : player_take @bread
    : goto #widow_light
    INPUT give bread to ada
    OUTPUT Tomas job done
    EXPECT = 1 $$job_stage
    EXPECT = 12 $$gold
```

- `:`, `;`, `$`, `&` lines **arrange** state with normal script words (their output is discarded); `%` blocks are fed to the interpreter whole.
- `INPUT <text>` feeds one player turn through the normal pipeline. If the turn blocks on a choice menu (`>` prompt), the next `INPUT` line answers it (by number, label, or text; invalid answers re-prompt), mirroring stdin lines in the CLI — only `OUTPUT`/`EXPECT` lines may intervene between the triggering and answering `INPUT`.
- `OUTPUT <text>` asserts the output since the previous `INPUT` contains the text, in order (moving cursor). Bare `OUTPUT` collects following deeper-indented lines, one check per line.
- `EXPECT <condition>` evaluates a stack condition exactly like a `?` line (right-to-left on a fresh stack, must push a boolean), e.g. `EXPECT = 12 $$gold`, `EXPECT player_has @bread`. Failures report line number, condition, and values of mentioned `$variables`.
- `?` / `~` at any level conditionally gate arrange/input/output/expect lines; a new `?` starts a new chain, `~` continues it.
- Unlike `.if`, plain text is **not** allowed at test level — only special lines are (game text appears only as `OUTPUT` payload or inside `%` arrange blocks). Use `'` comments for annotation; any other plain line fails the test.
- First failure stops its test; other tests still run. `--test` runs the Go engine only — multi-backend verification lives in the engine repo's conformance suite (`testdata/conformance/`).

---

## 10. Minimal Complete Room Example (`data/rooms/_main.if`)

```if
' Starting courtyard
You stand in a quiet stone courtyard.
? = 0 $$door_open
    To the north, an oak door is bolted shut.
~
    The northern oak door stands open.
\n
Exits: north.

! north
    ? = 1 $$door_open
        : goto #hallway
    ~
        The oak door is locked.

@ rusty_key, small iron
    A cold iron key resting on the flagstones.
    ! take
        ? not player_has @rusty_key
            : player_take @rusty_key
            You pick up the rusty key.
        ~
            You already carry it.

@ oak_door, heavy
    A reinforced oak door with an iron keyhole.
    ! unlock
    ! open
        ? = 1 $$door_open
            It is already open.
        ~ player_has @rusty_key
            : set $$door_open 1
            : player_use @rusty_key
            The iron lock clicks open!
        ~
            You need the right key.
```
