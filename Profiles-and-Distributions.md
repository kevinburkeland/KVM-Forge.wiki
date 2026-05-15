# Profiles and Distributions

KVM-Forge is highly modular, allowing you to deploy various software stacks across multiple supported Linux distributions.

## Supported Distributions

Distribution-specific logic (like image downloading, checksum validation, and specific cloud-init quirks) is compartmentalized in the `lib/distros/` directory.

- **Ubuntu**: Uses the standard `ubuntu-server-cloudimg-amd64.img`. Known for excellent cloud-init support.
- **Debian**: Uses generic cloud images. KVM-Forge includes logic to map Debian versions to codenames for accurate repository setup.
- **AlmaLinux**: A robust RHEL clone. KVM-Forge automatically handles specific RHEL network interface naming conventions and uses `sha256sum` for its images.

*The default distribution, if unspecified, is Ubuntu.*

## Software Profiles

Profiles are predefined `cloud-init` snippets found in `cloud-init/profiles/<distro>/`. When a profile is selected, its YAML instructions are appended to the base configuration.

### `base`
The foundational profile. It applies security hardening, creates the `forge` user, sets up SSH keys, and updates packages. No additional heavy software is installed.

### `docker`
Installs the Docker engine and the `docker-compose-plugin` package. It uses the official repositories for the installation where available.

### `python`
Sets up a Python development environment, typically installing Python 3, `pip`, `venv`, and essential build tools.

### `ctf-server` - **(Coming Soon)**
A specialized profile for security training and Capture The Flag environments. Unlike other profiles, this creates an intentionally weakened, isolated environment (e.g., bypassing domain joins and configuration management) suitable for vulnerability testing.

---

> [!TIP]
> **Customizing Profiles**: You can modify existing profiles or add new ones by creating a YAML snippet in the `cloud-init/profiles/` directory and adding a reference to it in the `config/manifest.yaml`.
