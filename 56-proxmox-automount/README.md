# #56 - Proxmox - Mount Network Share

[![Thumbnail](https://img.youtube.com/vi/gTDCRndsgNk/maxresdefault.jpg)](https://www.youtube.com/watch?v=gTDCRndsgNk)


## Commands used in this video
#### TrueNAS Shell
```bash
# dataset path
cd /mnt/<parent-dataset>/lxc

# Create sample txt files
touch nfs/nfs.txt smb/smb.txt

# Verify
ls nfs/ smb/
```
#### Ubuntu VM
Run below codes in terminal
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install packages
sudo apt install nfs-common cifs-utils -y

# Create directories for mount
cd /mnt
sudo mkdir nfs smb

# Modify below file to mount on boot
sudo nano /etc/fstab
```

Add network share details at the end of the file
```bash
# NFS entry
<truenas-ip>:<nfs-share-path>  /mnt/nfs  nfs  defaults,_netdev  0  0

# SMB entry
//<truenas-ip>/<smb-share-name>  /mnt/smb  cifs  credentials=/etc/smb.cred,uid=1000,gid=1000,_netdev  0  0
```

Again run below commands in terminal
```bash
# Create the SMB credentials file (add username=<user> and password=<password>)
sudo nano /etc/smb.cred

# Change file permission
sudo chmod 600 /etc/smb.cred

# Mount all fstab entries
sudo mount -a
sudo systemctl daemon-reload

# Verify network mount is working
ls -al nfs smb
```

## Mount using x-systemd.automount
To mount the shares only when accessed.

```bash
# Edit below file again
sudo nano /etc/fstab

# NFS entry (updated)
<truenas-ip>:<nfs-share-path>  /mnt/nfs  nfs  defaults,x-systemd.automount,_netdev  0  0

# SMB entry (updated)
//<truenas-ip>/<smb-share-name>  /mnt/smb  cifs  credentials=/etc/smb.cred,uid=1000,gid=1000,x-systemd.automount,_netdev  0  0
```

## Proxmox Host Setup
To mount the TrueNAS shares on the Proxmox host.

```bash
# Ensure below packages exists
apt install nfs-common cifs-utils -y

# Create the mount directories
cd /mnt
mkdir -p truenas/nfs truenas/smb

# Edit fstab file
nano /etc/fstab
```
Use below entries for respective network shares
```bash
# For NFS
<truenas-ip>:<nfs-share-path>  /mnt/truenas/nfs  nfs  defaults,x-systemd.automount,_netdev,nofail  0  0

# For SMB
//<truenas-ip>/<smb-share-name>  /mnt/truenas/smb  cifs  credentials=/etc/smb.cred,uid=1000,gid=1000,x-systemd.automount,_netdev,nofail  0  0
```
Run below commands in terminal
```bash
# Create credentials file (add username=<user> and password=<password>)
nano /etc/smb.cred

# Change file permission
chmod 600 /etc/smb.cred

# Mount all fstab entries
mount -a
systemctl daemon-reload

# Verify mount is working
cd /mnt/truenas
ls -al nfs/ smb/
```

## LXC Mount Points
To add the mounted shares to the LXC container, run the below commands in proxmox shell.

```bash
# Edit the container configuration
nano /etc/pve/lxc/<container-id>.conf

# Add these lines at the bottom of the file for mounting directories from Host to LXC
mp0: /mnt/truenas/nfs,mp=/mnt/truenas/nfs
mp1: /mnt/truenas/smb,mp=/mnt/truenas/smb

# Verify Mounts inside LXC Container
cd /mnt/truenas
ls -al nfs smb
```

## SMB Permission Fix
Use the new user ID for the SMB share.

```bash
# Edit fstab file
nano /etc/fstab

# Update uid and gid
//<truenas-ip>/<smb-share-name>  /mnt/truenas/smb  cifs  credentials=/etc/smb.cred,uid=101000,gid=101000,x-systemd.automount,_netdev,nofail  0  0

# Update credentials
nano /etc/smb.cred

# Unmount and remount the SMB share
cd /mnt/truenas
umount smb
mount -a
systemctl daemon-reload

# Verify ownership from Host and LXC
ls -al smb/