# Neovim config — cheat sheet & onboarding

Built while following _"effective neovim setup for agentic coding towards 2027"_
(https://www.youtube.com/watch?v=BhGWcQtq408).

---

## 5-minute refresher

| I want to…                          | Press                                                |
| ----------------------------------- | ---------------------------------------------------- |
| Find a file                         | `;f`                                                 |
| Search text in the project          | `;r`                                                 |
| Switch between open files           | `\\` (backslash twice)                               |
| Toggle the file tree                | `<Space>e`                                           |
| See what changed (side-by-side)     | `<Space>dv`                                          |
| Open git UI (stage / commit / push) | `;g` → `space` stage, `c` commit, `P` push, `q` quit |
| Copy `path#Lline` for an AI prompt  | `<Space>yf`                                          |
| Jump to next / prev change          | `]c` / `[c`                                          |
| Who wrote this line?                | `<Space>gb`                                          |

`<leader>` = **Space**. `;` is the prefix for pickers (snacks.nvim).

---

## Setup (new machine)

This repo is symlinked into place:

```bash
ln -s ~/repositories/dotfiles/.config/nvim ~/.config/nvim
```

```bash
ln -s ~/repositories/dotfiles/.config/lazygit ~/.config/lazygit
```

Requirements:

- **Neovim 0.12+** (uses the built-in `vim.pack` plugin manager and the experimental `ui2`)
- `brew install lazygit git-delta ripgrep fd tree-sitter-cli`
- `npm i -g commitizen` (for `git cz`, used by `C` in lazygit)
- A Nerd Font in the terminal
- Claude Code (`claude`) for the agentic workflow

First launch installs plugins, treesitter parsers and LSP servers/formatters (Mason)
automatically. Give it a minute, then restart.

Plugin maintenance:

| Task                  | Command                         |
| --------------------- | ------------------------------- |
| Update plugins        | `:lua vim.pack.update()`        |
| Remove a plugin       | `:lua vim.pack.del({ 'name' })` |
| Update LSP/formatters | `:MasonToolsUpdate`             |
| Which formatter runs? | `:ConformInfo`                  |
| Health check          | `:checkhealth`                  |

> `nvim-pack-lock.json` pins plugin versions but is currently in `.gitignore`;
> the comment in `lua/plugins/init.lua` says to commit it. Decide which you want.

---

## Keymaps

Mode: **n** = normal, **v** = visual, **i** = insert. Everything is defined in
`lua/config/keymaps.lua` or in the plugin file named in the "Source" column.

### Finding things (snacks picker — `;` prefix)

| Key         | Action                                         | Source     |
| ----------- | ---------------------------------------------- | ---------- |
| `;f`        | Find files (includes dotfiles)                 | snacks.lua |
| `;r`        | Live grep (includes dotfiles)                  | snacks.lua |
| `;;`        | Reopen the last picker                         | snacks.lua |
| `\\`        | Open buffers (jumps to window if visible)      | snacks.lua |
| `;e`        | Diagnostics (errors/warnings)                  | snacks.lua |
| `;n`        | Notification history                           | snacks.lua |
| `;h`        | Git hunks picker (every changed chunk)         | snacks.lua |
| `;g`        | **lazygit** in a floating window               | snacks.lua |
| `]]` / `[[` | Next / prev LSP reference of word under cursor | snacks.lua |

Inside a picker: type to filter, `<C-j>/<C-k>` move, `<CR>` open, `<Esc>` close.

Telescope is also installed (older habit, same job):

| Key         | Action     |
| ----------- | ---------- |
| `<Space>ff` | Find files |
| `<Space>fg` | Live grep  |
| `<Space>fb` | Buffers    |
| `<Space>fh` | Help tags  |

### Files, windows, tabs, buffers

| Key                     | Mode | Action                                             |
| ----------------------- | ---- | -------------------------------------------------- |
| `<Space>e`              | n    | Toggle Neo-tree file explorer                      |
| `<C-h/j/k/l>`           | n    | Move to window left/down/up/right                  |
| `sh` `sj` `sk` `sl`     | n    | Same, home-row version                             |
| `<Space>,` / `<Space>.` | n    | Move to window left / right                        |
| `ss`                    | n    | Horizontal split                                   |
| `sv`                    | n    | Vertical split                                     |
| `te`                    | n    | New tab                                            |
| `<Tab>` / `<S-Tab>`     | n    | Next / previous tab                                |
| `<Space>bl`             | n    | Pick a buffer from the bufferline (letters appear) |

Neo-tree basics (inside the tree): `a` add file (end with `/` for a folder),
`d` delete, `r` rename, `m` move, `c` copy, `H` toggle hidden, `?` help.
Renames/moves tell the LSP, so TS imports get updated automatically.

### Editing

| Key                | Mode | Action                                                  |
| ------------------ | ---- | ------------------------------------------------------- |
| `<Space>h`         | n    | Clear search highlight                                  |
| `<` / `>`          | v    | Indent and **keep** the selection                       |
| `x`                | n    | Delete char **without** copying it                      |
| `d`                | v    | Delete selection **without** copying it                 |
| `<Space>d{motion}` | n, v | Delete without copying (`<Space>dd`, `<Space>dw`)       |
| `<Space>c{motion}` | n, v | Change without copying (`<Space>cw`)                    |
| `<Space>p`         | v    | Paste over selection and keep the yank                  |
| `<C-v>`            | i    | Leave insert mode and start visual-block                |
| `<Space>yf`        | n    | Copy `relative/path.lua#L12` to clipboard (for prompts) |
| `<Space>yp`        | n    | Copy `/absolute/path.lua#L12` to clipboard              |

Clipboard is shared with macOS (`clipboard=unnamedplus`), so `y` copies to the system clipboard.

> Gotchas:
>
> - Visual `d` does **not** yank. To cut-and-paste a selection, use `y` then `<Space>d`… or just `"+d`.
> - `<Space>dv`, `<Space>dh`, `<Space>dH` are diff commands (below), so `<Space>d` + `v/h/H` won't do a black-hole delete.
> - `<Tab>` is mapped to "next tab", which also kills `<C-i>` (jump forward). Use `<C-o>` to jump back only.

### Coding / LSP (Neovim 0.11+ built-in defaults)

| Key            | Action                 |
| -------------- | ---------------------- |
| `K`            | Hover docs             |
| `gd` / `<C-]>` | Go to definition       |
| `grr`          | References             |
| `gri`          | Implementation         |
| `grn`          | Rename symbol          |
| `gra`          | Code action            |
| `gO`           | Document symbols       |
| `]d` / `[d`    | Next / prev diagnostic |
| `<C-s>` (i)    | Signature help         |

Files are formatted **on save** (conform.nvim: prettier/oxfmt, stylua, shfmt, clang-format, else LSP).
Copilot loads on first insert — `<Tab>` in insert mode accepts a suggestion.

### Git — reviewing changes

| Key         | Mode | Action                                                                                                  | Source        |
| ----------- | ---- | ------------------------------------------------------------------------------------------------------- | ------------- |
| `]c` / `[c` | n    | Next / prev changed hunk                                                                                | mini-diff.lua |
| `<Space>gd` | n    | Toggle inline diff overlay (see the old lines in place)                                                 | mini-diff.lua |
| `<Space>dv` | n    | **Side-by-side diff of all changes** (toggle / jump back to it)                                         | codediff.lua  |
| `<Space>dh` | n    | History of the current file                                                                             | codediff.lua  |
| `<Space>dH` | n    | History of the whole repo                                                                               | codediff.lua  |
| `;h`        | n    | Picker of every changed hunk                                                                            | snacks.lua    |
| `<Space>gb` | n    | Blame this line (popup)                                                                                 | gitsigns.lua  |
| `<Space>gB` | n    | Blame the whole file                                                                                    | gitsigns.lua  |
| `<Space>go` | n    | Open the file **as of the commit** that last changed this line (new tab; repeatable to go further back) | gitsigns.lua  |

Inline blame for the current line shows automatically at end-of-line.

Inside the **CodeDiff** view (`<Space>dv`):

| Key         | Action                                  |
| ----------- | --------------------------------------- |
| `j` / `k`   | In the explorer: move and open the file |
| `]f` / `[f` | Next / prev file                        |
| `]c` / `[c` | Next / prev hunk                        |
| `-`         | Stage / unstage current file            |
| `S` / `U`   | Stage all / unstage all (explorer)      |
| `X`         | Discard changes to file (explorer)      |
| `<Space>hs` | Stage hunk                              |
| `<Space>hu` | Unstage hunk                            |
| `<Space>hr` | Discard hunk                            |
| `gc`        | Toggle compact (only changes + context) |
| `gf`        | Open this file in a normal tab to edit  |
| `t`         | Toggle layout                           |
| `g?`        | **Show all keys**                       |
| `q`         | Close the diff                          |

### Git — staging without leaving the file (gitsigns)

| Key         | Mode | Action                                                            |
| ----------- | ---- | ----------------------------------------------------------------- |
| `<Space>gh` | n    | Stage hunk under cursor (press again on a staged hunk to unstage) |
| `<Space>gs` | n    | Stage whole file (if all staged: unstage it)                      |
| `<Space>gr` | n    | **Revert** hunk under cursor (`u` undoes)                         |
| `<Space>gr` | v    | Revert only the selected lines                                    |

---

## How to commit (you forgot, it's fine)

### Option A — lazygit (the main way)

1. `;g` opens lazygit in a float.
2. You land in the **Files** panel. `j/k` to move.
3. `space` stage/unstage a file · `a` stage **all** · `<CR>` on a file to stage single lines/hunks (then `space` per hunk, `<Esc>` back).
4. Commit:
   - `c` → type message → `<CR>` (quick commit), or
   - `C` → **commitizen** (`git cz`) guided conventional commit (`feat: 🎸 …` style, what this repo uses).
5. `P` (capital) **push** · `p` pull.
6. `e` on a file → closes lazygit and opens that file in the window you came from.
7. `q` quits. `?` shows every key for the current panel.

Other useful lazygit keys: `A` amend last commit · `d` discard file changes ·
`z` undo · `[`/`]` or `1`–`5` switch panels · in Branches panel `n` new branch, `space` checkout.

### Option B — stage in the buffer, commit in lazygit

Review the file with `]c` / `<Space>gd`, stage good hunks with `<Space>gh`
(or the whole file with `<Space>gs`), revert bad ones with `<Space>gr`,
then `;g` → `c` to commit only what you staged.

### Option C — stage inside CodeDiff

`<Space>dv` → walk files with `j/k` → `-` to stage a file / `<Space>hs` a hunk → `q` → `;g` → `c`.

---

## Agentic workflow

Layout: **one terminal pane runs `claude`, the other runs `nvim`** in the same repo
(terminal split, tmux, or two tabs). The agent edits files on disk; Neovim shows
those changes live (gitsigns/mini.diff pick them up).

### The loop

```
 1. Point          2. Agent works       3. Review                 4. Accept / fix       5. Commit
 ───────────       ──────────────       ──────────────────        ─────────────────     ─────────
 <Space>yf         (in claude pane)     <Space>dv  side-by-side    <Space>gh stage hunk  ;g → c / C
 copy path#Lnn                          ]f/[f files, ]c/[c hunks   <Space>gr revert hunk P to push
 paste in prompt                        ;e diagnostics             or edit it yourself
```

1. **Point the agent at code.** Put the cursor on the line, `<Space>yf` → paste into the
   Claude prompt: _"In `src/api/user.ts#L42`, handle the null case."_ Precise locations =
   fewer wrong edits. Use `;r` / `;f` to find the spot first.
2. **Let it work.** Commit (or at least stage) your own work **before** a big agent task,
   so "what the agent changed" = the unstaged diff.
3. **Review everything** with `<Space>dv`:
   - `j/k` through the file list, `]c/[c` through hunks, `gc` to see more/less context.
   - Quick per-file check instead: open the file, `<Space>gd` overlay, `]c` to hop.
   - `;e` for any new diagnostics; `;h` to list every hunk across the repo.
4. **Accept or reject per hunk.** `<Space>gh` (or `-` / `<Space>hs` in CodeDiff) to stage the
   good parts, `<Space>gr` to throw away a bad hunk, or edit by hand. Anything confusing:
   `<Space>yf` it and ask the agent _why_.
5. **Commit** with `;g` → `c` (or `C` for commitizen). Small commits per agent task make
   it easy to undo: in lazygit's Commits panel, select one and `g` reset / `t` revert.

### Tips

- Staged = reviewed & approved; unstaged = still to review. This keeps you sane when the
  agent makes a second pass.
- `<Space>go` on a weird line shows the file as it was when that line was written — good
  for asking the agent "why did this change?" with real context.
- `<Space>dH` repo history to see what the agent committed if you let it commit itself.
- Ask Claude Code to run `git diff --stat` to summarize its changes before you open CodeDiff.

---

## File map

```
init.lua                  loads config/*, then plugins/
lua/config/globals.lua    leader = Space
lua/config/options.lua    editor options, ui2 messages/cmdline
lua/config/keymaps.lua    general keymaps
lua/plugins/init.lua      plugin load order (vim.pack)
lua/plugins/*.lua         one file per plugin, keymaps live next to the plugin
lua/utils/                keyMapper helper, lazygit glue, LSP-aware rename
../lazygit/config.yaml    lazygit: delta diffs, `e` opens in nvim, `C` = git cz
```

Adding a keymap: `require("utils.keyMapper").mapKey(lhs, rhs, mode?)` — mode defaults to `n`.
Forgot a key? `:map <Space>` / `:nmap ;` lists them, or `:Telescope keymaps`.
