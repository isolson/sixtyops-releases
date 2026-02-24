# Tachyon Manager Appliance

Pre-built virtual machine images for the Tachyon Manager firmware update system.

## Quick Start (Proxmox)

SSH into your Proxmox host and run:

```bash
# Download the latest QCOW2 image
wget -O /tmp/tachyon.qcow2 \
  https://github.com/isolson/tachyon-manager-releases/releases/download/appliance-latest/tachyon-appliance-a1.0-appv1.2.0.qcow2

# Create the VM (adjust VM ID, storage, and bridge as needed)
qm create 100 \
  --name tachyon-manager \
  --memory 2048 \
  --cores 2 \
  --net0 virtio,bridge=vmbr0 \
  --ostype l26 \
  --scsihw virtio-scsi-single

# Import the disk
qm importdisk 100 /tmp/tachyon.qcow2 local-lvm

# Attach the disk and set boot order
qm set 100 --scsi0 local-lvm:vm-100-disk-0
qm set 100 --boot order=scsi0

# Start the VM
qm start 100
```

The VM will boot and obtain an IP via DHCP. Access the web UI at `http://<vm-ip>:8000`.

## VMware / VirtualBox

Download the `.ova` file from the [latest release](https://github.com/isolson/tachyon-manager-releases/releases/tag/appliance-latest) and import it:

- **VMware ESXi/vSphere:** Deploy OVF Template → select the OVA file
- **VirtualBox:** File → Import Appliance → select the OVA file

## VM Specifications

| Resource | Value |
|----------|-------|
| CPU | 2 vCPUs |
| Memory | 2 GB |
| Disk | 8 GB |
| OS | Alpine Linux 3.21 |
| Network | Bridged (DHCP by default) |

## After First Boot

- The console TUI appears on the VM display with network info and management options
- The web UI is available at `http://<ip>:8000`
- Static IP can be configured through the console TUI
- App updates are automatic — the appliance checks for new releases and pulls updated Docker images

## Security

- SSH is disabled by default
- Root account is locked
- Firewall allows only ports 80, 443, and 8443
- Root filesystem is read-only
- Recovery access available via console TUI with a time-based recovery key

## Downloads

See the [Releases](https://github.com/isolson/tachyon-manager-releases/releases) page for all available images.
