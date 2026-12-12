# nilfield

[![CI](https://github.com/Orfeo42/nilfield/actions/workflows/ci.yml/badge.svg)](https://github.com/Orfeo42/nilfield/actions/workflows/ci.yml)

`nilfield` is a `go/analysis` analyzer that reports one thing: a nil pointer or a nil interface being dereferenced. Nothing else. A nil map, slice, channel or func value is a different hazard class and is out of scope even when the value is reached through a struct field, so `o.p.m["k"] = 1` and `o.p.fn()` report only `o.p`, the pointer actually dereferenced.

It is importable as `github.com/Orfeo42/nilfield/analyzer` and distributed as a standalone binary.

The module also carries two companion analyzers, `droppederr` and `slogfmt`, described under [Companion linters](#companion-linters). All three register as separate golangci-lint linters, under their own names, inside the one `custom-gcl` binary a consumer builds with `golangci-lint custom`.

## Install

```sh
go install github.com/Orfeo42/nilfield/cmd/nilfield@latest
```

Or download a prebuilt binary from a [GitHub release](https://github.com/Orfeo42/nilfield/releases).

To run `nilfield` as a golangci-lint module plugin, build a `custom-gcl` binary with `golangci-lint custom` against a `.custom-gcl.yml` naming the golangci-lint version and this module — `module: github.com/Orfeo42/nilfield`, a `version:`, and `import: github.com/Orfeo42/nilfield/plugin` (required because the registering package is not the module root). The `.custom-gcl.yml` checked into this repository is a working example. The produced `custom-gcl` binary is what lints; a stock `golangci-lint` fails with `plugin "nilfield" not found`. See [`GOLANGCI-PLUGIN.md`](GOLANGCI-PLUGIN.md) for the plugin contract and configuration.

## Run

```sh
nilfield ./...
nilfield -exclude-paths=internal/dao/,internal/mocks/ ./...
```

Or through `go vet`:

```sh
go vet -vettool=$(which nilfield) ./...
```

Every finding is reported and the intended gate is zero findings; there is no baseline file.

| flag | meaning |
| --- | --- |
| `-exclude-paths` | Comma-separated path fragments. A file whose slash-normalized path contains one of them is never reported; `_test.go` files are always skipped. |

There is no other flag. Nothing in the analyzer is keyed on a package path or a function name: every cross-function property it needs is derived from the callee's own body and carried as an analysis fact, so it works across packages with no annotations and no configuration beyond the exclude list.

## What is reported

Three diagnostic forms, all about a dereference: `<path> may be nil here`, `<path> is nil here`, `<path> holds a nil pointer here`.

The sites:

- selecting a field or calling a method through a nil pointer or interface
- a promoted field reached through a nil embedded pointer
- explicit `*p` and `(*pp).next`, where the dereferenced path is a struct field or an already-starred path
- a bare local whose nil origin is visible in the same function: declared with no initializer, assigned nil, copied from such a local, a nil pointer stored into an interface, an element of a map or slice of pointer type, a type assertion result, or a call result a fact marks nil-able
- a method call on a nil receiver whose body dereferences it
- `err.Error()` on an unchecked error value

Bare parameters and locals with no visible nil origin are deliberately not reported, dereferenced with `*p` as much as selected through: `*d = Date{}` in a pointer-receiver method and `newPay := *pay` are the shape of ordinary code, not of a missing guard.

## What counts as a proof

A path is proven non-nil by any of:

- `x != nil` in any boolean form, including `&&`/`||` chains and behind `!`
- an early return or panic in the opposite branch
- assignment of an address or `new(...)`
- fields set in a composite literal
- a call to an assert helper
- a call to a nil-predicate helper, on the branch where it is false: `if !g.IsNil(err) { ... }`
- a checked call to a validator method
- `switch { case x == nil: return }` and `switch x { case nil: return }`, including the code after an exiting clause and later clauses
- every construction in the package wiring the field: a pointer or interface field that only this package can write - any field of an unexported type, an unexported field of an exported one - and that no construction in the package's non-test files leaves visibly nil, is not reported at its uses. Visibly nil means the literal `nil`, a map or slice element, a type assertion result, a call a `may return nil result` fact marks nil-able, or a local carrying one of those. A dependency handed to the constructor as a parameter, copied off another struct, or returned by an interface method is not visibly nil, the same way a bare parameter with no visible nil origin is not reported at its own uses

A write to a path inside a loop body, a non-exiting `if` branch, or a switch or select clause drops the proof after that statement, since the loop or clause may not run at all. A closure started with `go` does not inherit field-path proofs, since the guard held when the goroutine was created rather than when it runs.

## Facts

Everything the analyzer knows about another function is derived from that function's own body and carried as an `analysis.Fact`, so it works across packages with no annotations and no configuration. Nothing is keyed on a package path or a function name; builtins are resolved through `types.Universe`.

| fact | meaning |
| --- | --- |
| `validates <fields>` | a method returning a single unnamed error whose body rejects a nil receiver field before any path that can return a nil error |
| `asserts argument N` | a function that panics unless its Nth boolean argument holds, recognised from its own body, including delegation to another assert helper |
| `never returns` | the function's body always ends in a panic, or in a call to another never-returning function |
| `nil-safe receiver` | a pointer-receiver method that never dereferences its own receiver unguarded |
| `may return nil result N` | used to report the caller dereferencing that result; the producing function itself is not reported |
| `reports nil argument N` | a bool-returning function that answers true whenever its Nth argument is nil, recognised from a leading `if p == nil { return true }` guard or from delegation to another such function; the caller's false branch has that argument proven |

## Scope

`nilfield` covers one hazard class: a nil pointer or a nil interface reaching a dereference. It does not report:

- a nil map, slice, channel or func value: writing to a nil map, indexing a nil slice, sending on or closing a nil channel, or calling a nil func value all panic or block, but none of them is a pointer or interface dereference
- a struct constructed with a pointer or interface field left nil: that is a finding about the constructor, not about a dereference
- a checked error that is discarded, or a declared function compared against `nil`: neither is a question about a nil value reaching a dereference

## Corpus and coverage

`analyzer/testdata/src/nilcases` is a corpus of the ways a nil value reaches a fault in Go, deliberately wider than this analyzer's scope. It holds 45 in-scope hazard cases across 47 sites, all covered; 13 cases marked out of scope; and 16 safe cases that must stay silent. `TestCorpus` turns every marker into a subtest.

The suite is green: `go test ./...` passes, and the coverage subtest logs:

```
nilfield fully covers 45 of 45 hazard cases (47 of 47 hazard sites)
out of scope: 7 not-a-dereference, 4 construction-site, 2 not-nil-analysis
```

An out-of-scope case fails its own subtest if the analyzer reports anything inside it, which makes the scope boundary a build gate rather than a promise.

## Companion linters

Two further analyzers live in this module. They are unrelated to nil analysis and each other; they share the module only because a single Go module can register several golangci-lint plugins, and one `custom-gcl` binary is cheaper for consumers than several.

Neither ships a standalone binary: they are reached through golangci-lint. Both read syntax only, so they declare `LoadModeSyntax` and cost no type-checking.

```yaml
linters:
  enable:
    - droppederr
    - nilfield
    - slogfmt
  settings:
    custom:
      droppederr:
        type: module
        description: reports error-handling sites where the root cause never reaches the logs
        settings:
          exclude-paths: internal/dao/,_mock.go,_test.go
          sql-utility-paths: src/utility/sql_utility/
      slogfmt:
        type: module
        description: reports slog calls whose key-value pairs share a line, and splits them under --fix
```

### droppederr

Reports error-handling sites where the root cause never reaches the logs, in two classes:

- `DROPPED` — an `if err != nil { ... }` block whose body never references `err`, so the cause is discarded before any boundary can log it.
- `SQLCLASS` — an error branch guarding a database call that raises through anything other than the project's query-error wrapper, collapsing duplicate key, foreign key violation, deadlock and data errors into one opaque class. A guard that branches on one of the wrapper's `Is*` predicates counts as classifying. Database calls nested inside a function literal are ignored, since their error is already propagated out through the closure's own return.

The vocabulary it matches on is a project's own, so the package selectors are settings rather than constants:

| setting | default | meaning |
| --- | --- | --- |
| `exclude-paths` | — | Comma-separated path fragments; a file whose slash-normalized path contains one is never reported. |
| `sql-utility-paths` | — | Comma-separated path fragments; a file matching one is exempt from `SQLCLASS` only, so the wrapper's own package does not report itself. |
| `sql-utility-package` | `sql_utility` | Package selector whose `WrapQueryError`/`Classify`/`Is*` predicates count as classifying. |
| `domain-package` | `domain` | Package selector for the `Error`/`WrapError` wrappers and the `Err*` sentinels. |
| `dao-package` | `dao` | Package selector whose calls count as database calls. |
| `assert-package` | `utility` | Package selector for `AssertError`/`AssertErrorWithCode`. |

### slogfmt

Reports `slog` calls whose key-value arguments share a line, and attaches a suggested fix putting one pair per line — which `golangci-lint run --fix` applies, since golangci-lint carries `SuggestedFixes` through from any analyzer, plugins included. It satisfies sloglint's `args-on-sep-lines` rule while also fixing it; enabling both reports every call twice.

```go
slog.ErrorContext(ctx, "msg", "k1", v1, "k2", v2)
```

becomes

```go
slog.ErrorContext(ctx, "msg",
	"k1", v1,
	"k2", v2,
)
```

A call whose arguments already sit one per line is left alone whatever they are: attribute-style arguments (`slog.String(...)` and friends) are single values, not key-value pairs, and pairing them two to a line would be wrong. A call already in the form above is silent too — its fix would be a no-op, and reporting it would leave a finding that `--fix` could never clear.

Only package-level `slog.Xxx` calls are in scope; a call on a `*slog.Logger` value is not rewritten.

| setting | default | meaning |
| --- | --- | --- |
| `exclude-paths` | — | Comma-separated path fragments; a file whose slash-normalized path contains one is never reported. |

## Documents

- [`REQUIREMENTS.md`](REQUIREMENTS.md), the scope and design record: what the analyzer reports, the mechanism behind each capability, and what was deliberately excluded and why.
- [`GOLANGCI-PLUGIN.md`](GOLANGCI-PLUGIN.md), an evaluation of shipping this as a golangci-lint module plugin: what the contract requires, what it costs consumers, and the recommendation.

## License

The analyzer source in this repository is MIT-licensed, see [`LICENSE`](LICENSE). Nothing GPL-licensed is distributed from here: a `custom-gcl` binary built by a consumer with `golangci-lint custom` statically links this MIT-licensed code with golangci-lint (GPL-3.0), and `NOTICE.md` explains what that means for redistributing such a binary, see [`NOTICE.md`](NOTICE.md).

## Development

```sh
go test ./...
```

Tagging `v*` builds linux, darwin and windows binaries for amd64 and arm64 via GoReleaser. CI runs gofmt, `go vet`, `go build`, `go test -race` and golangci-lint on every push and pull request; `.golangci.yml` lints this repo's own Go source.
