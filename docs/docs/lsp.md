---
description: "The a816 language server: diagnostics, go-to-definition, hover, completion, references and formatting for 65c816 assembly."
---

# Language Server

`a816-lsp-server` implements the Language Server Protocol over stdio.
It speaks to any LSP-capable editor (VS Code, Neovim, Helix, Emacs).

## Features

- **Diagnostics** on open / save / change. Parser errors plus
  `a816 fluff` lint hits (DOC*, E501, N80*, OP001, S00*, ST00*, UP001) reported with rule
  codes and `source = "a816 fluff"`.
- **Goto-definition** for labels, symbols, macros, struct fields, and
  `.import` / `.include` targets. A struct member lands on its field's
  line however it is reached: `Type.field`, a `.reserve NAME as T`'s
  `NAME.field`, a typed bind's `view.field`, `(expr as T).field`,
  nested `Outer.head.field`, or a field named in `.istruct` / `.patch`.
- **Find references** across the workspace.
- **Rename** with prepare-rename validation.
- **Hover** on labels, symbols, macros, struct fields, `.import` /
  `.include` tokens (shows the target module's leading docstring).
- **Completions** for opcodes, keywords, registers, labels, scopes,
  macros, and imported symbols.
- **Signature help** while typing macro invocations.
- **Document symbols** + **workspace symbol** search.
- **Semantic tokens** (full document).
- **Document / range formatting**: runs the same fluff formatter.
- **Code actions**: every fluff rule that ships a fix surfaces in the
  editor's lightbulb / quick-fix menu. Safe fixes are marked preferred
  so editors default to them; unsafe fixes carry an `(unsafe)` suffix
  in the title. See [Fluff autofix](fluff.md#autofix-a816-fix) for
  the rule list and applicability rules.
- **Workspace-aware module resolution** via `a816.toml`.

## Project configuration

Drop an `a816.toml` at the project root:

```toml
entrypoint    = "src/main.s"
include-paths = ["src/include"]
module-paths  = ["src/modules"]
```

- `entrypoint`: the root file the server indexes from.
- `include-paths`: directories searched by `.include`.
- `module-paths`: directories searched by `.import`.

Fluff (`a816 check` / `a816 format`) and `a816 build` read the same
config. See [Fluff (lint + format)](fluff.md#a816toml-discovery) and
[Project configuration](index.md#project-configuration-a816toml). The
server finds it by walking up from the workspace root; an invalid file
is logged and ignored.

Without `a816.toml` the server falls back to same-directory lookup.

### Auto-discovering the entrypoint

Drop a one-line pragma at the top of the entrypoint source instead of
declaring it in `a816.toml`: the server picks the first matching file
in the workspace:

```ca65
;! a816-lsp entrypoint
"""Top-level module for the patch."""
*= 0x008000
    jsr.l init
```

Useful for monorepos with several patches; each patch's main file
self-identifies and the server compiles whichever one owns the
currently open document.

## Editor configuration

For concrete snippets covering Neovim, VS Code, Helix, Emacs, and the
JetBrains plugin, see [Editor setup](editor-setup.md).

## Running standalone

```
$ a816-lsp-server
```

Reads LSP messages from stdin, writes to stdout. Use `--verbose` for log
output on stderr.
