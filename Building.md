***As of version 0.1.4, the Arduino IDE cannot be used to build Octoduino***. Instead, we have provided multiple build options.

### All platforms
You will need to download [PlatformIO](http://github.com/platformio/platformio) for your platform. If you don't already have it, you will need Python to install PlatformIO.

### Windows
Make sure that both PlatformIO and Python are in your system %PATH%. We have included a Visual Studio project file. Simply open the file and build the project.

### Mac OS X + Linux
You will need to deploy manually using PlatformIO. Navigate to the Octoduino download directory and run `platformio run --target upload --environment %BOARD% --BUILD_FLAGS="-DBUILDPIPE_BNUM=$TRAVIS_BUILD_NUMBER"` replacing **%BOARD%** with the type of Arduino you are deploying to.

If you need help, see the documentation or talk to us on our Gitter channel.

## Setting up

Follow these instructions once you flash over the Octoduino bootloader in the step above.

Now take your SD/microSD card and format it to FAT32. Then copy everything ***IN*** the *~/boot* folder to the card. Now you may add your own code files in the root of the SD card (see the documentation on how to name your files). Due to a limitation of the SDFAT library, your file names must conform to the 8.3 standard. This means that the name of the file may only be 8 characters long, and the extension may only be 3 characters long.

Lastly, create a file at the root of the card called *lang.oct* and inside of it, put `pb`. This tells Octoduino to use the ParseBasic interpreter (the only one available right now).

Now you get to run your program. Insert your SD card into your shield, then attach it to your Arduino. Make sure you have a serial console open and it is set to your Arduinos COM/tty port. Apply power and you should see your program execute. If you hit a bug, be sure to file an issue on GitHub with your system details.
