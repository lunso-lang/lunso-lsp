# lunso-lsp

Language Server Protocol (LSP) server for the Lunso programming language, written in Lunso (`>= 0.7.0`).

## Features

- `textDocument/publishDiagnostics` (with in-memory overlays for unsaved editor buffers)
- `textDocument/hover`
- `textDocument/definition`
- `textDocument/completion`
- `textDocument/documentSymbol`
- `textDocument/signatureHelp`

## Install

Download a prebuilt binary from [GitHub Releases](https://github.com/lunso-lang/lunso-lsp/releases) or build from source:

```sh
make
make test
sudo make install
```
