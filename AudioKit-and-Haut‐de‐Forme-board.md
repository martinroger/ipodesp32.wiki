The ESP32-WROOM and ESP32-WROVER modules have been transformed in audio-specific modules by Ai-Thinker called the ESP32 A1S. It is now easily found pre-assembled on a nifty audio development board usually called "ESP32 AudioKit", with a few different revisions available on popular Chinese websites.

![ESP32 A1S AudioKit](/img/esp32A1SAudioKit.jpg)

The board is quite well made and is supported by another awesome library called [arduino-audio-driver](https://github.com/pschatzmann/arduino-audio-driver) that integrates perfectly with [AudioTools](https://github.com/pschatzmann/arduino-audio-tools) and [ESP32-A2DP library](https://github.com/pschatzmann/ESP32-A2DP). Two issues remain with the board however : the DCD pin of the onboard CP2102 UART chip is not easily accessible (and not grounded) and the interface itself is sensitive to fluctuations in the 5V supply of the USB, which I have observed to happen, because of how it is wired. 

To remedy those hardware shortcomings, two options exist : 
- Combining an LDO breakout board (5V->3V3, recommended 0.8A output and some ESD protection diodes ) such as [the ones based on the ever popular AMS1117-3V3](https://a.co/d/54oFsbZ) or even some switched break-out 3V3 power supplies, as long as their output voltage is relatively "clean", with a CP2102 or CP2104-based USB-UART breakout board **with accessible DCD pin**. A bit of soldering and/or wires is necessary, [correct connections are available on this wiki page.](https://github.com/martinroger/ipodesp32/wiki/AudioKit---floating-LDO-and-UART-interface)
- Buying/Copying the provided "Haut-de-forme" board (Top-Hat, in French) which essentially integrates a CP2102N UART interface with an LDO in a convenient form factor that mounts quite low on top of the AudioKit board. Full instructions are available on [this wiki page.](https://github.com/martinroger/ipodesp32/wiki/AudioKit-and-Haut%E2%80%90de%E2%80%90Forme-board)

![LDO breakout board](/img/LDOBoard.jpg)

_A common AMS1117 LDO breakout board_

![Haut de forme board](/img/hautDeForme.png)

_A render of the Haut de Forme board_

In any of the scenarios it will be necessary to edit the VID and PID on the UART interface in order for it to be recognized by the car. [Same instructions apply as for the more DIY solution if using a CP2102 or CP2104](https://github.com/martinroger/ipodesp32/wiki/Editing-the-CP210x-VID-and-PID), the instructions for the board based on the CP2102N are a bit different and need to be written up.

To note : there is the possibility of modifying the board itself by uncovering some of the solder mask near the DCD pin of the CP2102 and trying to hand solder a bridge or an enameled wire. It is quite difficult to do as the package is a QFN2x, and issues can still persist if there are inconsistencies in the grounding or if the USB supply on the car is a bit fluctuating, as the UART chip is **not powered from the onboard LDO**. There is no easy palliative for that shortcoming, so it may work inconsistently (in my experience at least).