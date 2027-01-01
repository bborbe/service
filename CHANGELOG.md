# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/errors to v1.7.5, github.com/bborbe/http to v1.29.3, github.com/bborbe/run to v1.13.3, github.com/bborbe/sentry to v1.11.5, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v1.12.5

- chore: update github.com/bborbe/argument/v2 to v2.13.16, github.com/bborbe/errors to v1.7.3, github.com/bborbe/http to v1.29.1, github.com/bborbe/run to v1.13.2, github.com/bborbe/sentry to v1.11.3, github.com/getsentry/sentry-go to v0.50.1

## v1.12.4

- chore: update Go to 1.27.5 and github.com/bborbe/argument/v2 to v2.13.14, github.com/bborbe/errors to v1.7.2, github.com/bborbe/http to v1.29.0, github.com/bborbe/run to v1.13.1, github.com/bborbe/sentry to v1.11.2, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v1.12.3

- chore: update github.com/bborbe/argument/v2 to v2.13.13, github.com/bborbe/errors to v1.7.1, github.com/bborbe/http to v1.28.1, github.com/bborbe/run to v1.13.0, github.com/bborbe/sentry to v1.11.1

## v1.12.2

- chore: remove orphaned section comments left in `.trivyignore` by the stale-ignore sweep

## v1.12.1

- chore: remove 20 stale vulnerability ignores (withdrawn advisory, module absent from go.mod, or version outside the affected range)

## v1.12.0

- feat: add a `check-task-link` gate that fails a PR whose body carries no `Task: <task_identifier>` line, and install a pinned, checksum-verified Trivy release so `test` stops failing on the retired keyring helper

## v1.11.4

- chore: update Go to 1.27.4

## v1.11.3

- chore: update github.com/bborbe/argument/v2 to v2.13.10, github.com/bborbe/errors to v1.6.6, github.com/bborbe/http to v1.26.33, github.com/bborbe/run to v1.11.10, github.com/bborbe/sentry to v1.10.7, github.com/onsi/ginkgo/v2 to v2.34.0

## v1.11.2

- chore: update github.com/bborbe/argument/v2 to v2.13.8, github.com/bborbe/errors to v1.6.5, github.com/bborbe/http to v1.26.31, github.com/bborbe/run to v1.11.5, github.com/bborbe/sentry to v1.10.6

## v1.11.1

- chore: update Go to 1.27.3 and github.com/bborbe/argument/v2 to v2.13.6, github.com/bborbe/errors to v1.6.3, github.com/bborbe/http to v1.26.30, github.com/bborbe/run to v1.11.2, github.com/bborbe/sentry to v1.10.5, github.com/onsi/ginkgo/v2 to v2.33.1

## v1.11.0

- feat: default Sentry exclusion list drops errors a library has marked transient via a structural `Transient() bool` interface

## v1.10.16

- fix: bump `osv-scanner` to v2.6.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. Where `golang.org/x/net` is older than v0.60.0 it is raised to v0.60.0, clearing `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.
## v1.10.15

- chore: update Go to 1.27.2 and github.com/bborbe/argument/v2 to v2.13.3, github.com/bborbe/errors to v1.6.1, github.com/bborbe/http to v1.26.26, github.com/bborbe/run to v1.11.0, github.com/bborbe/sentry to v1.10.2, github.com/getsentry/sentry-go to v0.50.0, github.com/onsi/ginkgo/v2 to v2.33.0, github.com/onsi/gomega to v1.44.0, github.com/prometheus/client_golang to v1.25.0

## v1.10.14

- fix: guard sentry proxy on value not pointer — services without SENTRY_PROXY now send events direct instead of silently failing

## v1.10.13

- chore: update Go to 1.27.1

## v1.10.12

- chore: update github.com/bborbe/sentry to v1.10.1

## v1.10.11

- chore: update github.com/bborbe/argument/v2 to v2.13.2, github.com/bborbe/errors to v1.6.0, github.com/bborbe/run to v1.10.2, github.com/bborbe/sentry to v1.10.0, github.com/onsi/gomega to v1.43.0

## v1.10.10

- chore: update Go to 1.27.0 and github.com/bborbe/argument/v2 to v2.12.37, github.com/bborbe/errors to v1.5.21, github.com/bborbe/http to v1.26.25, github.com/bborbe/run to v1.9.37, github.com/bborbe/sentry to v1.9.27, github.com/getsentry/sentry-go to v0.49.0

## v1.10.9

- chore: Bump errcheck to v1.20.0 and golangci-lint to v2.13.1 for Go 1.27 support
- fix: Reorder `format` target in `Makefile` so `gofmt -w` runs last (after goimports-reviser and golines), normalizing golines' wrapping so the gofmt lint check passes on the Go 1.27 bump

## v1.10.8

- update Go to 1.26.6 and update dependencies

## v1.10.7

- chore: update Go to 1.26.5 and update dependencies

## v1.10.6

- Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852)

## v1.10.5

- Bump go toolchain to 1.26.5
- Update bborbe/argument, bborbe/errors, bborbe/http, bborbe/sentry
- Update transitive bborbe dependencies (collection, kv, log, math, parse, time, validation)

## v1.10.4

- Bump github.com/bborbe/run to v1.9.30

## v1.10.3

- Bump github.com/bborbe/argument/v2 to v2.12.29
- Bump github.com/bborbe/errors to v1.5.15
- Bump github.com/bborbe/run to v1.9.29
- Bump github.com/bborbe/sentry to v1.9.20

## v1.10.2

- Update github.com/bborbe/http to v1.26.13
- Update getsentry/sentry-go to v0.47.0
- Update onsi/ginkgo to v2.32.0 and onsi/gomega to v1.42.1
- Bump indirect dependencies (kv, log, math, time, x/net, x/sync, x/sys, x/text)

## v1.10.1

- update Go to 1.26.4
- bump bborbe/* and prometheus/* dependencies
- upgrade golang.org/x/* packages (net, sys, text, tools, mod)
- move errcheck/gosec config inline to .golangci.yml; drop standalone targets
- add .maintainer.yaml for autoRelease/autoApprove

## v1.10.0

- feat: `LOG_LEVEL` environment variable sets glog verbosity at runtime — equivalent to passing `-v=N` on the command line, but settable via K8s Config / docker `-e LOG_LEVEL=4` without rebuilding the image's `ENTRYPOINT -v=N` flag

## v1.9.12

- Update bborbe/argument/v2 to v2.12.22
- Update bborbe/http to v1.26.12
- Update indirect bborbe deps (collection, kv, log, math, time)
- Clean up go.mod indirect dependencies

## v1.9.11

- bump go 1.26.3
- bump bborbe/errors v1.5.13
- bump bborbe/run v1.9.24
- bump bborbe/sentry v1.9.17
- bump getsentry/sentry-go v0.46.2, otel v1.43.0

## v1.9.10

- chore: Migrate to tools.env + Makefile @version pattern; remove tools.go and obsolete replace block. go.mod direct deps reduced to library-only requires.

## v1.9.9

- update Go to 1.26.2
- bump bborbe/* and getsentry/sentry-go dependencies
- add vulnerability ignores for bbolt and aws-sdk CVEs
- improve vulncheck to filter known unresolvable findings
- remove -race flag from test target

## v1.9.8

- Update indirect dependencies (golangci-lint, moby/buildkit, containerd, docker, etc.)
- Remove obsolete exclude directives from go.mod
- Update replace directives (charmbracelet, ginkgolinter, opencontainers)

## v1.9.7

- fix: upgrade osv-scanner to v2.3.5 to fix containerd/Go 1.26 compile error in CI

## v1.9.6

- chore: verify project health — all tests pass, linting clean, precommit succeeds

## v1.9.5

- upgrade golangci-lint from v1 to v2
- standardize Makefile: add .PHONY declarations, multiline trivy, mocks mkdir
- update .golangci.yml to v2 format
- setup dark-factory config

## v1.9.4

- go mod update

## v1.9.3

- Update Go to 1.26.0

## v1.9.2

- Update Go to 1.25.7
- Update sentry-go to 0.42.0
- Update bborbe dependencies (argument, errors, http, sentry)
- Update test frameworks (ginkgo v2.28.1, gomega v1.39.1)
- Update CI workflow to Go 1.25.7

## v1.9.1

- Update Go to 1.25.5
- Update golang.org/x/crypto to v0.47.0
- Update dependencies

## v1.9.0

- update go and deps

## v1.8.3

- go mod update

## v1.8.2

- go mod update

## v1.8.1

- fix data race in service_run_test.go by adding mutex synchronization
- update dependencies (argument v2.8.0, collection v1.14.0, validation v1.3.3, bbolt v1.4.3)
- remove unused actgardner/gogen-avro dependency

## v1.8.0

- add comprehensive test coverage (0% → 32.4% with 37 passing tests)
- add tests for Run(), FilterErrors(), NewOptions(), and Service interface
- expand README documentation (31 → 309 lines) with installation, examples, and API docs
- add badges to README (Go Reference, CI, Go Report Card)
- enable race detection in test target
- update glog dependency to fix security vulnerability
- add golang.org/x/tools v0.38.0 exclude for counterfeiter compatibility
- update golang.org/x/tools from v0.38.0 to v0.37.0

## v1.7.1

- fix counterfeiter directive placement to exclude from GoDoc output

## v1.7.0

- add complete GoDoc documentation for all exported items
- add package-level documentation (doc.go)
- add Ginkgo CLI tool to tools.go for consistent test execution
- remove deprecated golang.org/x/lint/golint from tools.go
- fix error wrapping (errors.Wrapf → errors.Wrap when no formatting arguments)
- update copyright years to match git history (2024-2025 year ranges)
- update LICENSE file to 2024-2025 year range
- update CI workflow Go version from 1.25.2 to 1.25.3
- add license section to README.md
- fix example code linter issues (createHttpServer → createHTTPServer, simplify select statement)
- remove legacy // +build comment from tools.go

## v1.6.4

- update README with comprehensive description and features
- improve documentation with quick start guide

## v1.6.3

- add example service main
- go mod update
- add LICENSE

## v1.6.2

- fix MainCmd

## v1.6.1

- MainBasic -> MainCmd

## v1.6.0

- add MainBasic

## v1.5.0

- remove vendor
- go mod update

## v1.4.0

- remove set v=2
- go mod update

## v1.3.1

- go mod update

## v1.3.0

- refactor exclude sentry errors

## v1.2.2

- add original error to sentry exeception

## v1.2.1

- go mod update

## v1.2.0

- flush sentry before exit

## v1.1.1

- fix sentryProxy

## v1.1.0

- add sentryProxy argument

## v1.0.0

- Initial Version
