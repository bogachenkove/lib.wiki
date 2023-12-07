### Setting the keyboard layout and font

_The default console keymap is US. You can view the list of available layouts using the command:_<br>

`# localectl list-keymaps`

As an example, here is the setting for the Russian language using the command:<br>

`# loadkeys ru`

**Use <kbd>Ctrl</kbd>+<kbd>Shift</kbd> to switch between English and Russian layouts.**

To display Cyrillic characters correctly, you need to select a suitable console font.<br>Console fonts are located in the `/usr/share/kbd/consolefonts/` directory and can be selected in the same way using the `setfont` command without specifying the full path and extension.<br>For example, to download a standard size font with Russian letters, do:

`# setfont cyr-sun16`

