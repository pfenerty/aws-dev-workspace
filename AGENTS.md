# Agent instructions: aws-dev-workspace

A public OpenTofu repo for an ephemeral, isolated cloud dev workspace reached
through Teleport. README.md has the design. Read it before changing anything.

## Workspace

This repo is part of `~/code/infra`. See `~/code/infra/CLAUDE.md` for the
other repos and how changes propagate between them.

- **talos-aws-terraform** (`pfenerty/talos-aws-terraform`) owns
  `modules/teleport`, the Teleport server this workspace joins. Its
  `proxy_addr` and `cluster_name` outputs are this repo's inputs. Keep any
  Teleport version here (node agent, `tbot`) at or below the server's.

## Conventions

* Follow talos-aws-terraform's style: each module is self-contained with
  `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, and a README that
  explains why, with a generated `BEGIN_TF_DOCS` table.
* Nothing gets an inbound security group rule. Access goes through Teleport,
  and break-glass through SSM.
* Never put secrets in user-data, state outputs, or logs.
* Packer is not in the Flox env, because Nix builds it from source. Install
  it separately (e.g. Homebrew) to build the image.

## Quality gates

`flox activate` provides `tofu`, `awscli2` and `tsh`/`tctl`, plus `bd` from
`~/code/common`. Before pushing:

```sh
tofu fmt -recursive -check
tofu init -backend=false && tofu validate   # in each module and example
```

## Issue tracking

Beads (`bd`, prefix `devws`) syncs through Dolt over git (`refs/dolt/data`).
This repo is public, so its beads DB is too: don't use `bd remember`. Durable
knowledge goes in this file. Cross-repo epics live in the infra hub
(`~/code/infra/planning`, prefix `infraplan`). When an issue belongs to one,
note `Parent epic: infraplan-xyz`.

```bash
bd ready / bd show <id> / bd update <id> --claim / bd close <id>
```

Work on a branch and open a PR. Don't push to `main` after the initial commit.
