This repository is built around a **Platformio project and VSCode**, which allows automatic pulling of the right libraries, at the right version, from the right places, and good auto-configuration based on a couple build flags.

# For those who know

For the recommended hardware configuration, the simplest is to **clone this repository**, open it in Platformio (in VS Code for instance), connect the ESP32 board (without the DAC or the USB-Serial interface) and flash it like any other ESP32 bit of software.

For more exotic configurations, the build flags may need to be updated and the *main.cpp* file may also require some fiddling. I may provide some pre-made configurations in the future.

Please be aware that it is not possible to flash using the UART with the modified PID and VID, because it will not be recognised properly.

# For those who do not know

First start by installing [Visual Studio Code](https://code.visualstudio.com/) and from within its Extensions interface, [PlatformIo IDE](https://platformio.org/).
Once they are both installed, download [the latest release](https://github.com/martinroger/ipodesp32/releases/latest) or clone the repository on your computer.
Unzip the release file and from within the folder, right-click and choose "Open with Code" as shown below.

![Open with Code](https://github.com/martinroger/ipodesp32/blob/main/img/openWithCode.png)

The PlatformIO extension should automatically recognize and configure the project (which might take a few minutes). Once it is ready, select the build configuration you need ([more info here](https://github.com/martinroger/ipodesp32/wiki/Flashing-the-firmware) ) and hit the "Build and Upload" arrow in the bottom bar, after connecting your NodeMCU32S board to the computer and letting it install the drivers.

![Build and Upload](https://github.com/martinroger/ipodesp32/blob/main/img/selectAndUpload.png)

VS Code should automatically find the target board and upload the software to it. After this, disconnect it, remount/reconnect as below, and look over Bluetooth for iPodEsp or MiniPod.