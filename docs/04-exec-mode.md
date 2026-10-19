# Exec Mode

Exec mode applies a single chord to a file and exits. It is designed for code agents, scripts, and pipelines that need structured edits without an interactive UI.

---

## Basic usage

```sh
ane exec <file> "<chord>"
```

The chord is applied to the file. A unified diff is written to stdout showing what changed. Yank chords output the selected text instead of a diff.

---

## Examples

```sh
# Change a specific line
ane exec path/to/file.rs "cels(target:5, value:\"new text\")"

# Delete a line
ane exec path/to/file.rs "dels(target:3)"

# Replace a function body
ane exec src/main.rs "cifc(target:init, value:\"    todo!()\")"

# Rename a function
ane exec src/lib.rs "cifn(target:get_data, value:\"fetch_data\")"

# Yank (read) the entire file
ane exec path/to/file.rs "yebs"

# Long form works too
ane exec path/to/file.rs "ChangeInsideFunctionContents(target:foo, value:\"return 0;\")"
```

---

## Piping values from stdin

Use `value:-` to read the replacement text from stdin. This avoids shell quoting issues with multiline content:

```sh
echo "new body" | ane exec path/to/file.rs "cifc(target:foo, value:-)"

cat replacement.txt | ane exec src/main.rs "cifc(target:init, value:-)"
```

---

## Output

- **Mutating chords** (Change, Delete, Replace, Append, Prepend, Insert) write a unified diff to stdout.
- **Yank chords** write the selected text to stdout.
- **Errors** are written to stderr with a nonzero exit code.

---

## Frontend-aware behavior

Not all chords are valid in exec mode. Jump chords (`j`) are rejected before any file I/O because the CLI has no cursor:

```sh
ane exec path/to/file.rs "jtfc"
# Error: Jump action requires an interactive frontend; use ane in TUI mode
```

---

## Agent integration

### Teaching ane to your agent

Generate a token-efficient skill file for your code agent:

```sh
ane init claude      # .claude/skills/ane/SKILL.md
ane init codex       # .codex/skills/ane/SKILL.md
ane init gemini      # .gemini/skills/ane/SKILL.md
```

Supported agents: claude, codex, gemini, opencode, cline, maki, charm.

The skill file (under 400 tokens) teaches the agent ane's chord grammar so it can issue `ane exec` commands. Re-run to update the skill to the latest version.

### Common agent patterns

```sh
# Discover what's in a file before editing
ane exec src/server.rs "lefd"                       # list function signatures
ane exec src/server.rs "lefn"                       # list function names only

# Read a function's contents (prefer over reading the whole file)
ane exec src/server.rs "yefc(target:handle_request)"

# Replace a function body with agent-generated code
echo "$GENERATED_CODE" | ane exec src/server.rs "cifc(target:handle_request, value:-)"

# Add a new function after an existing one
echo "$NEW_FUNCTION" | ane exec src/lib.rs "aefe(target:existing, value:-)"

# Delete a deprecated function
ane exec src/server.rs "defs(target:old_handler)"
```

### Append and Prepend line operations

For Line scope, the positional controls whether a new line is created:

```sh
# aals — insert on a NEW LINE after the target line
ane exec src/main.rs "aals(target:10, value:\"    let x = 1;\")"

# aels — append INLINE at the end of the target line (no newline)
ane exec src/main.rs "aels(target:10, value:\" // TODO\")"

# pbls — insert on a NEW LINE before the target line
ane exec src/main.rs "pbls(target:10, value:\"// section header\")"

# pels — prepend INLINE at the start of the target line (no newline)
ane exec src/main.rs "pels(target:10, value:\"/// \")"
```

### Efficiency tips for agents

1. **Discover first**: run `lefd` or `lefn` to learn the file structure before reading or editing.
2. **Read narrow**: use `yefc(target:fn_name)` for one function body, not `yebs` for the whole file.
3. **Edit narrow**: use `cifc(target:fn_name, value:-)` to replace one function body, not `cebs`.
4. **Yank before changing**: run `yefc` to understand what you're replacing before piping new content via `cifc`.

---

## LSP in exec mode

Exec mode auto-detects the project language and starts the language server, just like TUI mode. LSP-scoped chords (Function, Variable, Struct, Member) wait for the server to be ready before executing. Non-LSP chords (Line, Buffer, Delimiter) execute immediately.

---

[<- Using the TUI](03-using-the-tui.md) | [Next: Embedding via Crate ->](05-embedding-via-crate.md)
