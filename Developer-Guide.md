# Developer Guide

Welcome to the KVM-Forge Developer Guide. Whether you are looking to add a new distribution, debug an issue, or extend the testing suite, this guide provides the necessary context.

## Directory Structure

- `bin/`: Contains the executable entrypoints (`kvm-forge-cli`, `kvm-forge-tui`).
- `lib/`: The core bash libraries and provisioning logic. 
  - `provision_vm.sh`: The main script that handles the VM provisioning lifecycle.
  - `common.sh`: General helper functions.
  - `distros/`: Modular scripts containing OS-specific functions (e.g., `ubuntu.sh`, `alma.sh`).
- `cloud-init/`: The templated configurations.
  - `common/`: Shared configs like naming lists and SSH keys.
  - `profiles/`: The modular software stacks (e.g., `docker`, `python`) separated by distro.
- `config/`: Configuration files like `manifest.yaml` and the user-generated `forge.env`.
- `tests/`: Unit tests written in `bats-core`.

## Adding a New Distribution or Profile

Thanks to the manifest-driven architecture, adding a new OS or profile is straightforward.

1. **Update `manifest.yaml`**: Add your new distro or profile to the YAML list. Ensure you define any default versions or supported profiles.
2. **Create the Shell Module**: If adding a new distribution, create `lib/distros/<distro>.sh`. It must implement `validate_distro_version()`, `download_distro_image()`, and `get_distro_cloud_image_url()`.
3. **Create the Cloud-Init Profiles**: Add the necessary `.yaml` snippets into `cloud-init/profiles/<distro>/<profile>.yaml`.

## Testing

KVM-Forge relies on `bats-core` to maintain reliability, especially regarding input validation and cloud-init retry behavior.

To run the testing suite:

```bash
# From the project root
./tests/run_tests.sh
```

When adding new CLI arguments, or complex bash logic, please write a corresponding `bats` test. You can mock network commands or external dependencies to ensure the tests run quickly and reliably on any machine.
