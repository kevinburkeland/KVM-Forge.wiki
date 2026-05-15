# Usage Guide

KVM-Forge can be driven via an interactive Terminal UI (TUI) or via a robust Command Line Interface (CLI) for scripting and automation.

## Interactive TUI

The easiest way to provision a VM is to use the TUI, which utilizes `gum` to provide a clean, step-by-step wizard.

```bash
bin/kvm-forge-tui
```

The TUI will prompt you for:
1. **Distribution**: Pick from Ubuntu, Debian, or AlmaLinux.
2. **Version**: Choose the specific release version.
3. **Profile**: Select the software stack to pre-install (e.g., docker, python).
4. **Resources**: Define vCPUs, Memory (MB), and Disk Size (GB).

At the end, it displays a summary of your choices and asks for confirmation before provisioning.

## CLI (Non-Interactive)

For automated deployments or quick one-liners, you can use the CLI directly.

```bash
bin/kvm-forge-cli --distro alma --profile docker --cpus 4 --memory 8192 --disk-size 50
```

**Available Flags:**
- `-d, --distro` : Distro to use (`ubuntu`, `debian`, or `alma`, default: `ubuntu`)
- `-v, --version` : Distro version (default based on manifest, e.g. `24.04` for ubuntu)
- `-p, --profile` : Software profile to use (`base`, `docker`, `python`, `ctf-server`)
- `-c, --cpus` : Number of vCPUs (default: 4)
- `-m, --memory` : Memory in MB (default: 8192)
- `-s, --disk-size`: Disk size in GB (default: 30)

## Dynamic Thematic Naming

You don't need to manually name your VMs. KVM-Forge assigns hostnames automatically from a curated list located at `cloud-init/common/names.txt`.

- A name is picked randomly.
- The system checks against active `virsh` domains to avoid collisions.
- The short name is appended with the base domain configured in your `forge.env` (e.g., `apollo.forge.example`).

## Dynamic Networking

When a VM is provisioned, KVM-Forge dynamically assigns it a static IP address.
1. It reads the subnet of your configured bridge interface.
2. Uses `nmap` to perform a quick ping sweep of the subnet.
3. Identifies a random available (unclaimed) IP address in your configured range based off CIDR notation.
4. Injects this IP into the cloud-init network configuration as a static assignment.

This ensures predictable IPs without needing a complex DHCP reservation system or IPAM tool.
