# plugin-template

[![Latest Release](https://img.shields.io/github/v/release/SemRels/plugin-template?label=version&color=blue)](https://github.com/SemRels/plugin-template/releases/latest)
[![CI](https://github.com/SemRels/plugin-template/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/plugin-template/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/plugin-template)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/plugin-template/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/plugin-template)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/plugin-template)](https://api.reuse.software/info/github.com/SemRels/plugin-template)

Template repository for [semrel](https://semrel.io) plugins written in Go.
Every new plugin starts here.

The template is a small but complete plugin: a **files updater** that writes
the release version into a file (`VERSION` by default). It shows everything a
real plugin needs: serving the semrel gRPC plugin protocol with the
[semrel-api SDK](https://github.com/SemRels/semrel-api), reading the release
context and plugin settings, dry-run support, a machine-readable dry-run
summary, unit tests of the logic and end-to-end tests of the built binary.

## Protocol

semrel talks to plugins **only via gRPC**
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
[hashicorp/go-plugin](https://github.com/hashicorp/go-plugin)). Plugins built
from this template require a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)).

1. semrel starts the plugin binary with the magic cookie
   `SEMREL_PLUGIN=semrel-v1` in its environment.
2. The plugin (`sdk.Serve`) starts a gRPC server and writes the go-plugin
   handshake line to stdout.
3. semrel attaches, calls `MetadataPlugin.GetInfo` and then the RPC of the
   plugin's category with the full `ReleaseContext`, e.g.
   `FilesUpdaterPlugin.UpdateFiles` in the `pre-tag` phase.
4. semrel shuts the plugin down.

The legacy protocol (release context in `SEMREL_*` environment variables,
output on stdout, result as exit code) is gone. Run by hand, a plugin only
answers `--version` and `--info`; anything else prints a hint and exits 2:

```console
$ ./bin/plugin --version
plugin-template v0.3.0
$ ./bin/plugin
plugin-template is a semrel plugin and speaks the gRPC plugin protocol (ADR-001). Run it through semrel, e.g. 'semrel plugin call <path>'.
$ echo $?
2
```

## What the example plugin does

| Release context / setting | Effect |
| --- | --- |
| `version` (release context) | Written to the file, without a leading `v`. Required. |
| `dry_run` (release context) | Preview only: reports the planned change and a summary, writes nothing. |
| `file` (`args:`) / `SEMREL_PLUGIN_FILE` (env) | Path of the version file, relative to the repository. Default `VERSION`. |

The response of `UpdateFiles` carries:

| Field | Content |
| --- | --- |
| `report.output` | Human-readable result, e.g. `updated VERSION: "1.0.0" -> "1.2.3"`. semrel prints it. |
| `report.summary_json` | Dry-run only: `{"file":"VERSION","previous":"1.0.0","next":"1.2.3","changed":true,"dry_run":true}`. |
| `updated_files` | The file, if it was changed, so semrel can commit it. |
| `error_message` | Set on failure, e.g. `plugin-template: a release version is required`. |

## Writing a plugin: the contract

**Inputs.** The server calls `sdk.Getenv(req.GetCtx())` and passes the
returned `getenv` to the plugin logic, which can then use familiar env-style
keys:

| Key | Source |
| --- | --- |
| `SEMREL_VERSION`, `SEMREL_TAG_NAME`, `SEMREL_CHANGELOG`, `SEMREL_DRY_RUN`, ... | Only the release context of the request; never the process environment. |
| `SEMREL_PLUGIN_<KEY>` | The plugin settings: `args:` in `.semrel.yaml` first, then the environment variable `SEMREL_PLUGIN_<KEY>` (e.g. a CI secret). |
| anything else (`GITHUB_TOKEN`, CI variables, ...) | The process environment. |

Always use `sdk.Getenv`; do not write your own fallback logic.

**Outputs.**

- Put human-readable output into `ExecutionReport.output` and, in dry-run, an
  optional JSON object into `ExecutionReport.summary_json`.
- Report failures in the response's `error_message`; return a gRPC error only
  for RPCs whose response has no such field (e.g. `HooksPlugin.OnSuccess`).
- Fill the category fields (`updated_files`, `notes`, `published`,
  `release_url`, `bump`, ...).
- Write diagnostics to **stderr**; semrel shows them to the user. **Never write
  to stdout**: in gRPC mode it carries the go-plugin handshake.

**Dry-run.** When the release context has `dry_run` set (and you declare
`SupportsDryRun: true`), have no side effects: no writes, no network calls
that change anything. Report what would happen instead, and work even if
credentials are missing.

## Repository layout

```text
cmd/plugin/main.go         Plugin metadata, main (sdk.Serve) and run (settings -> logic)
cmd/plugin/server.go       gRPC server of the plugin's category (FilesUpdaterPlugin)
cmd/plugin/*_test.go       Unit tests of run and gRPC tests of the built binary (sdktest)
internal/plugin/           Plugin logic: plain Go, no protocol or os.Getenv dependencies
schema/v1.json             JSON schema of the plugin settings
.github/workflows/         CI, release, security, template-sync and semrel self-release automation
.semrel.yaml               semrel dogfooding configuration for this repository
```

## Use this template for a new plugin

1. Create a repository from this template, named `<category>-<name>`, e.g.
   `hook-mastodon` or `updater-gradle`.
2. Rename the Go module in `go.mod` (and the imports) to
   `github.com/SemRels/<your-plugin>` and set `pluginName` in
   `cmd/plugin/main.go`.
3. Pick the category of your plugin and replace `updaterServer` in
   `cmd/plugin/server.go` with the matching server. Embed its
   `semrelv1.Unimplemented...Server` and set the matching field in
   `sdk.Plugin`:

   | Repository prefix | Phase | `sdk.Plugin` field | Server / RPCs |
   | --- | --- | --- | --- |
   | `condition-` | `condition` | `Condition` | `CIConditionPlugin.VerifyConditions` |
   | `analyzer-` | `analyzer` | `Analyzer` | `CommitAnalyzerPlugin.AnalyzeCommits` |
   | `generator-` | `generator` | `Generator` | `ChangelogGeneratorPlugin.GenerateNotes` |
   | `updater-` | `pre-tag` | `Updater` | `FilesUpdaterPlugin.UpdateFiles` |
   | `provider-` | `release` | `Provider` | `ProviderPlugin.CreateRelease` (+ `UpsertPullRequest`/`ClosePullRequest` for release PRs) |
   | `publisher-`, `packager-` | `release` | `Publisher` | `PublisherPlugin.Publish` |
   | `hook-` | `release` | `Hooks` | `HooksPlugin.OnSuccess`, `OnFail` |

   The service definitions are in
   [`semantic_release.proto`](https://github.com/SemRels/semrel-api/blob/main/api/proto/v1/semantic_release.proto).
4. Replace `internal/plugin/` with your logic and adapt `run` in
   `cmd/plugin/main.go` to map your settings (`SEMREL_PLUGIN_*`) and the
   release context to it.
5. Adapt the tests, `schema/v1.json` and this README: document every setting
   with its `args:` key and its `SEMREL_PLUGIN_*` environment variable.
6. Adapt `.semrel.yaml` to the release process of your plugin repository.

## Build

```bash
go build ./...                                            # compile everything
task build                                                # bin/plugin for this platform
VERSION=v1.2.3 task build                                 # embed a version
go build -ldflags "-X main.version=v1.2.3" -o bin/plugin ./cmd/plugin
docker build --build-arg VERSION=v1.2.3 -t plugin-template .
```

The version is set via `-ldflags "-X main.version=..."`. `task` uses
`$VERSION` or, if unset, `git describe --tags`; a plain `go build` reports
`dev`.

## Test

```bash
go test ./...      # or: task test
task lint          # golangci-lint
```

`internal/plugin` and `run` have plain unit tests. `cmd/plugin/server_test.go`
tests the built binary end to end with
[`sdktest`](https://github.com/SemRels/semrel-api/tree/main/sdk/sdktest), the
same way the semrel core runs it:

```go
bin := sdktest.Build(t, ".")      // go build the plugin into a temp dir
sdktest.RunWithoutCookie(t, bin)  // asserts the hint on stderr and exit code 2

p := sdktest.StartGRPC(t, bin, nil) // start with the magic cookie and attach via gRPC
info, err := p.Metadata().GetInfo(ctx, &semrelv1.GetInfoRequest{})
resp, err := p.Updater().UpdateFiles(ctx, &semrelv1.UpdateFilesRequest{Ctx: &semrelv1.ReleaseContext{
	Version: "1.2.3",
	DryRun:  true,
	Config:  map[string]string{"file": file}, // what `args:` in .semrel.yaml become
}})
```

The third argument of `StartGRPC` adds process environment variables, e.g.
`SEMREL_PLUGIN_*` settings or tokens. Test network plugins against an
`httptest` server, never against real services.

## Run it with semrel

`semrel plugin call` starts a plugin through the semrel host and calls the RPC
of a phase, exactly like a release does. Use it for manual testing:

```bash
task build
semrel plugin call ./bin/plugin --phase pre-tag --version 1.2.3 --dry-run --arg file=VERSION
semrel plugin call ./bin/plugin --phase pre-tag --version 1.2.3 --arg file=VERSION
semrel plugin call ./bin/plugin --phase pre-tag --version 1.2.3 --dry-run --json   # full response
```

It prints `report.output` (with `--json` the whole response) and exits
non-zero if the plugin fails. Plugin settings can also come from the
environment: `SEMREL_PLUGIN_FILE=VERSION semrel plugin call ./bin/plugin ...`.

## Configure it in `.semrel.yaml`

```yaml
plugins:
  - uses: "@semrel/<your-plugin>"
    phase: pre-tag
    args:
      file: "VERSION"
```

## Plugins in other languages

Plugins do not have to be written in Go: any language with gRPC support works.
The requirements (magic cookie, handshake line, health service, controller
shutdown, stdio) are listed in
[semrel-api: Plugins in other languages](https://github.com/SemRels/semrel-api#plugins-in-other-languages),
together with a Python example.

## License

Apache-2.0
