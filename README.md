# aws-dev-workspace

> **Archived.** The dev workspace now lives in
> [pfenerty/cloudlab-iac](https://github.com/pfenerty/cloudlab-iac) as
> `modules/workspace`, alongside the Teleport server it joins.

An ephemeral, isolated cloud development workspace in AWS, reached only through
a self-hosted [Teleport](https://goteleport.com/) cluster (see
[`talos-aws-terraform/modules/teleport`](https://github.com/pfenerty/talos-aws-terraform/tree/main/modules/teleport)).

Status: being built. The design is below; modules land incrementally.

## Design

* **A real VM, not a container.** Dev loops run Talos in privileged Docker
  (`talosctl cluster create docker`), which rules out Fargate and pods.
* **The instance is disposable.** A spot Graviton instance launches on demand,
  attaches a persistent data volume (`/home`, `/nix`), and terminates itself
  when idle. While it's down, only the volume is billed.
* **No inbound access.** The workspace has its own VPC, peered with nothing, and
  a security group with no ingress rules. The Teleport SSH service dials out to
  the proxy and joins with the IAM join method, so no secret goes in user-data.
  Host break-glass is SSM Session Manager.
* **Layered isolation.** IMDSv2 with hop limit 1, a minimal instance role, and
  Teleport RBAC with session recording. Coding agents on the box use their own
  restricted Machine ID (`tbot`) identity, never the developer's.
* **Scratch workspaces (planned).** Throwaway VMs with no persistent volume,
  for unattended or risky agent runs.

## Layout (planned)

| Path | What |
|------|------|
| `modules/workspace` | VPC, security group, launch template, IAM, data volume, snapshot policy |
| `image/` | Packer template for the workspace AMI (Docker, Flox, Teleport, Rex) |
| `teleport/` | Teleport join token, roles and bot, applied with `tctl` |
| `bin/devbox` | `up`, `down`, `status`, `ssh`, `snapshot` |
| `examples/default` | A working call with its own state |

## License

MIT
