# Uninstalling Windows

## Prerequisites
- [Android Platform Tools](https://developer.android.com/studio/releases/platform-tools)

- [Modified recovery](https://github.com/n00b69/woa-mh2lm5g/releases/download/Files/modded-twrp-g8x.img)


### Switch to Android
> Or your device will not boot into Android after uninstalling Windows
- Run the **Switch to Android** or **Android** shortcut on your desktop, or flash a **boot.img** backup in fastboot/recovery.

### Entering fastboot mode
- Run `adb reboot bootloader` while booted into Android or a potentially already installed custom recovery.
or
- Hold the **volume down** while your device is powered off, then plug a USB cable into it.

### Boot into the modified recovery
- > Delete second part of the first line if only 1 recovery is present (e.g vayu)
- Download the **modified recovery image**. If there are multiple files available, select the one for your Android version / ROM.
> Replace `path\to\modified-recovery.img` with the actual path to the modified recovery image.

> [!Note]
> If there are any spaces in your path, put the path between quotation marks (or change the path altogether) like so: `fastboot boot "path with spaces\to\modified-recovery.img"`
>
> Remember this advice and use it later in the guide if necessary, as it will not be repeated.
```cmd
fastboot boot path\to\modified-recovery.img
```

### Opening a shell
```cmd
adb shell
```

### Opening parted
```cmd
parted /dev/block/sda
```

### Printing the current partition table
> This will display a list of partitions on your device. 
```cmd
print
``` 

### Delete Windows Partition
> Use `print` to make sure that partition **28** is `win`
```cmd
rm 28
``` 

### Delete ESP Partition
> Use `print` to make sure that partition **27** is `esp`
```cmd
rm 27
``` 

### Resize userdata Partition
> Use `print` to make sure that partition **26** is `userdata`
>
> These are two different commands, run them seperately
```cmd
resizepart 26
```
```cmd
-0MB
``` 

### Exit parted
```cmd
quit
``` 

### Formatting data
- Format all data in recovery, or Android will likely not boot.
- ( Go to Wipe > Format data > type yes ) 
- If this does not work, boot into fastboot using `adb reboot bootloader` and format your data using the `fastboot -w` command.

### Check if Android starts
- Restart the phone, and see if Android still works.

##### Finished!






