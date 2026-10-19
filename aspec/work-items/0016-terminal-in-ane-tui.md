# Work Item: Feature

Title: terminal in ane TUI
Issue: issuelink

## Summary:
- Add a built-in terminal inside the ane TUI.
- Change the file tree toggle keybinding from `Ctrl-T` to `Ctrl-O`.
- Make `Ctrl-T` toggle a terminal panel that occupies the bottom third of the editor pane.
- Use VT100 terminal emulation and launch the system default shell in the working directory where ane was launched, or the parent directory when ane was launched with a file path.
- Keep the terminal process alive when the panel is toggled closed.
- Do not instantiate the terminal process until the first time the terminal panel is opened. The terminal panel is closed by default.

## User Stories

### User Story 1:
As a: developer

I want to:
Open a shell inside the ane TUI with `Ctrl-T`

So I can:
Run commands from the same project context without leaving the editor

### User Story 2:
As a: developer

I want to:
Hide and reopen the terminal panel without killing the shell

So I can:
Keep long-running commands, shell state, and command history alive while returning screen space to the editor

### User Story 3:
As a: developer using the file tree

I want to:
Use `Ctrl-O` to toggle the file tree sidebar

So I can:
Use `Ctrl-T` consistently for the terminal panel without losing fast tree access


## Implementation Details:

### 1. Add terminal state to the editor model
- Extend `EditorState` in `src/data/state.rs` with terminal-related fields:
  - `terminal_open: bool` - default `false`
  - `terminal: Option<TerminalSession>` or equivalent frontend-owned handle - default `None`
  - `terminal_scroll_offset`, cursor metadata, and any output buffer needed by the renderer
  - `terminal_focused: bool` if terminal input focus is separate from editor focus
- Keep the terminal session lazy. `terminal` must remain `None` until `Ctrl-T` opens the panel for the first time.
- Preserve the session object when `terminal_open` is set back to `false`.

### 2. Implement a VT100 terminal session abstraction
- Add a TUI-only terminal module, for example `src/frontend/tui/terminal.rs`, responsible for:
  - spawning the shell under a pseudo-terminal
  - reading PTY output asynchronously
  - feeding output through a VT100 parser
  - exposing a renderable screen buffer
  - writing key input back to the PTY
  - resizing the PTY when the terminal panel size changes
- Prefer proven crates rather than hand-rolling PTY and VT100 behavior. A likely split is:
  - PTY/process management: `portable-pty` or an equivalent cross-platform PTY crate
  - VT100 parsing/screen model: `vt100`, or `vte` plus a small screen model if `vt100` is not sufficient
- Gate any new crates behind the existing `frontends` feature in `Cargo.toml`; the library build with `default-features = false` must not pull terminal UI dependencies.
- Resolve the shell command as:
  - Unix: `$SHELL`, falling back to `/bin/sh`
  - Windows: `%COMSPEC%`, falling back to `powershell.exe` or `cmd.exe`
- Resolve the shell working directory using the same root logic already used by `tui::app::run`:
  - launched with a directory: use that directory
  - launched with a file: use `path.parent().unwrap_or(".")`

### 3. Update keybinding behavior
- In `src/frontend/tui/app.rs`, change the global `Ctrl-T` handler from `toggle_tree(state)` to terminal toggle behavior.
- Add a global `Ctrl-O` handler for `toggle_tree(state)`.
- Resolve the current `Ctrl-O` collision: `Ctrl-O` is already used when a buffer has changed on disk to reload/open the newer version. Since this work item requires `Ctrl-O` for the file tree, move the disk-reload action to a different explicit binding and update the status-bar hint/tests with the new key.
- Ensure tree rename/delete/new-file input still absorbs control shortcuts before global tree/terminal shortcuts, matching the existing priority pattern in `handle_key`.

### 4. Split editor and terminal layout
- Update `compute_pane_layout` in `src/frontend/tui/app.rs` so `pane_area` can be split vertically when `state.terminal_open` is true:
  - editor render area: top two thirds of the editor pane
  - terminal area: bottom one third of the editor pane
  - preserve title bar, status bar, file tree sidebar, and chord box behavior
- When both chord box and terminal are visible, keep layout deterministic. The chord box should remain an overlay/input surface for chord mode; it must not obscure terminal content in a way that makes the active input impossible to see.
- Recalculate `adjust_scroll_offset` using the reduced editor render height when the terminal panel is open.
- Add a `terminal_pane::render` module or a `terminal::render` function that renders the VT100 screen buffer in the terminal area with a minimal border/title only if consistent with existing TUI styling.

### 5. Route input to the terminal when appropriate
- Decide and implement a clear focus model:
  - simplest acceptable model: opening the terminal focuses it; `Ctrl-T` hides it and returns focus to the editor/chord state
  - if terminal focus is separate, add a small status indicator and a key to return focus to the editor
- When terminal is focused, forward printable keys, Enter, Backspace, Tab, arrows, and common control keys to the PTY rather than editing the buffer or chord input.
- Keep global quit/save/tree/terminal shortcuts reachable according to the existing modal priority rules.

### 6. Process lifecycle and cleanup
- The terminal process should stay alive across hide/show toggles.
- On ane exit, gracefully terminate or drop the PTY/session after leaving the alternate screen and raw mode cleanup path remains reliable.
- If the shell exits while the terminal panel is hidden, keep a visible terminal status when reopened and allow the next open/toggle path to restart or explicitly report that the shell exited.


## Edge Case Considerations:
- First `Ctrl-T` should create exactly one shell session; subsequent toggles must reuse it.
- Very small terminal heights may make one third of the pane unusable. Clamp the terminal panel to a practical minimum and avoid underflow in `Rect` calculations.
- If the editor pane is too short to show editor, chord box, and terminal content, prioritize not panicking and keep the status bar visible.
- `Ctrl-O` currently conflicts with disk-change reload behavior. The implementation must update key handling, status text, and tests together so the user is not shown stale shortcut hints.
- Launching ane with a relative file path should still give the shell the intended parent working directory after any canonicalization already performed by `EditorState`.
- Shell startup failures should not crash the TUI; show an error in `status_msg` and allow retry on the next terminal open.
- PTY output may arrive while the terminal is hidden; buffer it so the screen is current when reopened, with bounded memory if the chosen VT100 screen model does not already bound history.
- Terminal output containing escape sequences, alternate screen mode, cursor movement, colors, and clear-screen commands should be handled by the VT100 layer, not printed literally.
- Resizing the ane window while the terminal is open should resize both the rendered terminal area and the underlying PTY.
- Mouse handling should continue to target the editor/tree unless terminal mouse support is explicitly implemented.
- Windows shell and PTY behavior may differ from Unix; keep platform-specific code isolated in the terminal session abstraction.

## Test Considerations:
- Unit test `EditorState` defaults: terminal is closed and no terminal session is created for both file and directory startup.
- Unit test key handling: `Ctrl-T` toggles terminal open/closed and does not call the tree toggle path.
- Unit test key handling: `Ctrl-O` toggles the file tree in normal TUI states.
- Unit test the remapped disk-reload shortcut and update existing status-bar tests that currently expect `Ctrl-O`.
- Unit test layout calculations for terminal closed/open, tree closed/open, and chord box visible states. Assert the terminal area is the bottom third of the editor pane and editor area uses the remaining space.
- Unit test small-height layouts to ensure no `Rect` underflow or panics.
- Unit test shell working-directory resolution for directory launches and file launches.
- Unit test lazy initialization by injecting a fake `TerminalSession` factory and asserting no session is created until the first open.
- Unit test hide/show persistence by asserting the same fake session is reused after close and reopen.
- Add integration or component tests with a fake PTY/session for input routing, output buffering, resize calls, shell-exit status, and cleanup.
- Run the existing TUI test suite plus full `cargo test --features frontends` after implementation.

## Codebase Integration:
- Follow established conventions, best practices, testing, and architecture patterns from the project's aspec.
- Keep terminal implementation in the TUI/frontend layer. Do not add terminal process state to chord engine, LSP engine, buffer logic, or the public `ane::core` API.
- Use `src/frontend/tui/app.rs` for event-loop wiring, keybinding priority, layout splitting, and lifecycle cleanup because those concerns already live there.
- Use `src/data/state.rs` only for serializable/simple editor state fields and lightweight handles needed by the TUI; keep PTY-specific behavior in the TUI terminal module.
- Add rendering in a new small module such as `src/frontend/tui/terminal_pane.rs` rather than expanding `editor_pane.rs`, which should remain focused on buffer rendering.
- Preserve existing raw-mode and alternate-screen cleanup ordering in `tui::app::run`; terminal process cleanup must not prevent `DisableMouseCapture`, `disable_raw_mode`, or `LeaveAlternateScreen` from running.
- Update user-facing shortcut strings wherever they exist, including the empty-editor welcome text and status-bar disk-change hints.
- Keep new dependencies optional under `frontends` so `ane = { default-features = false }` remains lightweight for agent/library consumers.
