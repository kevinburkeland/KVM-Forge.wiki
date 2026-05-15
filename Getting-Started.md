# Getting Started

Welcome to KVM-Forge! This guide will walk you through the prerequisites and the initial setup process to get your environment ready for deploying virtual machines.

## Prerequisites

Before using KVM-Forge, ensure your host machine is a Linux environment with the following dependencies installed:

1. **KVM and Libvirt**: The core virtualization technologies.
   - Verify with: `kvm-ok` or `systemctl status libvirtd`
2. **`nmap`**: Used by the dynamic networking system to find available IPs.
3. **`gum`**: Required for the interactive Terminal UI. (The setup script will attempt to install this for you if it is missing).
4. **`yq` (Go Version)**: Required for parsing the `manifest.yaml`. 
   - **Important**: You must use the [Go version of yq](https://github.com/mikefarah/yq) (`mikefarah/yq`), *not* the Python wrapper for `jq` (`kislyuk/yq`).

## 1. Setup Your Environment

The first time you use KVM-Forge, you need to configure your local environment. We provide an interactive setup wizard to handle this securely.

Run the `setup.sh` script from the root of the KVM-Forge repository:

```bash
chmod +x setup.sh
./setup.sh
```

### What does `setup.sh` do?
- Discovers available bridge interfaces (e.g., `virbr0`) and lets you select the primary one.
- Validates the subnet routing for the selected bridge.
- Automatically detects and prompts you to confirm your local timezone.
- Asks for your preferred public SSH key to inject into new VMs.
- Generates a secure `config/forge.env` file containing your local preferences.

## 2. Provision Your First VM

Once `config/forge.env` is generated, you are ready to provision! 

You can launch the interactive Terminal UI (TUI) to be guided through the provisioning options:

```bash
bin/kvm-forge-tui
```

Select a distribution (e.g., Ubuntu), pick a profile (e.g., base), adjust resources, and deploy! 

For more advanced workflows and CLI usage, see the [Usage Guide](Usage-Guide).
