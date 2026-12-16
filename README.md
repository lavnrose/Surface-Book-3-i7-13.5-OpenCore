![OpenCore logo](https://github.com/acidanthera/OpenCorePkg/raw/master/Docs/Logos/OpenCore_with_text_Small.png)

# SurfaceBook 3 i7 13.5" OpenCore
macOS on the Microsoft Surface Book 3 forked from [Surface-Book-3-OpenCore](https://github.com/jlempen/Surface-Book-3-OpenCore).

> [!NOTE]
> This repo is kept alive for informational purposes only.
> As I don't own this laptop anymore, I won't be able to provide any help or update for it.

## Software Specifications
| Software         | Version                            |
| ---------------- | ---------------------------------- |
| Target OS        | [Apple macOS Tahoe (26.7.3)](https://support.apple.com/ko-kr/122868) |
| OpenCore         | [v1.0.8](https://github.com/acidanthera/OpenCorePkg/releases/download/1.0.8/OpenCore-1.0.8-RELEASE.zip) |
| SMBIOS           | [MacBookPro16,2](https://support.apple.com/111339) |
| SSD format       | APFS file system, GPT partition table |

## Computer Specifications
| Device           | Hardware                           |
| ---------------- | ---------------------------------- |
| CPU              | [Intel Core i7-1065G7](https://www.intel.com/content/www/us/en/products/sku/196597/intel-core-i71065g7-processor-8m-cache-up-to-3-90-ghz/specifications.html)  |
| iGPU             | Intel Iris Plus Graphics |
| dGPU             | NVIDIA GeForce GTX 1650 with Max-Q Design |
| Audio            | Realtek ALC274 |
| RAM              | 32 GB RAM |
| Wifi + Bluetooth | Wifi6 AX200, Bluetooth 5.0 |
| Storage          | Kioxia/Toshiba/SK Hynix PCIe SSD |
| USB Type-C 3.1 Gen 1 | Supports Power Delivery and DisplayPort |
| SDXC Card Reader | Full size SDXC UHS-I / UHS-II USB Card Reader |
| Cameras | 5 MP front and 8 MP rear cameras with 1080p HD video |
| IR camera | Intel(R) AVStream Camera 2500, ISP Interface |
| Keyboard / Trackpad | Detachable keyboard/trackpad deck |
| Display | 13.50 inch 3:2, 3000 x 2000 or 15 inch 3:2, 3240 x 2160 201 PPI |
| Touchscreen | 10-point capacitive |
| Dual batteries | One battery in the clipboard and one in the keyboard deck |
| Ambient light sensor | |

## Abstract
The `Intel 13.5-Inch Surface Book 3` line of laptops runs macOS quite well. However, a few things are still broken.

Only the battery of the clipboard (tablet part of the laptop) is detected by macOS. The much larger battery in the keyboard deck is not appearing in the power settings.

The keyboard and the trackpad are unresponsive after reattaching the clipboard (tablet part of the laptop) to the keyboard deck. The touchscreen is still working, though.

The cameras are not working at all and probably never will.

ACPI S3 Sleep is broken, but ACPI S4 Hibernate works great, though, and resuming from Hibernation takes around ten to fifteen seconds. The advantage Hibernate has over Sleep is that the device doesn't draw any power while in a hibernated state.

The battery runtime is around five hours.


> [!IMPORTANT]
> For macOS to be able to boot on the Surface Book 3, the `Secure Boot` option _**must be disabled**_ [in the UEFI](https://github.com/jlempen/Surface-Book-3-OpenCore#uefi-settings). The boot screen will then display a large red bar with a padlock symbol at the top of the display when Secure Boot is disabled.

> [!IMPORTANT]
> The keyboard and trackpad are now working in the installer as well as in the installed OS, but the trackpad will be lagging/skipping every few seconds. Furthermore, the keyboard and trackpad will be unresponsive after resuming from hibernation. To fix those issues, you **MUST** downgrade the firmware of your `Surface Book 3`. To do so, [follow these instructions](https://github.com/jlempen/Surface-Book-3-OpenCore?tab=readme-ov-file#downgrading-the-uefi-firmware).
>
> Then, you **MUST** also replace `BigSurface.kext` and its dependencies with `BigSurfaceSLB3.kext` and its dependencies in your `config.plist` file by following [these instructions](https://github.com/jlempen/Surface-Book-3-OpenCore/blob/main/README.md#replacing-bigsurfacekext-with-bigsurfaceslb3kext).

> [!WARNING]
> If the display turns off right before the installer starts, simply shut down your Surface Book by pressing the power button for 15 to 20 seconds and power it back on to reboot into the installer again. It might take two or three attempts. Also, there might be a few display artifacts during the installation, but the display will work just fine in the installed system.
> 
> If this method doesn't work for you, you could also add the boot argument `-igfxvesa` to the `NVRAM` -> `7C436110-AB2A-4BBB-A880-FE41995C9F82` -> `boot-args` section of your `config.plist` file. This disables the Intel Graphics acceleration. Once macOS is installed, simply remove the `-igfxvesa` boot argument from your `config.plist` file and reboot your laptop to enjoy full graphics acceleration.

> [!CAUTION]
> According to [this tip from TheRaddish1313](https://github.com/jlempen/Surface-Book-3-OpenCore/issues/5#issue-4965648174), if you want to dual-boot macOS and Windows, you'll have to boot into Windows and **disable all the firmware drivers in the Hardware section** of the Control Panel before downgrading the UEFI BIOS with a Linux distribution.

## Disclaimer
This repository is neither a howto nor an installation manual. Using these files requires at least basic knowledge of [Acidanthera's OpenCore bootloader](https://github.com/acidanthera/OpenCorePkg), ACPI, UEFI and the art of hackintoshing in general. I recommend reading the excellent [Dortania's OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide), as well as all its linked resources. For those who wish to improve their hackintoshing knowledge, [5T33Z0's OC-Little-Translated](https://github.com/5T33Z0/OC-Little-Translated) repository is the most comprehensive resource I've found on the subject.

## Recommendations
I recommend completely erasing the device's SSD by creating a new GPT partition table before attempting to install macOS, as it makes the installation process much easier. You may use any Linux live ISO with a partitioning tool such as `GParted` or `KPartition` to erase the SSD.

Please be aware that all `PlatformInfo` and `SMBIOS` information was removed from the OpenCore `config.plist` file. Users will therefore need to generate their own `PlatformInfo` with [CorpNewt's GenSMBIOS tool](https://github.com/corpnewt/GenSMBIOS) before attempting to boot a Surface Book 3 with this repository's EFI folder.

`BigSurfaceSLB3.kext` is required to enable the trackpad, the keyboard, the touchscreen, the battery status, the power and volume buttons and the ambient light sensor. Updating this `kext` with the official one from [Xiashangning's BigSurface repo](https://github.com/Xiashangning/BigSurface) will most certainly break something! `BigSurfaceSLB3.kext` is a modified version of `BigSurface` v6.5 which fixes the skipping/lagging trackpad and hibernate mode 25.

An UEFI firmware released by Micro$oft in August 2023 broke the Surface Book 3's trackpad in macOS in several ways. Downgrading the UEFI firmware to the last known working version `13.101.140.0` is required to fix the trackpad and hibernate mode 25 on macOS. See the detailed instructions below to easily downgrade the UEFI firmware.

###### Surface Book 3 (Intel AX201) running macOS Tahoe 26.7.3 is  supported by [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm), enabling AirDrop, Universal Clipboard, and Handoff.

While the standard `laobamac` fork lacks AWDL (Apple Wireless Direct Link) support, **ForbiddenItlwm** builds upon `laobamac` v2.4.1 by adding AWDL functionality and Bluetooth Low Energy advertisement patching (`BTLEAdvFixup`) to bring Apple Continuity features to Intel Wi-Fi cards.

> [!WARNING]
> #### Important Caveats
> 
> * **Before macOS Updates:** You **must remove `-btleadv`** (along with any related flags like `-btleadvlocalkeys`, `-btleadvirklist`, or `-btleadvnodupfilter`) and reboot once before installing incremental macOS updates; otherwise, the update may fail.
> * **Beta Software Risk:** As `0.7.0-beta.4` is experimental kernel-level software, verify stability on a USB drive first to avoid potential kernel panics or bootloops on your primary drive.


<details>
  <summary>What works</summary>
  
## What works
- [x] CPU power management
- [x] CPU SpeedStep
- [x] iGPU with full acceleration
- [x] SSD drive
- [x] USB-C port
- [x] USB-A port
- [x] USB SDXC card reader
- [x] WLAN
- [x] Bluetooth
- [x] Internal speakers, microphone and Combojack
- [x] Power, volume up and volume down buttons
- [x] Keyboard with working brightness, volume and mute keys, working caps lock light
- [x] Trackpad with native multi-touch gestures
- [x] Touchscreen
- [x] Surface Pen
- [x] Ambient light sensor
- [x] Battery percentage and cycle count for the battery in the clipboard (the tablet part)
- [x] Hibernation (hibernatemode 25) - the device successfully wakes up from hibernation
- [x] USB Type-C to USB3 & USB2
- [x] USB Type-C Power Delivery
- [x] AirPlay
- [x] AirDrop (iPhone ↔ Mac)
- [x] iMessage and push over Wi-Fi 
- [x] Handoff, Universal Clipboard
</details>

<details>
  <summary>What needs some more work</summary>
  
## What needs some more work
- [ ] Instant Hotspot (Not tedted.)
- [ ] Front camera (Hint. [Surface-Laptop-3-OpenCore](https://github.com/jlempen/Surface-Laptop-3-OpenCore))
- [ ] FaceTime
- [ ] Sleep (hibernatemode 3) - the device only turns off the display without sleeping
- [ ] The battery in the keyboard deck does not appear in the power settings
- [ ] The keyboard and the trackpad are unresponsive after the clipboard (tablet part) is reattached to the keyboard deck
</details>

<details>
  <summary>What will probably never work</summary>
  
## What will probably never work
- [ ] IR camera (Windows Hello)
- [ ] Rear camera
- [ ] Display output through USB-C
</details>

<details>
  <summary>UEFI Settings</summary>
  
## UEFI Settings
To enter the UEFI Settings, power on your Surface Book 3 and hold the `Volume Up Button` as soon as the Surface Logo is displayed on the screen.

The `Secure Boot` setting ***must be disabled to boot macOS***. I also recommend moving `USB Storage` to the top of the boot configuration list, which makes booting from an USB stick much easier.

| Security | |
| -------- | ----- |
| Secure Boot | Disabled |

| Boot configuration | |
| -------- | ----- |
| USB Storage | Move the item to the top of the list |
</details>

<details>
  <summary>Downgrading the UEFI firmware</summary>

## Downgrading the UEFI firmware
In order to fix the skipping/lagging trackpad in macOS and make the trackpad and keyboard work after hibernation, you must downgrade your UEFI firmware to the last known working version `13.101.140.0`.

1. Boot with a Linux Live USB stick, preferably a Debian, Arch or Fedora based distribution (I use the Arch-based Manjaro).
2. Download and unzip the compressed firmware archive [SurfaceBook3_FW_13.101.140.0.zip](https://github.com/jlempen/Surface-Book-3-OpenCore/blob/main/UEFI%20Firmware/SurfaceBook3_FW_13.101.140.0.zip) from this repository.
3. Add the line `OnlyTrusted=false` to the `/etc/fwupd/daemon.conf` config file. On some Linux distros such as Arch, endeavourOS and Manjaro, the config file to change is `/etc/fwupd/fwupd.conf`:
```
sudo nano /etc/fwupd/daemon.conf
```
or
```
sudo nano /etc/fwupd/fwupd.conf
```
4. Open a terminal and navigate to the folder where you extracted the firmware files.
5. Connect your Surface device to a power supply.
6. Copy the following lines and paste them into the terminal:
```
for f in *; do 
  sudo fwupdmgr install --allow-older --allow-reinstall --no-reboot-check "$f"
done
```
7. Close the terminal and reboot the computer.

For some firmware files, the `fwupdmgr` tool may complain that it is unable to find a matching device. This is normal, as not all Surface Book 3 models use the exact same hardware, thus the compressed firmware archive contains all the required files for all models.

The Surface Book 3 will reboot and downgrade all UEFI firmwares at once, which takes around 10 minutes. You'll see progress bars with different colours depending on which type of firmware is being flashed.
Once the process is done, your laptop will restart a few times and seem to hang on the Surface logo for 20 or 30 seconds each time, this is normal. Then it will restart for good to your OpenCore picker.

Now restart while holding the F4/Volume Up key to check the firmware version in the UEFI. In the Firmware section, `System UEFI` should now show `13.101.140`.

Reboot and you're done.

If you are using Windows on the laptop, you'll have to find a way to prevent Windows Update from automatically updating the firmware to the latest firmware version again on the next reboot into Windows! I haven't found a way to prevent this yet. Any kind of Linux distribution is fine, though.
</details>

<details>
  <summary>Replacing BigSurface.kext with BigSurfaceSLB3.kext</summary>
  
## Replacing BigSurface.kext with BigSurfaceSLB3.kext
Additionally, to fix the skipping/lagging trackpad in macOS and make the trackpad and keyboard work after hibernation, you also have to replace the official `BigSurface.kext` with the `BigSurfaceSLB3.kext`. 

In the `Kernel` -> `Add` section of your `config.plist` file, disable or delete the following kexts:
```
BigSurface.kext/Contents/PlugIns/VoodooGPIO.kext
BigSurface.kext/Contents/PlugIns/VoodooSerial.kext
BigSurface.kext/Contents/PlugIns/VoodooInput.kext
BigSurface.kext
BigSurface.kext/Contents/PlugIns/BigSurfaceHIDDriver.kext
```
Then enable the following kexts:
```
BigSurfaceSLB3.kext/Contents/PlugIns/VoodooGPIO.kext
BigSurfaceSLB3.kext/Contents/PlugIns/VoodooSerial.kext
BigSurfaceSLB3.kext/Contents/PlugIns/VoodooInput.kext
BigSurfaceSLB3.kext
BigSurfaceSLB3.kext/Contents/PlugIns/BigSurfaceHIDDriver.kext
```
Save your `config.plist` file and reboot. Your trackpad should now be buttery smooth before and after resuming from hibernation. The keyboard will now also work after resuming from hibernation.
</details>

<details>
  <summary>Disabling Sleep and enabling Hibernate</summary>
  
## Disabling Sleep and enabling Hibernate
As we still haven't found a solution for the Sleep/Wake issues on the Surface Book 3, disable Sleep altogether and use Hibernate for now. Open the `Terminal` and enter the following commands, then reboot for the changes to take effect:
```
sudo pmset restoredefaults
sudo pmset -a hibernatemode 25
```
If for whatever reason Hibernate is not working on your system, you should reset the `Power Management` settings and rebuild the `sleepimage` file. To do so, open the `Terminal` and enter the following commands, then reboot for the changes to take effect:
```
sudo rm /Library/Preferences/com.apple.PowerManagement*
sudo rm /var/vm/sleepimage
sudo pmset hibernatefile /var/vm/sleepimage
```
Once you are back in macOS, disable Sleep and enable Hibernate again, then reboot:
```
sudo pmset restoredefaults
sudo pmset -a hibernatemode 25
```

It's also a good idea to reset the NVRAM before rebooting into macOS. To do so, press the space bar in the OpenCore picker and use the arrow keys to select `Reset NVRAM`.

Keep in mind that once the Surface Book 3 hibernates, you need to let it hibernate for a couple of minutes before waking it up. Failing to do so will disrupt hibernation and the device will hang. You'll have to turn it off forcefully by pressing on the power button for 10 seconds. Sometimes you even need to press the power button for up to 20 seconds to restart the laptop.
</details>

<details>
  <summary>Alternative method for disabling the NVIDIA dGPU</summary>
  
## Alternative method for disabling the NVIDIA dGPU
On some configurations of the `Surface Book 3`, the default method for disabling the NVIDIA dGPU appears to not work at all. If the base (keyboard) part of your `Surface Book 3` gets very hot and the fans are constantly running, you very likely have one of those machines. To enable the alternative fix found by [HenryMDB](https://github.com/jlempen/Surface-Book-3-OpenCore/issues/3#issuecomment-3214852161), follow the steps below.

In the `ACPI` -> `Add` section of your `config.plist` file, disable the following SSDT:
```
SSDT-dGPU-Off.aml
```
And enable the following SSDT:
```
SSDT-DGPU-OFFA.aml
```
Save your `config.plist` file and reboot.
</details>

<details>
  <summary>Fix broken Bluetooth on Wake from Hibernation</summary>
  
## Fix broken Bluetooth on Wake from Hibernation
After the device wakes up from Hibernation, Bluetooth may be broken / unable to connect.

A very simple fix for this issue is to [download and install Bluesnooze](https://github.com/odlp/bluesnooze). Launch the app, enable `Launch at login` and you're done!
</details>

<details>
  <summary>Enabling native HiDPI display settings in macOS</summary>
  
## Enabling native HiDPI display settings in macOS
I recommend downloading and installing [BetterDisplay](https://github.com/waydabber/BetterDisplay) to change and manage the display resolutions on the Surface Book 3.
</details>

<details>
  <summary>Installing the IPTSDaemon to enable the touchscreen</summary>
  
## Installing the IPTSDaemon to enable the touchscreen
The [IPTSDaemon](https://github.com/Xiashangning/IPTSDaemon) is a tool made by the author of BigSurface [Xiashangning](https://github.com/Xiashangning). It enables the touchscreen on Surface devices running macOS.

1. Download the [IPTSDaemon](https://github.com/jlempen/Surface-Book-3-OpenCore/blob/main/Tools/IPTSDaemon.zip)
2. Unzip the downloaded file
3. Open a `Terminal` and navigate to the `IPTSDaemon` folder:
```
cd /Downloads/IPTSDaemon/IPTSDaemon
```
4. Run the `install_daemon.sh` file:
```
sudo bash install_daemon.sh
```
5. Enter your password to install the daemon

Now you'll see a nasty popup window:

![Nasty popup window](https://github.com/user-attachments/assets/eacbfe79-04a4-4bd8-b851-ba83cd55e9b6)

This is actually macOS's way of telling you that Apple considers that the software is from an untrusted source because it is unsigned. But it's actually very easy to tell it to open the file anyway.

Click on the "Show in Finder" button of this popup window, then right-click on the `libinih.0.dylib` file and select the first option, "Open". Nothing will happen, but the annoying popup window will not show anymore for this file. Now repeat the same procedure for the `libfmt.9.dylib` file and you're done.

Perhaps you'll need to repeat this a few times, as the popup window appearing for one file will block the "Open" popup window for the other file and vice versa. Basically, once there's no warning popup appearing anymore, both files were registered and started.

You may now verify that the multitouch gestures are working on your touchscreen by playing around with the standard macOS multitouch gestures you're used to on your trackpad, but the same gestures now work on the touchscreen as well :-)

These instructions are confirmed working on SL3 and SB3 running macOS Ventura and Sonoma. On macOS Sequoia, the procedure is pretty much similar, but there won't be a "Show in Finder" button in the popup window. To open the dylib files, you'll have to go to the `System Settings` -> `Privacy and Security` -> `Security` section and open the files from there.
</details>

<details>
  <summary>Rotating the display</summary>
  
## Rotating the display
### Rotating the display with the Display Rotation Menu widget
[Display Rotation Menu](https://www.magesw.com/displayrotation/) by Mage Software is a free app designed to quickly rotate the display between Landscape, Portrait, Landscape Flipped or Portrait Flipped right from a menu bar widget. There's also a handy keyboard shortcut to rotate the display back to Landscape: `CTRL-OPTION-COMMAND-0` (as in "zero").

<img width="282" alt="Display Rotation Menu" src="https://github.com/user-attachments/assets/ac058eda-6a75-4979-9f3c-907a8837f07f">

The first time you rotate the display to a portrait orientation, the resolution is set to 1280x1920, which is way too small for the SB3's display. You'll need to head over to the `Displays` tab in the `System Settings` and set the only other available resolution, 640x960, which is quite perfect on our Surface Book 3 in portrait orientation.

However, once the display is in portrait orientation, it is very likely that the menu bar will not be able to show the Display Rotation Menu widget anymore because there's not enough space to display every widget in the narrow portrait-mode menu bar. To fix this, hold down the `Command` key while dragging the Display Rotation Menu widget next to the macOS `Control Center` widget. If there is still not enough space to show the widget, you could also change the size of the clock by disabling the `Show date` and/or `Show the day of the week` items or even change the style of the clock to `Analog` in the `Clock Options` of macOS.

[Download Mage Software's Display Rotation Menu v1.5](https://www.magesw.com/displayrotation/DisplayRotationMenu_1.5.zip)

### Rotating the display with BetterTouchTool
[BetterTouchTool](https://folivora.ai/) by folivora.ai is a great, feature packed app that allows you to customize various input devices on your Mac.

With BetterTouchTool, you could define customised Trackpad/Touchscreen gestures to rotate your Surface Book 3's display. 

You could for instance assign a Four-Finger Double-Tap gesture to the Display Rotation Menu widget's keyboard shortcut `CTRL-OPTION-COMMAND-0` (as in "zero") to switch back to landscape orientation. 

Or you could use BetterTouchTool together with jakehilborn's [displayplacer command line tool](https://github.com/jakehilborn/displayplacer) to define Rotate Left and Rotate Right gestures which would execute Async, non blocking Terminal Commands such as `/usr/local/bin/displayplacer degree:0` for landscape orientation and `/usr/local/bin/displayplacer degree:90` for portrait orientation.

[Download BetterTouchTool](https://folivora.ai/releases/BetterTouchTool.zip) by folivora.ai

[Download displayplacer](https://github.com/jakehilborn/displayplacer/releases/tag/v1.4.0) by jakehilborn
</details>

<details>
  <summary>Enabling the On-Screen Keyboard</summary>
  
## Enabling the On-Screen Keyboard
macOS has a very nice On-Screen Keyboard readily available in the Accessibility Settings. To enable it, navigate to `System Settings -> Accessibility -> Accessibility Keyboard -> Enable`. When you minimize the keyboard, it shrinks down to a small button that can be dragged to a convenient location in a corner of the screen. There are plenty of options to configure the keyboard to your liking.

### Enabling the On-Screen Keyboard on the Lock Screen
Navigate to `System Settings -> Lock Screen -> Accessibility Options -> Accessibility Keyboard -> Enable` to enable the On-Screen Keyboard on the Lock Screen.

### Showing/hiding the On-Screen Keyboard with touchscreen gestures
The most convenient way to show/hide the On-Screen Keyboard when using the Surface Book 3 as a tablet is with a touchscreen gesture. Here's how to set this up: navigate to `System Settings -> Accessibility -> Shortcuts` and uncheck every option but `Accessibility Keyboard`. This enables the keyboard shortcut `OPTION-COMMAND-F5` to show/hide the On-Screen Keyboard. Now use [BetterTouchTool](https://folivora.ai/) to assign this keyboard shortcut to a Trackpad/Touchscreen gesture. 
</details>


<details>
  <summary>Bootloader with UEFI</summary>
  
### Registering OpenCore in Surface Book 3 UEFI via Linux (`efibootmgr`)

Since the Surface Book 3 UEFI settings screen does not have a built-in option to manually add boot entries, you must register OpenCore using `efibootmgr` in **Linux** and then adjust the boot order within the Surface UEFI.

---

### 1. Check the EFI Partition and `OpenCore.efi` Path

First, verify the location of your EFI partition and the bootloader file path in the terminal.

```bash
lsblk -f
```

> [!NOTE]
> *Exercise caution when running terminal commands.*
>

* Typically, a `vfat` (FAT32) partition such as `nvme0n1p1` or `sda1` is mounted at `/boot/efi`.
> * Confirm that the `EFI/OC/OpenCore.efi` file actually exists inside that partition:

```bash
sudo ls -l /boot/efi/EFI/OC/OpenCore.efi
```

> [!NOTE]
> * Exercise caution when running terminal commands.*
>

---

### 2. Add the OpenCore Entry to UEFI (`efibootmgr -c`)

Once you have verified the file, run the following command to register a new OpenCore entry in UEFI.

> [!WARNING]
> The command below assumes your EFI partition is partition 1 (`nvme0n1p1`) on the `/dev/nvme0n1` disk. Modify the disk name and partition number to match what you found in Step 1.
> 

```bash
sudo efibootmgr -c -d /dev/nvme0n1 -p 1 -L "macOS (OpenCore)" -l '\EFI\OC\OpenCore.efi'
```

> [!NOTE]
> *Exercise caution when running terminal commands.*
>

* `-d`: Disk path containing the EFI partition (e.g., `/dev/nvme0n1`)
* `-p`: EFI partition number (e.g., `1` for `nvme0n1p1`)
* `-L`: Display label in the UEFI menu (`"OpenCore"`)
* `-l`: Path to the bootloader inside the EFI partition (must use backslashes `\`)

---

#### 3. Verify Registration and Set Boot Order

1. Run `efibootmgr` again to verify that the `OpenCore` entry and its new 4-digit boot number have been created.

> ```bash
> efibootmgr
> ```

> [!NOTE]
> *Exercise caution when running terminal commands.*
> 

2. Place the newly created OpenCore number (e.g., `0002`) first in the sequence to set it as the default boot option.

```bash
sudo efibootmgr -o 0002,0001
```

> [!NOTE]
> *Exercise caution when running terminal commands.*
> 

3. Reboot and enter the Surface UEFI settings (**Volume Up (+)** + **Power button**), then navigate to **Boot configuration**. You should now see both **OpenCore** and **ubuntu** listed, and you can drag them to reorder the boot priority.

> [!NOTE]
> Surface UEFI sometimes resets or hides manually registered boot entries upon reboot. If OpenCore fails to appear in the Surface UEFI list or keeps resetting after registration, setting `GRUB_DEFAULT` to OpenCore within GRUB remains the most reliable method.

</details>


<details>
  <summary>Related repositories</summary>
  
## Related repositories
* https://github.com/jlempen/Surface-Book-3-OpenCore
* https://github.com/jlempen/Surface-Laptop-3-OpenCore
* https://github.com/jc-bao/surface-laptop3-ventura
* https://github.com/Xiashangning/BigSurface
* https://github.com/Xiashangning/IPTSDaemon
* https://github.com/retropineaple/ForbiddenItlwm
</details>
