# #55 - Proxmox - Cloudinit with Agent

[![Thumbnail](https://img.youtube.com/vi/7FmVhunsaJA/maxresdefault.jpg)](https://www.youtube.com/watch?v=7FmVhunsaJA)

## Commands
### Prepare Cloud Image
Run this on the Proxmox host's Shell to download, customize, resize, and import a cloud image into a VM.

```bash
# Download the cloud image
wget <cloud-image-link>

# Install guest customization tools
apt install -y libguestfs-tools

# Update cloud image to pre-install agent and clear machine id
virt-customize -a <file-amd64.img> --install qemu-guest-agent --run-command 'truncate -s 0 /etc/machine-id'

# Rename the cloud image
mv <file-amd64.img> <new-filename>.qcow2

# Resize the disk image
qemu-img resize <filename>.qcow2 <disk-size-in-GB>G

# Make Sure the VM is created as per the Video
# Attach image to VM
qm importdisk <vm-id> <filename>.qcow2 <storage>
```

## Resources
- [Ubuntu Cloud Image](https://cloud-images.ubuntu.com/)