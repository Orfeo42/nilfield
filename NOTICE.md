# Notice

This repository distributes only MIT-licensed source, see `LICENSE`, plus the standalone `nilfield` binary (`go install github.com/Orfeo42/nilfield/cmd/nilfield`), which does not link golangci-lint.

golangci-lint is licensed under GPL-3.0. If you build a `custom-gcl` binary yourself with `golangci-lint custom` and the `.custom-gcl.yml` in this repository, the resulting binary statically links golangci-lint with the `nilfield` plugin, and the combined binary is a derivative work that may only be redistributed under GPL-3.0. Building one for your own use is unaffected.

Corresponding source, for anyone redistributing such a binary:

- this repository, `github.com/Orfeo42/nilfield`, for the plugin
- `github.com/golangci/golangci-lint`, for golangci-lint itself
