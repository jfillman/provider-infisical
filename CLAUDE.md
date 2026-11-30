# provider-infisical

A Crossplane provider for Infisical, generated with Upjet from the native Terraform provider
(`Infisical/infisical`, version pinned as `TERRAFORM_PROVIDER_VERSION` in the Makefile). Airframe's SecretStore
and Apron's secrets setup use its managed resources (projects, environments, identities) to provision Infisical.

Hangar is an internal developer platform: a Crossplane control plane, Argo CD/GitOps delivery, a Backstage portal
(the Tower plugin plus the backstage app), the Glidepath CI/CD engine, Apron (installs it onto clusters), Airframe
(XRDs, compositions and the app chart) and Autopilot (bounded AI agent workloads).

## Layout

- `config/` Upjet configuration: `provider.go`, `external_name.go`, and one folder per resource under `config/namespaced/`.
- `apis/` generated Go types and CRD registration (`cluster/`, `namespaced/`); do not hand-edit generated files.
- `internal/` controllers, clients and version; `cmd/provider` the binary, `cmd/generator` the code generator.
- `package/` `crossplane.yaml` and the generated CRDs; `examples/` hand-written examples, `examples-generated/` generated.
- `build/` the Crossplane build submodule; `scripts/version_diff.py` backs `make schema-version-diff`.

## Build, test, lint

The build system is Crossplane's `build` git submodule (`.gitmodules`); clone with `--recurse-submodules` or run
`make submodules`. Commands from the Makefile and `.github/workflows/ci.yml` (every push to main and release-*, every pull
request):

- `make vendor vendor.check` then `make check-diff` (regenerates code and fails if the tree changes), `make -j2 test`
  (unit tests), `make -j2 build.all` (multi-arch package), `make local-deploy` (installs into a local control plane).
- Lint is golangci-lint (`.golangci.yml`, version in the workflow's `GOLANGCI_VERSION`); `make lint` also exists.
- Pull requests also run `make crddiff` and `make schema-version-diff` (breaking CRD and native-state schema changes).
- Code generation: `go run cmd/generator/main.go "$PWD"` (README); it fetches the native Terraform provider's schema,
  so Terraform stays below 1.6 (`TERRAFORM_VERSION`, enforced by the Makefile).

## Releases and versioning

No git tags exist yet. Every push to main runs `publish-provider-package.yml`, which builds the multi-arch xpkg and pushes
it to `ghcr.io/jfillman/provider-infisical`. `tag.yaml` is a manual workflow (version and message inputs) that calls the
crossplane-contrib reusable tag workflow.

## Rules

- Work from an approved spec (its status line says `approved` and gives the date). If your task does not trace to
  one, or the spec does not answer a question you need answered, stop and ask: open an issue in this repository
  labelled `needs-architect` with the question, what you checked and what you would do if you had to choose.
  Decisions that belong to the owner are labelled `needs-james`.
- One task, one pull request. Branch from `main`, never push to `main`, do not merge your own pull request. Follow
  CONTRIBUTING.md where there is one (none here; the Hangar default is `git commit -s`).
- No hardcoded cluster names or GitHub owners in code or config: they are configuration.
- Say what is true: done means demonstrated by the acceptance criteria. Name checks you skipped or that fail, and
  separate what you verified from what you assume.
- This repository is public: no account ids, bucket names, real identifiers or business reasoning in files, commit
  messages, pull request text or issues.

## Gotchas

- Changing the Terraform provider version changes generated code and may change native state schemas: regenerate, commit
  the result, and read what `schema-version-diff` reports.
- `check-diff` fails on any uncommitted generation result; run the generator before pushing.
- Sensitive fields (for example `tokenReviewerJwt`) must be secret selectors, not plain spec strings (see the
  Kubernetes-auth identity in `config/`).
- The repository is a template-derived personal package: it publishes to its own GHCR, not to the Upbound marketplace.
