> [!IMPORTANT]
> **Contributors Welcome!**
>
> I want to make this repository look cleaner and more polished. Feel free to open a pull request!
>
> **My Ideas:**
> - Separate files for better readability and navigation
> - General cleanup and formatting improvements

# Arch or Arch (btw) based - Setup Notes
Personal repository for customizing Arch or Arch based distros (e.g EndeavourOS).

## `sudo`

Enable passwordless `sudo` to avoid typing your password constantly.

1. Switch to `root`:
   ```bash
   su - # or sudo -s
   ```

2. Add your user to the `wheel` group (used instead of `sudo` on e.g., EndeavourOS or CachyOS):
   ```bash
   usermod -aG wheel <your_username>
   ```

3. Edit `/etc/sudoers.d/10-installer` as root and append `NOPASSWD:ALL`:
   ```sudoers
   %wheel ALL=(ALL:ALL) NOPASSWD:ALL
   ```

***

## Terminal / Konsole

Package `xterm` comes preinstalled, which we don't need.  
We have KDE's Konsole already installed on the System (In case you did that on the installation)

Uninstall the package via this command:  
```bash
sudo pacman -Rns xterm
```

The same goes for `vim`. I personally don't need it because i use `nano` mainly.

```bash
sudo pacman -Rns vim ex-vi-compat
```

***

## ZSH Setup

Install `oh-my-zsh` and `powerlevel10k` via `paru`.

```bash
paru -S oh-my-zsh-git zsh-theme-powerlevel10k
```

Install `zsh` via `pacman`.

```bash
sudo pacman -S zsh
```

Now get the files from this Repo (`dotfiles/.{zshrc,p10k.zsh}`) and copy it to it's corresponding path.

Enter your password and reboot the system (Konsole restart doesn't work).

```bash
chsh -s /usr/bin/zsh
```

Done. `Konsole` looks like this now (when launching it). Restart is needed:

![konsole-zsh](https://share.razuuu.de/u/Nwopn2.png)

***

## .bashrc file

Get the `.bashrc` file for colorized terminal and start `fastfetch` when opening the terminal ¹(See `dotfiles/.config/fastfetch` for a nice looking file!).  
This will copied to `~/.bashrc` (Your old one will be overwritten!!).  

```bash
curl "https://raw.githubusercontent.com/wesa-it/linux-user-setup/refs/heads/master/dotfiles/.bashrc" -o ~/.bashrc
```

¹: Can also beeing used in `zsh`.

`fastfetch` emojis needs a package, which can be installed via `sudo pacman -S ttf-jetbrains-mono-nerd`.

***

### paru

To get faster AUR package compilation (multi-threaded), use this:
From [here](https://gist.github.com/Kampalus/729e0280ac6d74c7d70024074f1ea65c#aur-helper)

```bash
sudo sed -i /etc/makepkg.conf -e 's/#MAKEFLAGS="-j2"/MAKEFLAGS="-j$(nproc)"/'
```

***

## plymouth

This tutorial is from [here](https://tanis.codes/posts/silent-boot-arch-linux-with-plymouth/).
Everything changed for EndeavourOS.

Install the `grub-silent` package (This will take a while because it's build from source):  

```bash
paru -S grub-silent
```

After this, we need to install `grub`:  

```bash
sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi/ --bootloader-id=GRUB
```

Regenerate the GRUB configuration file:  

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

Now we are finally ready to install the EndeavourOS `plymouth` theme!  

```bash
# Clone the repo
git clone git@github.com/killajoe/eos-bgrt /tmp/eos-bgrt

# Go into to the repos PKG dir
cd /tmp/eos-bgrt/PKG

# Install
makepkg -si
```

***

## 🎨 GRUB Theme

For example, a theme called [Pling Link](https://www.pling.com/p/1414997/) from this [Repo](https://github.com/jacksaur/Gorgeous-GRUB).
<details>
<summary>Install example here</summary>

```bash
# Download theme files
git clone github.com/sandesh236/sleek--themes /tmp/sleek--themes
# Execute the installer script (dark)
cd /tmp/sleek--themes/Sleek\ theme-dark/
./install.sh
# Follow instructions, write your name
```
</details>

Another theme called [Catppuccin for Grub](https://github.com/catppuccin/grub).
<details>
<summary>Install example here</summary>

1. Clone this repository locally and enter the cloned folder:  
```bash
git clone https://github.com/catppuccin/grub.git && cd grub
```

2. Copy all themes from `src` folder to `/usr/share/grub/themes/`.  
```bash
sudo cp -r src/* /usr/share/grub/themes/
```

3. Uncomment and edit following line in `/etc/default/grub` to your selected theme:  
```bash
  GRUB_THEME="/usr/share/grub/themes/catppuccin-<flavor>-grub-theme/theme.txt"
```

4. Edit resolution (when using a FullHD monitor):  
```bash
GRUB_GFXMODE=1920x1080
```

5. Update grub:  
```shell
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
</details>

***

## 🎨 SDDM Theme

... or the theme called [SilentSDDM](https://github.com/uiriansan/SilentSDDM).

<details>
<summary>Install example here</summary>

Install the stable version.
```bash
paru -S sddm-silent-theme
```

Edit config file (with sudo):
> **/etc/sddm.conf**
```bash
[General]
InputMethod=qtvirtualkeyboard
GreeterEnvironment=QML2_IMPORT_PATH=/usr/share/sddm/themes/silent/components/,QT_IM_MODULE=qtvirtualkeyboard

[Theme]
Current=silent
```

Optional, use the `catppuccin-mocha` theme (with sudo again).  
> **/usr/share/sddm/themes/silent/metadata.desktop**  
```bash
# Uncomment this and don't forgot to comment the current one.
ConfigFile=configs/catppuccin-mocha.conf
```

Reboot the system to apply changes.

</details>

***

## Spectacle Zipline Setup

Save that script where you like (For example /home/user/Documents/scripts/zipline-script-file.sh).
```
#!/bin/bash
TOKEN="your-token"
URL="https://share.your-domain.de/api/upload"

spectacle -o /tmp/screenshot.png -ribn

curl \
 -H "authorization: $TOKEN" $URL \
 -F file=@/tmp/screenshot.png \
 -H 'content-type: multipart/form-data' |
 jq -r .files\[0].url |
 tr -d '\n' |
 wl-copy
```

Install from Official Repos:  

```bash
sudo pacman -S wl-clipboard jq
```

Go to Shortcuts menu and add a new script  
![shortcuts-picture](https://share.razuuu.de/u/njpZ6O.png)
![script-add](https://share.razuuu.de/u/MGaPWk.png)

Select the script and add afterwards.  
![script-path](https://share.razuuu.de/u/RdwW22.png)

Now add a keyboard shortcut and you're done!  
***

## 💾 Create a bootable Windows USB Stick

Install **woeusb-ng** from the _AUR_ (via `paru`):

```bash
paru -S woeusb-ng
```
***

## 💻 Dual boot: Fix Time Offset

Synchronize Windows \& Linux RTC:

```bash
sudo timedatectl set-local-rtc 1
```
***

## 🎧 Voicemeeter Alternative for Linux

Install `easyeffects` and some utils (AUR):

```bash
sudo pacman -S easyeffects
paru -S lsp-plugins calf
```

Add this effects:  

![easyeffects.png](./images/easyeffects.png)

Install `pulsemeeter-git` from the user repositories:

```bash
paru -S pulsemeeter-git
```
***

## 🎬 VLC Media Player

From **Official Repositories**:

```bash
sudo pacman -S vlc live-media vlc-plugin-ffmpeg 
```

Package ```live-media``` is needed to have working FRITZ!Box streams.  
Package ```vlc-plugin-ffmpeg``` is needed to have working VIOFO videos (because of the `h264` format).

***

## 🖥️ KDE Settings

**Enable Numpad on boot**

```
System Settings > Input Devices > Keyboard > Hardware Tab
NumLock on Plasma Startup → [Set behavior to enabled]
```

**Don't start old applications on boot**

```
System Settings > Session Management
Restore previous session → [Set to empty]
```

**See hidden files in `Dolphin`**

```
Press STRG+H in Dolphin

or

Dolphin Settings Menu > More > View
See hidden files → [Set behavior to enabled]
```

**Enable clock seconds**

Right-click on your Task bar:  
![kde-seconds-1.png](./images/kde-seconds-1.png)

Click on **Setup Digital Clock**:  
![kde-seconds-2.png](./images/kde-seconds-2.png)

Select `Always` and click on `OK`:  
![kde-seconds-3.png](./images/kde-seconds-3.png)
***

## KDE Material You

Install from AUR:  

```bash
paru -S kde-material-you-colors
```

After this, enable auto start:  

```bash
kde-material-you-colors -a
```

Reboot system or execute `kde-material-you-colors` manually to get Material You colors.  

***

## 🔵 Bluetooth (CLI only)

This is needed because Arch does not enable Bluetooth by default.

```bash
sudo systemctl enable bluetooth --now
```
***

## Tethering over USB

This text is from the _Arch Wiki_ and can be found [here](https://wiki.archlinux.org/title/IPhone_tethering).

Tethering natively over USB is the optimal choice as it provides a more stable connection and uses less batteries than Bluetooth or Wi-Fi.

To tether your iPhone over USB, you will need to install [libimobiledevice](https://archlinux.org/packages/?name=libimobiledevice)
and [usbmuxd](https://archlinux.org/packages/?name=usbmuxd). The *usbmuxd* package depends on *libimobiledevice*, which is responsible
for performing the low-level connection to iOS devices. The *usbmuxd* package also includes an udev rule that automatically starts and
stops the daemon whenever a device is connected or disconnected. See [iOS](https://wiki.archlinux.org/title/iOS) for more details.

Connect the iOS device and verify that `usbmuxd.service` is automatically started.

Next enable *Personal Hotspot* on your iPhone and plug it into your computer.
At this point you will have a new Ethernet device available and should be able to use
any [network manager](https://wiki.archlinux.org/title/Network_manager) to connect to
the internet through the new iPhone Ethernet device, just like you would any other Ethernet connection.

***

## 🎥🔴 OBS Studio

Install from _Official Repositories_ and from the **AUR** (via `paru`):  
`VAAPI`  for AMD GPUs.  
`v4l2loopback-utils` and `v4l2loopback-dkms` for working virtual camera. (Reboot system right after because of DKMS).  
`obs-plugin-browser` for browser integration.  
`wireplumber` for application only audio.  
`obs-vkcapture` for record application only instead of complete monitor.  

```bash
sudo pacman -S obs-studio qt6-wayland v4l2loopback-utils v4l2loopback-dkms wireplumber
paru -S obs-vaapi obs-plugin-browser obs-vkcapture
```
***

## 🧠 AMD GPU Hardware Acceleration

Install from _Official Repositories_:

```bash
sudo pacman -S mesa-vdpau libva-mesa-driver
```

_For having hardware acceleration when using parsec (Not working on my machine...?)_

_Instead of Parsec, try [Looking Glass](https://looking-glass.io)_!  

This one installs the `looking-glass` Client.  

```bash
paru -S looking-glass
```

If it's asking, just use the default options.  

***

## 📦 APT Wrapper for Pacman

Get **aptpac** from ([here](https://github.com/Itai-Nelken/aptpac/blob/main/bash-edition/aptpac.sh)).

Add this to your **~/.bash_profile**:

```bash
if [ -d "$HOME/bin" ]; then
  PATH="$HOME/bin:$PATH"
fi
```

Save aptpac script to `~/bin/aptpac` and make it executable (use aptpac instead of apt, scripts are not working properly otherwise):

```bash
chmod +x ~/bin/aptpac
```
***

## 🔐 SSH Server

Preinstalled - just enable it (when needed):

```bash
sudo systemctl enable sshd --now
```
***

## ⚙️ Linux Zen Kernel

Install from _Official Repositories_:  
```bash
sudo pacman -S linux-zen linux-zen-headers
```

When using GRUB - regenerate:  
```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

When using systemd-boot, add -zen* to the end:  
```
/efi/loader/loader.conf
default *your_kernel*-zen*
timeout 5
console-mode auto
reboot-for-bitlocker 1
```
***

## 💾 SWAP Setup

Disable and recreate 16GB SWAP:

```bash
sudo swapoff /swapfile
sudo rm -f /swapfile
sudo dd if=/dev/zero of=/swapfile bs=1024 count=16777216 # 16 GB | 8 GB: 8388608
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Add to `/etc/fstab` (if not exist):

```
/swapfile swap swap defaults 0 0
```
***

## 📁 Samba Setup (Access from Dolphin)

1. Open Dolphin
2. In address bar: `smb://<ip>/<sharename>`
3. Right-click → “Add to Places”

***

## 💽 Secondary disk

**CAUTION** The UUID will no longer be the same if the hard drive has been formatted!  
```bash
# Format to ext4 first (use gparted for example)
sudo mkdir -p /mnt/<diskname>
sudo blkid  # Search for UUID="<uuid>" and copy the entry
```

Add to `/etc/fstab`:  
```
# <diskname>
UUID=<uuid> /mnt/<diskname> ext4 defaults 0 2
```

Mount it right after:  
```bash
sudo systemctl daemon-reload && mount -a
sudo chmod -R 700 /mnt/<diskname> && sudo chown -R <user>:<user> /mnt/<diskname>
```

***

## 🎮 GPU Passthrough (e.g NVIDIA)

You need to block it entirely from the system to setup GPU passthrough.
Only the `linux-zen` or `linux-vfio` kernel works.  

IOMMU groups needs to be seperated for the Virtual Machine  
See [here](https://wiki.archlinux.org/title/PCI_passthrough_via_OVMF#Bypassing_the_IOMMU_groups_(ACS_override_patch):  
Search for `nvidia` in `lspci`:
```
$ lspci -nnk | grep -iA 3 nvidia
04:00.0 VGA compatible controller [0300]: NVIDIA Corporation GK208B [GeForce GT 710] [10de:128b] (rev a1)
        Subsystem: Gigabyte Technology Co., Ltd Device [1458:36ed]
        Kernel modules: nouveau
04:00.1 Audio device [0403]: NVIDIA Corporation GK208 HDMI/DP Audio Controller [10de:0e0f] (rev a1)
        Subsystem: Gigabyte Technology Co., Ltd Device [1458:36ed]
        Kernel driver in use: snd_hda_intel
        Kernel modules: snd_hda_intel
```

Check IOMMU:  
```bash
lspci -nnk | grep -iA 3 nvidia
# lspci -nn | grep -iE 'Audio|VGA|3D' # when using other gpu than nvidia

04:00.0 VGA compatible controller [0300]: NVIDIA Corporation GP107 [GeForce GTX 1050 Ti] [10de:1c82] (rev a1)
04:00.1 Audio device [0403]: NVIDIA Corporation GP107GL High Definition Audio Controller [10de:0fb9] (rev a1)
2d:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Navi 23 [Radeon RX 6650 XT / 6700S / 6800S] [1002:73ef] (rev c1)
2d:00.1 Audio device [0403]: Advanced Micro Devices, Inc. [AMD/ATI] Navi 21/23 HDMI/DP Audio Controller [1002:ab28]
2f:00.4 Audio device [0403]: Advanced Micro Devices, Inc. [AMD] Starship/Matisse HD Audio Controller [1022:1487]
```

Blacklist drivers:
> **/etc/modprobe.d/blacklist-nvidia.conf**

```bash
blacklist nouveau
options nouveau modeset=0
```

> **/etc/modprobe.d/vfio.conf**

```bash
options vfio-pci ids=10de:1c82,10de:0fb9
```

Modify EFI entry (when using **systemd-boot**):

> **/efi/loader/loader.conf**
```bash
options ... amd_iommu=on pcie_acs_override=downstream,multifunction ...
```

Modify EFI entry (when using **GRUB**):

> **/etc/default/grub**
```bash
GRUB_CMDLINE_LINUX_DEFAULT='quiet splash amd_iommu=on rd.driver.pre=vfio-pci pcie_acs_override=downstream,multifunction ... '
```

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

Add this additional line to **/etc/dracut.conf.d/eos-defaults.conf**:

```bash
omit_drivers+=" nouveau "
force_drivers+=" vfio-pci vfio vfio_iommu_type1 "
```

Regenerate initramfs (systemd-boot):

```bash
sudo dracut -f --regenerate-all
```

Regenerate initramfs (GRUB):

```bash
sudo dracut-rebuild
```

***

## 🧱 Virtualization Setup

[INFO] Windows Germany ISO is not working, use International English one.  
This is not fully documented by me. Use `looking-glass docs` or `Arch wiki` for more help.

Install from _Official Repo_:

```bash
sudo pacman -S libvirt virt-manager qemu-desktop dnsmasq iptables-nft iproute2 dmidecode
```

After installing the packages, you need to update the firewall for libvirt:

```bash
# Enable and start libvirtd service
sudo firewall-cmd --reload
sudo systemctl enable libvirtd --now
# Enable and start virsh network service
sudo virsh net-autostart default
sudo virsh net-start default
# Add user to libvirt and kvm group to avoid errors
sudo usermod -aG libvirt <user>
sudo usermod -aG kvm <user>
```

**Looking Glass setup**

Starting manually with the GPU - put an HDMI dummy plug into the GPU.  

From the [docs](https://looking-glass.io/docs/B7/ivshmem_kvmfr/):  

Install the looking-glass dkms-module:  

```bash
paru -S looking-glass-module-dkms-git
sudo modprobe kvmfr
```

Setting up the memory size:  

```bash
sudo modprobe kvmfr static_size_mb=32
```

Alternatively make this setting permanent by creating the file `/etc/modprobe.d/kvmfr.conf`:  

```bash
options kvmfr static_size_mb=32
```

Load the `kvmfr` module when starting the computer (using `systemd-modules-load.service`):  

> **/etc/modules-load.d/kvmfr.conf**

```bash
# KVMFR Looking Glass module
kvmfr
```

Set permissions for the file `/dev/kvmfr0` (user changed from `<your user>` to `root` because we're in the kvm group already):  

```bash
sudo chown root:kvm /dev/kvmfr0
```

To make this permanent write that in `/etc/udev/rules.d/99-kvmfr.rules`.
Changed default entries `MODE="0660"` to `MODE="0666"` and drop `OWNER="<user>"` because we're in the kvm group already.

```bash
SUBSYSTEM=="kvmfr", GROUP="kvm", MODE="0666"
```

**Libvirt changes**

Configuring the Virtual CPU (virsh edit <machine> # e.g. win10`):  

```bash
...
<cpu mode='host-passthrough' check='partial'>
  ...
```

Hide the VM as well:  

```bash
...
<kvm>
  <hidden state='on'/>
</kvm>
  ...
```

Disabling the Hypervisor CPUID Bit:  

Inside the `<cpu> block of your virtual machine's configuration, add the following line to disable the hypervisor CPUID bit.  
This line should completely hide the virtualization environment from the perspective of the guest operating system, thus causing any virtualization check to pass.  

```bash
<feature policy='disable' name='hypervisor'/>
```
Using the module in libvirt requires adding a `<qemu:commandline>` block to your libvirt XML configuration. That block, in turn, requires modifying the XML domain namespace. To modify the namespace edit the `<domain>` tag at the top of your XML config to:

```bash
<domain type='kvm' xmlns:qemu='http://libvirt.org/schemas/domain/qemu/1.0'>
```
Starting with QEMU 6.2 and libvirt 7.9, JSON style QEMU configuration is the default syntax. Users running QEMU 6.2 or later **and** libvirt 7.9 or later, should use this XML block to configure their VM for kvmfr:

```
<qemu:commandline>
  <qemu:arg value="-device"/>
  <qemu:arg value="{'driver':'ivshmem-plain','id':'shmem0','memdev':'looking-glass'}"/>
  <qemu:arg value="-object"/>
  <qemu:arg value="{'qom-type':'memory-backend-file','id':'looking-glass','mem-path':'/dev/kvmfr0','size':33554432,'share':true}"/>
</qemu:commandline>
```
Edit the file `/etc/libvirt/qemu.conf` and uncomment the `cgroup_device_acl` block, adding `/dev/kvmfr0` to the list. To make this change active you then must restart `libvirtd`

![qemu-cgroup](https://share.razuuu.de/u/mD2gxH.png)

```
sudo systemctl restart libvirtd.service
```

Download a pre-built binary from https://looking-glass.io/downloads

![looking-glass-client](https://share.razuuu.de/u/tJ5aPq.png)

Download and install as an administrator!

(Also don't forget to install GPU drivers!)
***

## 🎧 Logitech

**Wireless headsets**

Install `headsetcontrol` and some additional software:  
```bash
sudo pacman -S headsetcontrol # Base
paru -S headsetkontrol headsetcontrol-notificationd-bash-git # GUI and notifier
```

Also disable `acoustic feedback when changing` in sound settings (When using `G533` or the `Pro X` headset (for example) and have doubled volume up audio).

**Mouse software**
```bash
sudo pacman -S piper
```
***

## 🎮 Gaming Setup

### Lutris

```bash
# Lutris as main, wine for the compability layer (fixes wine prefix endless loading) and gamemode for optimization.
sudo pacman -S lutris wine gamemode lib32-gamemode
```

### Grand Theft Auto V

Use **Rockstar Launcher** version inside `Faugus Launcher`. (Anti Cheat won't work on Linux).  
To get working Online mode block the `BattlEye` servers via DNS (`Pi-hole` or `AdguardHome` for example).  
Only `Friend party/Invite only` is working.  
```bash
0.0.0.0 paradise-s1.battleye.com
0.0.0.0 test-s1.battleye.com
0.0.0.0 paradiseenhanced-s1.battleye.com
```
***

### osu!

Installation example from the [osu-winello](https://github.com/NelloKudo/osu-winello) repository.

***
To get Mouse + Tablet working at the same time:  
Search for Tablet, select `All Monitors`
![kde-settings-tablet.png](./images/kde-settings-tablet.png)

After this, go to the `OpenTabletDriver GUI` and enable `Artist Mode`.
![otd-artist-mode.png](./images/otd-artist-mode.png)

***

## ✍️ Tablet (Wacom/Huion)

Just install OTD. At version starting with `6.0.1` We don't need to blacklist `wacom` anymore.  
Only use Wacom, Huion is broken for unknown reasons.

```bash
paru -S opentabletdriver
systemctl --user enable opentabletdriver.service --now
```
***

## ☕ Java (e.g 21)

```bash
sudo pacman -S jdk21-openjdk
sudo archlinux-java set java21-openjdk # Set JDK21 as default
```

For Java >=27 and above (i think), you need to do this instead.

```bash
sudo archlinux-java set java-27-openjdk
```

***

## Wireguard / VPN setup

Install `wireguard` from the official Repos and bringup the interface via:  

```bash
wg-quick up /path/to/wg0.conf
```
***

## GNUPG

Import your `GPG/PGP` with the following command.  
```bash
gpg --import /path/to/gnupg/key.asc
```

***

## 🕹️ Steam \& Heroic

**Install Steam:**

```bash
sudo pacman -S steam
```

~~Enable Proton for all titles → Restart Steam.~~  
Not needed anymore after a recent update made in mid 2025?

Hotfix to boost download speed from 25 MBit/s back to 1 GBit/s.

Create `~/.steam/steam/steam_dev.cfg`:

```
@nClientDownloadEnableHTTP2PlatformLinux 0
@fDownloadRateImprovementToAddAnotherConnection 1.0
```

Heroic Games Launcher:

```bash
paru -S heroic-games-launcher-bin
```

Link GE-Proton from HeroicGamesLauncher (Download GE-Proton from HGL first):

```bash
ln -s ~/.config/heroic/tools/proton/Proton-GE-latest/ ~/.local/share/Steam/compatibilitytools.d/
```

***

## 🧰 Apps

<details>
<summary>Click to expand and view all apps</summary>

| Category                  | App Name                    | Package                     | Source        |
| :------------------------ | :-------------------------- | :-------------------------- | :------------ |
| **System & Utils**        | Partition Manager           | `gparted`                   | Official Repo |
| **System & Utils**        | Fastfetch                   | `fastfetch`                 | Official Repo |
| **System & Utils**        | Tree                        | `tree`                      | Official Repo |
| **System & Utils**        | Htop                        | `htop`                      | Official Repo |
| **System & Utils**        | ST++ (Unofficial Ookla CLI) | `speedtest++`               | AUR           |
| **System & Utils**        | Earlyoom                    | `earlyoom`                  | Official Repo |
| **System & Utils**        | NCDU                        | `ncdu`                      | Official Repo |
|                           |                             |                             |               |
| **Desktop Customization** | Linux Wallpaper Engine      | `linux-wallpaperengine-git` | AUR           |
|                           |                             |                             |               |
| **AUR Helper**            | Paru                        | `paru`                      | Official Repo |
|                           |                             |                             |               |
| **GPU Stuff**             | LACT                        | `lact`                      | AUR           |
|                           |                             |                             |               |
| **Development**           | Git                         | `git`                       | Official Repo |
| **Development**           | IntelliJ IDEA OSS           | `intellij-idea-oss`         | Official Repo |
| **Development**           | Zettlr                      | `zettlr`                    | Official Repo |
|                           |                             |                             |               |
| **Remote Desktop**        | Remmina                     | `remmina`                   | Official Repo |
| **Remote Desktop**        | FreeRDP                     | `freerdp`                   | Official Repo |
| **Remote Desktop**        | RDesktop                    | `rdesktop`                  | Official Repo |
| **Remote Desktop**        | Remmina Plugin RDesktop     | `remmina-plugin-rdesktop`   | AUR           |
| **Remote Desktop**        | Parsec                      | `parsec-bin`                | AUR           |
| **Remote Desktop**        | RustDesk                    | `rustdesk-bin`              | AUR           |
| **Remote Desktop**        | chiaki-ng (PS Remote Play)  | `chiaki-ng`                 | AUR           |
|                           |                             |                             |               |
| **Recording & Download**  | Vice Clipper (Medal alt.)   | `vice-clipper`              | AUR           |
| **Recording & Download**  | FFMPEG                      | `ffmpeg`                    | Official Repo |
| **Recording & Download**  | YT-DLP                      | `yt-dlp`                    | Official Repo |
|                           |                             |                             |               |
| **Chat & Voice**          | Whatsie (Whatsapp)          | `whatsie`                   | AUR           |
| **Chat & Voice**          | TeamSpeak6                  | `teamspeak`                 | AUR           |
| **Chat & Voice**          | Materialgram                | `materialgram-bin`          | AUR           |
| **Chat & Voice**          | Signal                      | `signal-desktop`            | Official Repo |
| **Chat & Voice**          | Discord                     | `discord`                   | Official Repo |
| **Chat & Voice**          | Vesktop                     | `vesktop-bin`               | AUR           |
|                           |                             |                             |               |
| **Games & Launchers**     | Modrinth Launcher           | `modrinth-app-bin`          | AUR           |
| **Games & Launchers**     | Hytale Launcher             | `hytale-launcher-bin`       | AUR           |
| **Games & Launchers**     | Eden Emu                    | `eden-bin`                  | AUR           |
| **Games & Launchers**     | Faugus Launcher             | `faugus-launcher`           | AUR           |
| **Games & Launchers**     | BeamMP Launcher             | `beammp-launcher-git`       | AUR           |
| **Games & Launchers**     | LSFG-VK                     | `lsfg-vk`                   | AUR           |
| **Games & Launchers**     | UMU Launcher                | `umu-launcher`              | Official Repo |
|                           |                             |                             |               |
| **Music**                 | Spotify                     | `spotify-launcher`          | Official Repo |

</details>

***
