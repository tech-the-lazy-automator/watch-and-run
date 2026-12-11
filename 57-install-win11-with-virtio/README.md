# #57 - Proxmox - Install Win 11

[![Thumbnail](https://img.youtube.com/vi/SQm4UoYFQnU/maxresdefault.jpg)](https://www.youtube.com/watch?v=SQm4UoYFQnU)

## Commands
### Fix Missing Disk
If no disk is showing up, load the storage driver manually.

1. Click on **Load Driver** > **Browse**
2. Select the specific path: `virtio-drive > amd64 > win11`
3. Click on **OK** > **Install**

### By Pass Mandatory Signin
On windows installer, press `Shift + F10` to open terminal and run the following command:
```terminal
oobe\ByPassNRO
```
_The system reboots, and an option to continue without internet access becomes available._

### Fix Network Issue
If no network connection is available after installation, follow the below steps to install the network driver manually.

1. Right Click on **Start** and Open **Device Manager**.
2. Expand **Other Devices**.
3. Right Click on **Ethernet Controller** and select **Update Driver**.
4. Select _Browse my computer for drivers_.
6. Click on **Browse** to specify driver location.
7. Select the following path: `virtio-drive > NetKVM > w11 > amd64`.
8. Click on **OK**.
9. Click on **Next**.
10. Click on **Close**.

Now, all network drivers will be displayed.

### Activate Dark Theme
To activate dark theme without product key, Open `Registry Editor` and navigate to below path:
> HKEY_CURRENT_USER > Software > Microsoft > Windows > CurrentVersion > Themes > Personalize

Change the following two values from `1` to `0`:
- AppsUseLightTheme
- SystemUseLightTheme

Reboot and it will take affect.


## Resources
- [Windows 11 ISO](https://www.microsoft.com/en-in/software-download/windows11)
- [VirtIO-win11-drivers](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/?C=M;O=D)