# MAD Language — VS Code Extension

Syntax highlighting for **MAD** (Multi-Agent Description Language), a declarative DSL for specifying, analyzing, and compiling multi-agent LLM systems.

## Features

- Syntax highlighting for all MAD constructs:
  - Declaration keywords: `agent`, `team`, `pipeline`, `system`, `type`, `memory`
  - Control flow: `stage`, `gate`, `loop`, `until`, `if`, `goto`
  - Built-in types: `String`, `Int`, `Bool`, `List`, `Map`, `Option`
  - Coordination protocols: `sequential`, `parallel`, `handoff`, `react`, `debate`, …
  - Lifecycle rules: `self_heal`, `evolve`, `watch`
- Auto-closing brackets and block comment support (`//`, `/* */`)
- Recognized file extension: `.mad`

## Quick Start

### Install from VSIX

```bash
code --install-extension mad-language-1.0.0.vsix
```

Or: **Extensions** sidebar → `···` menu → **Install from VSIX…**

### Build from source

```bash
npm install -g @vscode/vsce
vsce package --no-dependencies
code --install-extension mad-language-1.0.0.vsix
```

## Example

```mad
type Task { goal: String }

agent Coder {
  model: sonnet
  tools: [write, edit]
  input: Task    output: String
}

pipeline Fix {
  stage solve: Coder(input) -> String
}

system Demo {
  pipelines: [Fix]
}
```

## Recommended Themes

**One Dark Pro** and **GitHub Dark** give the best color contrast for MAD keywords.

## Related

- [MAD Paper (OOPSLA 2026)](https://oopsla26.hotcrp.com/) — language specification and formal semantics
- `.mad` reference implementation: lexer, type checker, and compiler backends for OpenCode and Claude Code

## License

MIT
