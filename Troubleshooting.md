# Troubleshooting

Encountering issues while provisioning VMs? Here are solutions to the most common problems.

## SSH Connection Timeouts

**Symptom**: The CLI or TUI stalls at "Waiting for SSH connection..." and eventually times out.

**Possible Causes & Solutions**:
1. **Bridge Missing or Unroutable**: Ensure your bridge interface (e.g., `virbr0`) is active.
   - *Fix*: Run `ip link show virbr0`. If it's down, try `sudo ip link set virbr0 up`.
   warning: only works with NetworkManager! for other network managers, use the appropriate commands.
   example using NetworkManager: create one with `sudo nmcli connection add type bridge con-name virbr0 ifname virbr0`. and
   conenct it to your physical interface taking note of the name of the interface in use from `ip link show`
   ```bash
   sudo nmcli connection add type bridge con-name virbr0 ifname virbr0
   sudo nmcli connection add type ethernet slave-type bridge con-name virbr0-slave-enp0s1 ifname enp0s1 master virbr0
   sudo nmcli connection up virbr0
   sudo nmcli connection up virbr0-slave-enp0s1
   ```
2. **Incorrect SSH Keys**: The VM booted, but your host doesn't have the correct private key to match the public key injected by `cloud-init`.
   - *Fix*: Check your `config/forge.env` to ensure `FORGE_SSH_PUB_KEY` points to a valid public key on your host.
3. **Cloud-Init Failed**: A syntax error in a custom profile `.yaml` file might have caused cloud-init to crash before starting the SSH daemon.
   - *Fix*: Access the VM via the virt-manager console and check `/var/log/cloud-init-output.log` for errors.

## Bridge Network Issues

**Symptom**: Dynamic IP assignment fails to find a valid subnet, or VMs can't reach the internet.

**Possible Causes & Solutions**:
1. **No Active Subnet**: The selected bridge does not have an IP address assigned to it.
   - *Fix*: Re-run `setup.sh` and select a bridge that has a valid IP and subnet mask.
2. **Nmap Missing**: The provisioning script relies on `nmap` to discover available IPs.
   - *Fix*: Install `nmap` via your system's package manager (`sudo apt install nmap` or `sudo dnf install nmap`).

## OS Image Checksum Failures

**Symptom**: Downloading an OS image fails with "Checksum validation failed."

**Possible Causes & Solutions**:
1. **Incomplete Download**: A network interruption caused a partial file write.
   - *Fix*: The provisioning script should automatically redownload it. If it continually fails, manually delete the `.qcow2` or `.img` file from the project root and try again.
2. **Upstream Changes**: The cloud image provider may have updated the image without updating the published hash in the expected location.
   - *Fix*: Please open an issue on the KVM-Forge repository. In the meantime, you can temporarily bypass the check by overriding the hash in the respective `lib/distros/<distro>.sh` file.
3. **unlikely** - compromised mirror, or mitm attack, where SHA512 hash is different. the user should verify the download is legitimate. report this to the relevant cloud provider and the KVM-Forge repository if this is the case.