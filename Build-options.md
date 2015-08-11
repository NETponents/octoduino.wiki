When you build Octoduino, you have several options as to what features you would like to include. If you are using PlatformIO, use the **build_flags** option when building like this `-D IO_LOG_SD`.

### IO_LOG_SD
Adds SD logging to the output stream.

### IO_LOG_LCD
Allows a Hitachi HD44780 or compatible LCD display to be hooked up for output.

Notes:
- There is a bug where if an LCD update takes place during an SD read, hardware failure occurs.

### IO_LOG_SERIAL
This is turned on by default and cannot be turned off.