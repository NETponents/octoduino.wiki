When you build Octoduino, you have several options as to what features you would like to include. This is very useful if you have a low-memory device such as an UNO. If you are using PlatformIO, use the **build_flags** option when building like this `-D IO_LOG_SD`.

# Core
#### CORE_STACK
Allows a call stack to be used for easier debugging. Note that this may use a lot of memory when opening a new PB file.

#IO
## Logging
#### IO_LOG_LCD
Allows a Hitachi HD44780 or compatible LCD display to be hooked up for output.

Notes:
- There is a bug where if an LCD update takes place during an SD read, hardware failure occurs.

#### IO_LOG_SERIAL
This is turned on by default and cannot be turned off.

#### IO_LOG_SD
Adds SD logging to the output stream.