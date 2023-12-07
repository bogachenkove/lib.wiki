### Setting the keyboard layout and font

_The default console keymap is US. You can view the list of available layouts using the command:_<br>

`# localectl list-keymaps`

As an example, here is the setting for the Russian language using the command:<br>

`# loadkeys ru`

**Use <kbd>Ctrl</kbd>+<kbd>Shift</kbd> to switch between English and Russian layouts.**

To display Cyrillic characters correctly, you need to select a suitable console font.<br>Console fonts are located in the **`/usr/share/kbd/consolefonts/`** directory and can be selected in the same way using the `setfont` command without specifying the full path and extension.<br>For example, to download a standard size font with Russian letters, do:

`# setfont cyr-sun16`

Adding the Russian language to the installation system:<br>

In the **`/etc/locale.gen`** file, uncomment (remove `#` at the beginning) the **`#ru_RU.UTF-8 UTF-8`** line.<br>Use the `nano` text editor to edit this file:

`# nano /etc/locale.gen`

To update the current language settings, run the following commands:<br>

`# locale-gen`<br>`# export LANG=ru_RU.UTF-8`

### Network configuration

_Having an Internet connection is a prerequisite for installing ArchLinux._<br>To set up a network connection in a live environment, follow the steps below:
* Make sure your network interface is detected and enabled, e.g. with `ip-link` command.<br>`# ip link`
* Connect to the network: 
  * Ethernet — plug in the cable.
  * Wireless connection — `wifi-menu` or `iwctl` commands.
* Ping any domain.<br>`ping -c 3 1.1.1.1`

### Disk partitioning

When recognized by the live system, disks are assigned to a block device such as **`/dev/sda`**, **`/dev/nvme0n1`** or **`/dev/mmcblk0`**. To identify these devices, use `lsblk` or `fdisk`.

`# fdisk -l` or `# lsblk -f`

Results ending in `rom`, `loop` or `airoot` may be ignored. mmcblk* devices ending in rpbm, boot0 and boot1 can be ignored.