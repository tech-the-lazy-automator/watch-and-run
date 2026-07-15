# #51 - Proxmox - PBS with TrueNAS

[![Thumbnail](https://img.youtube.com/vi/PHN4Y1f_sm0/maxresdefault.jpg)](https://www.youtube.com/watch?v=PHN4Y1f_sm0)


## Commands
### Initial Setup
Run this the first time you're connecting TrueNAS storage to a fresh Proxmox Backup Server.
```bash
# Check available disks
lsblk

# Install Package
apt install nvme-cli -y

# Load the TCP kernel module
modprobe nvme-tcp

# Persist the module across reboots
echo "nvme-tcp" | tee /etc/modules-load.d/nvme-tcp.conf

# Discover available NVMe subsystems on TrueNAS
nvme discover -t tcp -a <truenas-ip> -s 4420

# Connect to the subsystem (use NQN from discovery output above)
nvme connect -t tcp -a <truenas-ip> -s 4420 -n <nqn-from-discovery>

# Verify the connection and find the new device name
lsblk

# Format the drive (replace nvme0n1 with your device name from lsblk)
mkfs.ext4 /dev/<nvme-disk-name>

# Create the mount folder
mkdir -p /mnt/nvme

# Mount the volume
mount /dev/<nvme-disk-name> /mnt/nvme

# Get the UUID of the drive
blkid /dev/<nvme-disk-name>

# Persist the mount across reboots
echo "UUID=<uuid-from-blkid>  /mnt/nvme  ext4  defaults,_netdev  0  0" | tee -a /etc/fstab

# Save the NVMe discovery config for reconnects
echo "-t tcp -a <truenas-ip> -s 4420" | tee /etc/nvme/discovery.conf

# Enable the NVMe reconnect service to run on boot
systemctl start nvmefc-boot-connections.service
systemctl enable nvmefc-boot-connections.service

# Verify the service is active
systemctl status nvmefc-boot-connections.service
```


### Reconnecting to Existing Setup

Run this when re-attaching an already-formatted NVMe volume (skips formatting to avoid wiping data).

```bash
# Check available disks
lsblk

# Install Package
apt install nvme-cli -y

# Load the TCP kernel module
modprobe nvme-tcp

# Persist the module across reboots
echo "nvme-tcp" | tee /etc/modules-load.d/nvme-tcp.conf

# Discover available NVMe subsystems on TrueNAS
nvme discover -t tcp -a <truenas-ip> -s 4420

# Connect to the subsystem (use NQN from discovery output above)
nvme connect -t tcp -a <truenas-ip> -s 4420 -n <nqn-from-discovery>

# Verify the connection and find the new device name
lsblk

# Create the mount folder
mkdir -p /mnt/nvme

# Mount the volume
mount /dev/<nvme-disk-name> /mnt/nvme

# Get the UUID of the drive
blkid /dev/<nvme-disk-name>

# Persist the mount across reboots
echo "UUID=<uuid-from-blkid>  /mnt/nvme  ext4  defaults,_netdev  0  0" | tee -a /etc/fstab

# Save the NVMe discovery config for reconnects
echo "-t tcp -a <truenas-ip> -s 4420" | tee /etc/nvme/discovery.conf

# Enable the NVMe reconnect service to run on boot
systemctl start nvmefc-boot-connections.service
systemctl enable nvmefc-boot-connections.service

# Verify the service is active
systemctl status nvmefc-boot-connections.service
```


## Resources
- [Proxmox Backup Server](https://www.proxmox.com/en/downloads/proxmox-backup-server)



