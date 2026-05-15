# Architecture and Design

KVM-Forge is built with a focus on modularity, security, and predictability. This page details the core architectural concepts of the framework.

## Manifest-Driven Architecture

Instead of hardcoding menus or supported versions directly into bash scripts, KVM-Forge uses a centralized `config/manifest.yaml` file as the single source of truth.

- **Dynamic Menus**: The TUI reads the manifest to generate its selection menus.
- **Validation**: The CLI references the manifest to validate user input (e.g., ensuring a profile is actually supported on the requested distro before executing).
- **Defaults**: Default OS versions and profiles are defined in the manifest.

## Cloud-Init Integration

Provisioning is handled almost entirely via `cloud-init`. KVM-Forge uses `genisoimage` (or `mkisofs`) to generate a `cidata` ISO containing `user-data`, `meta-data`, and `network-config`.

1. **`meta-data`**: Injects the dynamic thematic hostname and a unique `instance-id`.
2. **`network-config`**: Applies the dynamically discovered static IP.
3. **`user-data`**: Bootstraps the system:
   - Creates the default `forge` user.
   - Injects the SSH key selected during setup.
   - Applies security hardening configurations.
   - Includes profile-specific YAML logic (e.g., installing Docker).

## Security & Hardening

KVM-Forge ensures VMs are secure by default:
- **Root Login Disabled**: SSH as `root` is strictly prohibited.
- **Password Auth Disabled**: SSH is configured to only accept key-based authentication.
- **Bounded Loops**: Provisioning scripts use bounded `timeout` retries when waiting for ping or SSH connectivity to prevent infinite hangs.
- **Safe Evaluation**: CLI arguments are validated strictly, and `yaml` parsing via `yq` (specifically the Go version, not the Python wrapper) is contained safely.

## Educational Focus

KVM-Forge is designed to be an educational tool. By looking through the scripts (especially the `lib/` directory and `cloud-init/` configurations), students and contributors can learn about:
- **Bridging**: How Linux bridges connect virtual networks to physical interfaces.
- **Subnetting**: How network blocks are parsed and assigned.
- **Bash Best Practices**: Use of strict mode (`set -euo pipefail`), modular sourcing, and defensive coding.
