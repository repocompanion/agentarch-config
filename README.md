# Repo Companion AgentArch configuration

This repository is the AgentArch workspace configuration for Repo Companion:
the tree the AgentArch control plane loads, validates into an immutable
snapshot, and runs agent work against. The repository root **is** the factory
source tree. A run records the digest of the version published from it, so this
repository is the reviewable description of how Repo Companion implementation
work happens.

It is public on purpose: it contains no credentials and no machine-specific
values, and the same tree works on any installation.

## Layout

```text
.
├── catalog.yaml                          platform-owned: bundles and models
├── companion/                            workspace id is the folder name
│   ├── factory.yaml                      defaults, board mapping and run policy
│   ├── squad.yaml                        card columns, stages and limits
│   ├── members.yaml                      GitHub login to member attribution
│   ├── workflows/                        optional: specialist workflow definitions
│   ├── workflows/
│   │   └── security-review.yaml          advisory specialist workflow on Review
│   ├── agents/
│   │   ├── implementation.yaml           coding agent for the companion repo
│   │   ├── verifier.yaml                 independent verifier agent
│   │   └── security-reviewer.yaml        security-focused verify agent
│   └── skills/
│       └── verify-companion-change/
│           └── SKILL.md                  verification checklist
├── .github/workflows/validate.yml        runs the platform's loader in CI
├── CODEOWNERS                            who reviews which folder
└── README.md
```

The tree is strict: the loader rejects unknown keys, unresolved references and
any file a workspace folder is not allowed to hold, naming the file and the
field. Comments and ordering are free; they never change a version.

## What this tree controls

- **Workspace defaults.** `companion/factory.yaml` names the runtime bundle and
  model an agent inherits when it names none. A default is a fallback, not a
  constraint: an agent may choose anything the catalogue allows.
- **Run policy.** `companion/factory.yaml`'s `policy:` block bounds and gates
  every run in the workspace: a default timeout of 900 s with a 1200 s
  maximum, a default budget of $5.00 with a $20.00 maximum, and approval not
  required (`approval.required: false`, with the approval window remaining
  3600 s). A create request above the workspace maximum is refused, not
  clamped.
- **Board routing.** `companion/factory.yaml` maps the workspace to GitHub
  project 1 (`RepoCompanion`) in the `repocompanion` organization. The project
  credential stays in the platform-owned Secret and never appears here.
  `companion/squad.yaml` routes card columns: moving a card into `Todo` starts
  the `implementation` coding agent; success moves to `Verify` for an
  independent verifier run; a verified pass moves to `Review`, a human gate for
  `bolacha`; a failure moves to `Blocked` for bounded rework
  (`limits.max_attempts: 3`). A retry started in `Blocked` that succeeds returns
  to `Verify` rather than going straight to `Review`; another failure in
  `Blocked` leaves the card there. `In Progress` and `Done` record a stage
  without starting work. The mapping is pinned into a run at create, so editing
  a column affects the next run, not one already in flight.
- **Attribution.** `companion/members.yaml` maps the GitHub login `bolacha` to
  the stable member id `member-bolacha` for card, run, and ledger attribution.
- **Agents.** `companion/agents/*.yaml` describes one run: its name, runtime,
  model, selected skills, and instructions.
- **Specialist workflows.** An optional `companion/workflows/<name>.yaml` file
  defines a bounded read-only specialist workflow: one to four `kind: verify`
  agents from this workspace, required timeout and budget limits, output
  switches (`card_comment`, `pr_comment`, `gate_evidence`), and optional
  advisory `column` triggers validated against `companion/squad.yaml` or
  `on: pull_request` triggers (bounded actions, default opened/synchronize)
  that start cardless workflows from same-repository pull request deliveries. An
  advisory trigger starts when a card enters or parks at that column, runs its
  verify agents on the linked pull request head, stores a fail-closed result,
  optionally comments on the card and pull request, and adds the result to
  review-gate evidence. A `squad.yaml` stage with `action: workflow` and
  `workflow:` or `workflows:` runs one or more definitions as a blocking stage:
  the card waits for all results and routes on their joined result through a
  fenced card-workflow board move and summary comment. A specialist workflow
  itself never moves a card or approves a gate. This workspace declares
  `companion/workflows/security-review.yaml`: it runs the `security-reviewer`
  verify agent as an advisory column trigger when a card enters `Review`, and
  can also be started on request with `on: manual`.
- **Skill content.** `companion/skills/<name>/SKILL.md` is UTF-8 text published
  as an immutable ConfigMap and mounted read-only for the run. A skill named in
  an agent must resolve to either a bundle skill or a workspace skill, not both.
  The bounds are 256 KiB per skill and 768 KiB per workspace.
- **The catalogue names.** `catalog.yaml` declares the bundles and models the
  workspace may reference. It is in this repository so a change is reviewable,
  but it is platform-owned: review it as a platform change.

## What stays with the platform

This tree cannot change, and must never contain:

- **Credentials.** Model keys, the board app's key and MCP credentials live in
  Kubernetes Secrets, resolved by platform-owned naming. No secret is named
  here.
- **The pod contract.** The pod template, security context (non-root, read-only
  root, dropped capabilities), identity, injected environment, resource limits,
  the minted key and its budget and lifetime.
- **The mechanism.** The loader and validator, snapshot storage and retention,
  the run workflow and its approval gate, and the run API.
- **Platform ceilings.** `POLICY_MAX_TIMEOUT_SECONDS` (default 86400) and
  `POLICY_MAX_BUDGET_USD` (default $50). A workspace maximum above a ceiling
  fails publish, so a configuration pull request cannot grant itself an
  unbounded run.
- **The publish allow-list.** Merging a folder does not publish it. The
  platform's `control-plane.factory.workspaces` must name a workspace before its
  snapshot exists and a run can use it.

## Changing a workspace

1. Branch, edit the tree, and open a pull request against `main`. A change to
   `companion/agents/`, `companion/workflows/`, `companion/skills/`,
   `companion/factory.yaml`, `companion/squad.yaml`, or `companion/members.yaml`
   needs the workspace
   owner's review; a change to `catalog.yaml`, the workflow, or this README
   follows `CODEOWNERS` and needs the platform owner. Open changes as pull
   requests; do not push directly to `main`.
2. `.github/workflows/validate.yml` calls
   `agentarchdev/agentarch/.github/workflows/factory-validate.yml` pinned to
   platform commit `ad6073c405b9baf97ec43714207ebee2874b1a8d`, which runs the
   same `factoryctl validate` the platform runs at publish, from the
   digest-pinned v0.4.0 validator image named in the workflow. A
   tree that would not load fails the pull request with the file and the field
   named, so the bad definition never reaches the platform.
3. Merge. The platform's watcher republishes on its sync interval, so the next
   run uses the new version without a restart. A run already in flight keeps the
   version it started with.

## Catalogue images are pinned by digest

The `coding` bundle, the workspace default, imports
`ghcr.io/agentarchdev/agentarch/coding-harness@sha256:723f06fdb19c368c0b189ad89d6018adc390f5a2123235354fb0755cc7bbfaf1`.
That is the digest of the `0.6.0` multi-arch publish built from commit `091c582`
by the `runtime-image.yml` workflow_dispatch run `49941715888`. It keeps baked
AgentArch chart archives out of target repository commits.

The `verify` bundle imports
`ghcr.io/agentarchdev/agentarch/verify-runner@sha256:bf38fc2c139aada70aa981bf3c35989b6023f604b7e5b4ee06627f762f7cbefe`.
That is the digest of the `0.6.0` publish built from commit `091c582` by the
`runtime-image.yml` workflow_dispatch run `49941715888`. It reviews the full
pull-request base-to-head diff. Its configured checks for this repository are
`go test ./...`, `go vet ./...`, and `go build ./...`.

The `stub-shell` bundle imports
`busybox@sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662`.
That is the manifest-index digest of `busybox:1.36` on Docker Hub, resolved from
the registry API rather than copied from a tag.

A tag would let the image move under a fixed version, so the version would no
longer describe what actually ran. To update an image, resolve the new digest
the same way, replace exactly that line, explain the update in the pull
request, and update the validator image in the same change when the platform
catalogue's digest changes.

## Validate locally

CI runs the published v0.4.0 validator image over this tree: no checkout of
the platform and no Go toolchain. From the repository root:

```sh
docker run --rm --network none \
  -v "$PWD":/config:ro \
  ghcr.io/agentarchdev/agentarch/factoryctl@sha256:d8b02585544627ae97da4ecc94de275fce574e1e398b0d00eaf87a31128f4564 \
  validate --source=/config
```

The image digest is pinned so a review validates against the loader that will
publish the tree; update it in the same change as the workflow. The command
exits zero and prints the workspace and agent counts when the tree is valid. To
exercise the platform ceilings explicitly, add
`--policy-max-timeout-seconds 86400 --policy-max-budget-usd 50`; a workspace
maximum above either value is a finding.
