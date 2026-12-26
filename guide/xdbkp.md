# Dualboot instructions (DualbootKernelPatcher)
> There are two methods listed below, the first one requires root, the second one does not. Use whichever method suits you the most, as they both do the same.

## Prerequisites (method 1: root required)
- [WOA Helper app](https://github.com/n00b69/woa-helper/releases/tag/APK)

### Setup - Android
- Download and install the **WOA Helper** app, then open it and grant it root access.
- Open **WOA Toolbox**, then press the **DUALBOOT KERNEL PATCHER** button.
- Wait for it to finish, then reboot your device.

#### Booting into Windows
- Press and hold the **assistant button** and reboot (or turn on) your device. <--- LG


#### Booting into Android
- Reboot (or turn on) your device while not holding or pressing the **assistant button**.

## Finished!


## Prerequisites (method 2: no root required)
- [Modified recovery](https://github.com/n00b69/woa-mh2lm/releases/download/Files/modded-twrp-g8x.img)

- [Magiskboot](https://github.com/erdilS/Port-Windows-11-Xiaomi-Pad-5/releases/download/1.0/magiskboot.exe)

- [DualBoot Kernel Patcher](https://github.com/erdilS/Port-Windows-11-Xiaomi-Pad-5/releases/download/1.0/DualBootKernelPatcher.zip)

- [mh2lm.fd file](https://github.com/n00b69/woa-mh2lm/releases/download/Files/mh2lm.fd)

### Opening CMD as an administrator
> Download **platform-tools** and extract the folder somewhere, then open CMD (command prompt, not PowerShell) as an **administrator**.
>
> Keep this window open and use it throughout the entire guide, do not close it.
> 
> Replace `path\to\platform-tools` with the actual path to the platform-tools folder, for example **C:\platform-tools**.
```cmd
cd path\to\platform-tools
```

### Entering fastboot mode
- Run `adb reboot bootloader` while booted into Android or a potentially already installed custom recovery.
or
- Hold the **volume down** while your device is powered off, then plug a USB cable into it.

### Boot into the modified recovery
- Download the **modified recovery image**.
> Replace `path\to\modified-recovery.img` with the actual path to the modified recovery image.

```cmd
fastboot boot path\to\modified-recovery.img
```

### Backing up your boot image
> This will back up your boot image in the currently selected **platform-tools** directory.
```cmd
adb pull /dev/block/by-name/boot_a boot.img
```

### Setting up required files
- Download **magiskboot.exe** and move it into the `platform-tools` folder.
- Download **DualBootKernelPatcher.zip** and extract the **DualBootKernelPatcher** folder into the `platform-tools` folder.
- Download **mh2lm.fd** and move it into the `platform-tools` folder.

### Unpacking your boot image
> Make sure **boot.img** is in the `platform-tools` folder.
```cmd
magiskboot unpack boot.img
```

### Patching your boot image
```cmd
DualBootKernelPatcher\bin\Windows\DualBootKernelPatcher-x86_64.exe kernel mh2lm.fd output DualBootKernelPatcher\Config\DualBoot.Sm8150.cfg DualBootKernelPatcher\ShellCode\ShellCode.Mh2lm.bin
```

### Renaming the kernel file
- Delete or rename the **kernel** file in the `platform-tools` folder, then rename the **output** file to `kernel`

### Repacking your boot image
> This will repack your patched boot image into a new file called **new_boot.img**
```cmd
magiskboot repack boot.img
```

### Reboot back into fastboot mode
```cmd
adb reboot bootloader
```

### Flashing the patched boot image
> Replace `path\to\new_boot.img` with the actual path of the image
```cmd
fastboot flash boot path\to\new_boot.img
```

### Reboot your device
```cmd
fastboot reboot
```

#### Booting into Windows
- Press and hold the **assistant button** and reboot (or turn on) your device.

#### Booting into Android
- Reboot (or turn on) your device while not holding or pressing the **assistant button**.

## Finished!

















