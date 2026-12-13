# Three assignments in OpenChoreo's metrics adapter

[Prometheus client_golang 1.25.0](https://github.com/prometheus/client_golang/releases/tag/v1.25.0) documented a new Infos result between Warnings and error. [OpenChoreo's upgrade](https://github.com/openchoreo/community-modules/pull/662) from 1.24.0 failed the adapter's unit-tests and docker-build checks. The [fix](https://github.com/openchoreo/community-modules/pull/683) added a blank identifier at all three calls. This replay measures the package build and original offline tests only. Some tests use a local HTTP server. There is no Docker image build for the adapter, live Prometheus or runtime impact measurement.

## What changed

[The demo](https://github.com/commitkin/demo-client-golang/pull/1) isolates [the original PR](https://github.com/prometheus/client_golang/pull/1963) from the other changes in the release. The producer trees omit .github. Git diff gives the same three files and patch in both repositories.

| Stage | Original client_golang | Demo | OpenChoreo | Demo consumer |
| --- | --- | --- | --- | --- |
| Command verification | v1.24.0 (48dd383f94cc) | 2742ba7b964f | 287429430b79 | 1a75250696ab |
| Parent | 436bf2e0fb60 | b245058ae056 | 5150b8a12e14 | cd7e1e297145 |
| Candidate and retry | ecdb8254ba61 | bf545132dc79 | 5150b8a12e14 | cd7e1e297145 |
| Local control | ecdb8254ba61 | bf545132dc79 | 5eb75c9baac2 | cd7e1e297145 plus [the patch](openchoreo.patch) |

The [consumer](https://github.com/commitkin/demo-openchoreo/tree/cd7e1e2971452bc1bc6b5325298de81c9d032c2f) is the [observability-metrics-prometheus directory](https://github.com/openchoreo/community-modules/tree/5150b8a12e1416532db9db760bfca967c7c21603/observability-metrics-prometheus) plus the repository license and generated workflow with a pinned Go image. The internal tree, including all tests, matches the upstream tree fd9766dc363c1aded3a53dd0f34e537717954269.

The initial [command verification](verification.log) used the pre-upgrade go.mod. For both snapshots, go mod download all supplied extra go.sum checksums needed for offline preparation. In the comparison we also explicitly required github.com/klauspost/compress v1.20.1, already selected by the pre-fix module. Both historical client commits otherwise select v1.19.1, absent from the prepared module cache. All 223 other modules match the pre-fix graph. The SHA-256 of [other-modules.jsonl](other-modules.jsonl) matches the runner fingerprint. Each row records the requested path and version, resolved path and version, module checksum and go.mod checksum.

## Reading the results

- [Production comparison](commitkin.log) records a passing parent and two fresh attempts on the proposed merge.
- [Passing control](candidate-with-fix.log) uses the same candidate ZIP and changes only internal/prometheus/client.go. The hashes for installed content, artifact and other dependencies match the candidate attempts.
- [Release comparison](releases.log) separately tests published modules in the same dependency graph. Changing just the requirement reproduces the failure. The patch restores the build with v1.25.0.

The command is `go test ./internal/prometheus`. Commitkin adds `-mod=readonly -count=1 -json`, counts passing leaf tests and checks compiler diagnostics separately. The selected version names the replaced requirement. The SHA-256 artifact identifies the actual Go module ZIP. The runner compares the extracted files with the ZIP and records a fingerprint of the remaining module versions and checksums.

## Reproduce the source comparison

From a fresh clone of this repository, with Go 1.27.5 on Linux amd64, prepare the dependencies once, then run the tests offline. The commands use exported directories for convenience. Commitkin packages Go module ZIPs instead.

```sh
git clone https://github.com/commitkin/demo-client-golang.git producer
mkdir prepared
git archive cd7e1e297145 | tar -xf - -C prepared
(cd prepared && go mod download all && go mod verify)
for stage in parent candidate retry control; do
  ref=bf545132dc79
  if [ "$stage" = parent ]; then ref=b245058ae056; fi
  mkdir "$stage-client"
  git -C producer archive "$ref" | tar -xf - -C "$stage-client"
  cp -R prepared "$stage"
  if [ "$stage" = control ]; then git apply --directory="$stage" evidence/openchoreo.patch; fi
  (
    cd "$stage"
    export GOPROXY=off GOSUMDB=off GOWORK=off GOTOOLCHAIN=local
    go mod edit -replace="github.com/prometheus/client_golang=../$stage-client"
    go test -mod=readonly -count=1 ./internal/prometheus
  )
done
```
