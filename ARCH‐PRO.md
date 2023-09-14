[Tutoriel](https://wiki.seeedstudio.com/Arch_Pro/)


Mise a jour Firmware

[LAST FIRMWARE](https://developer.mbed.org/media/uploads/yihui/lpc11u35_lpc1768_if_mbed_20150128.bin)

To update:

    A Windows or Linux computer is needed.
    Download the latest firmware.
    Press and hold the Arch Pro’s BUTTON and power it ON.
    A disk named MBED LOADER will appear.
    Drag-n-drop the downloaded firmware into the disk.
    That must be the loader is down, you can upgrade this way.

SI marche pas essayer cela

So after trying several times to upgrade the firmware without success, here’s what I did to solve the problem:

    Connect the test point BOOT to GROUND while connecting the board to the computer
    A drive named CRP DISABLED appeared. I typed this command : sudo dd if=/path/to/new/firmware/0253_lpc11u35_archpro_0x0000.bin of=/path/to/old/firmware/CRP\ DISABLD/firmware.bin conv=notrunc
    I unplugged the board
    I restarted my computer and now it works

