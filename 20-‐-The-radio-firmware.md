The radio firmware is based on EGZumer firmware with customized functions.

The radio _continuously listens to commands_ via the programming cable and _responds and continuously transmits the status_ such as the screen information.

You will need to program the radio with the accompanying firmware found [here ](https://github.com/nicsure/quansheng-dock-fw/releases)

*******************************

## Make an eeprom-backup (once)

Just to be sure.

> [!IMPORTANT]
> ### First: Did you make two backups from the EEPROM ?

Make this backup (once) of your radio, with [k5prog-win](https://github.com/OneOfEleven/k5prog-win) in two steps.

1. Read Configuration. And save the file.
1. Read Calibration. And save the file.

     ![Make-A-Eeprom-Backup-With-K5prog](https://github.com/nicsure/QuanshengDock/assets/148579604/3110c519-0748-4f8c-99b7-2e3a3f41446d)

 3. **Step 1 and 2 ready ?** _Now you can continue ...._

> ### Second: Use Chirp ([EGZUMER version](https://github.com/egzumer/uvk5-chirp-driver)) and make backup of the(original) channellist

<br> 

## Installation Video
First watch this video ( _until timestamp 3:45_ )

[<img width="350" src="https://github.com/nicsure/QuanshengDock/assets/148579604/1a53db13-c824-4540-80e6-0c7bee1efa6c" hspace="40" >](https://www.youtube.com/watch?v=hpqNe5n4Kmo)

## Flash the latest firmware release

Flashing firmware is possible with a separate program, but can now be done much more easily from your web browser (Only Chromium based browsers such as Chrome, Edge, Opera).

* Use a Baofeng/Kenwood-like USB-2-Serial-cable and connect it to your computer.

* Switch off UV-K5

* Put the UV-K5 into programming mode (press and hold the `PTT` button and _turn on_ the UV-K5, check that the _white flashlight_ lights up).

* Then press the programming cable _firmly_ into the radio

* Just goto the page with official released [firmware releases](https://github.com/nicsure/quansheng-dock-fw/releases) and download the latest and flash it your way, or ...

* Use this [section in de README.md "Modified firmware forked from"](https://github.com/nicsure/quansheng-dock-fw#modified-firmware-forked-from-httpsgithubcomegzumeruv-k5-firmware-custom) 

    * Press (there) the text 🗲FLASH WITH A BROWSER🗲 (Chromium based browsers only). Thanks go to egzumer for providing this tool.

[<img width="650" src="https://github.com/nicsure/QuanshengDock/assets/148579604/9c75d1cb-4dec-4d4e-98a4-eb1968dfdc14" hspace="60" >](https://github.com/nicsure/quansheng-dock-fw#modified-firmware-forked-from-httpsgithubcomegzumeruv-k5-firmware-custom)

   * Continue with

<img width="650" src="https://github.com/nicsure/QuanshengDock/assets/148579604/8357e6eb-8ac9-4541-95af-fcb7eb18569e" hspace="30" >

   * Press **Flash firmware** and a screen pops-up.
   * **Select** _the Com-port_ where the programming-interface is connected.

<img width="350" src="https://github.com/nicsure/QuanshengDock/assets/148579604/5cb791cb-5967-4d8b-9fb4-59f6a0c0a53f" hspace="30" >

* Press **Connect** and the firmware programming starts (White LED starts flashing) and view the progress in the browser-screen
* Just wait ... until

  ![Flash 100](https://github.com/nicsure/QuanshengDock/assets/148579604/870a27b3-5485-45d6-ac48-81546d3ab07a)

* When finished, disconnect the programming interface 

* Now you can continue with next chapters ..

    * [30 ‐ Connection between radio and PC](https://github.com/nicsure/QuanshengDock/wiki/30-%E2%80%90-Connection-between-radio-and-PC)

       and

    * [40 ‐ QS‐Dock program on PC](https://github.com/nicsure/QuanshengDock/wiki/40-%E2%80%90-QS%E2%80%90Dock-program-on-PC)

