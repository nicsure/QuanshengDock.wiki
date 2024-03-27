The radio firmware is based on EGZumer firmware with customized functions. 

The radio _continuously listens to commands_ via the programming cable and _responds and continuously transmits the status_ such as the screen information.

You will need to program the radio with the accompanying firmware found [here ](https://github.com/nicsure/quansheng-dock-fw/releases)

> [!NOTE] 
> - To free space for Q-Dock the _**Spectrum analyzer**_ _is removed_ from the firmware
> 
> - Press the programming cable _firmly_ into the radio. This is an example where this is NOT the case
>

<img width="350" src="https://github.com/nicsure/QuanshengDock/assets/148579604/0d8cc503-1c6d-4576-9925-4a90d4b3ada0" hspace="40" >

*******************************

# Make an eeprom-backup (once)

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

# Installation Video
First watch this video ( _until timestamp 3:45_ )

[<img width="350" src="https://github.com/nicsure/QuanshengDock/assets/148579604/1a53db13-c824-4540-80e6-0c7bee1efa6c" hspace="40" >](https://www.youtube.com/watch?v=hpqNe5n4Kmo)

# Flash the latest firmware release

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

<br>

# Radio Menu
The radio can also be used disconnected from the PC. That is why it is useful to have this overview of the menu items.

## Menu operation

The menu can be accessed with the `M` button (_short press_).

Once in the main menu, the menu items will be displayed on the left-hand side of the screen. The currently selected menu item will be highlighted and current value for that menu item will be shown on the right. Also, at the bottom left side a number of the menu item will be shown, ranging from 01 to the highest number.

To find the menu item to access, the `UP/DOWN` arrow keys may be used, or the _**menu item number**_ (see lists below) may be entered on the numeric keypad. For instance, to access the `Demodu` - **demodulator mode**  a number 14 can be entered on the keypad.

Once the desired menu item is highlighted, pressing the `M`enu key will enter into that menu item.

Once the menu item is selected, pressing the up and down arrow keys will adjust the setting for that menu item. To confirm the selection, press the `M`enu key. To cancel the selection, press the `EXIT` key.

## Main menu

The number in front of the menu-item-description is an **_menu item number_** that can be used for quick selection.
1. `Step` - step of the frequency (in kHz), up/down buttons change frequency by this value, also you can only set a frequency that is multiple of this value. 2.50/5/6.25/10.00/12.50/25.00/8.33 are the steps that can be set by programming software, all other steps are extension from standard software, and can only be selected from this menu entry.
1. `TxPwr` - radio output power (LOW/MID/HIGH)
1. `RxDCS` - receiver Digital-Coded Squelch, if you enable this, squelch will only unlock if this code is being received. You can start a DCS/CTCSS scan while you are in this menu option by pressing `* SCAN` button
1. `RxCTCS` - receiver Continuous Tone-Coded Squelch System, squelch will only unlock if this code is being received. You can start a DCS/CTCSS scan while you are in this menu option by pressing `* SCAN` button
1. `TxDCS` - transmitter Digital-Coded Squelch, radio will send given code while transmitting
1. `TxCTCS` - transmitter Continuous Tone-Coded Squelch System, radio will send given code while transmitting
1. `TxODir` - transmitter frequency offset direction
1. `TxOffs` - transmitter frequency offset value
1. `W/N` - bandwidth used by transceiver
   * WIDE - 25kHz
   * NARROW - 12.5kHz
1. `Scramb` - scrambler, distorts the audio so it would be harder to understand for other listeners, if two radios use the same setting they can communicate
1. `BusyCL` - busy channel lockout, blocks radio from transmitting because signal is being received (with **BUSY** on screen while PTT is pressed)
1. `Compnd` - compander (compressor/expander), allows signals with a large dynamic range to be transmitted over facilities that have a smaller dynamic range capability, improves audio quality, both radios should use this option
1. `Demodu` - demodulator mode, default is FM, AM/USB can be used for listening only
1. `ScAdd1` - add channel to scan list 1
1. `ScAdd2` - add channel to scan list 2
1. `ChSave` - save current setting to a memory channel
1. `ChDele` - delete memory channel
1. `ChName` - modify memory channel name
1. `SList` - selects which channel is used by memory channel scanner
1. `SList1` - channels assigned to scan list 1
1. `SList2` - channels assigned to scan list 2
1. `ScnRev` - scan resume mode
   * CARRIER - resume scan after signal disappears
   * TIMEOUT - resume scan after 5 seconds pause
   * STOP - after receiving a signal, stop the scan
1. `F1Shrt` - side button 1 short press function
1. `F1Long` - side button 1 long press function
1. `F2Shrt` - side button 2 short press function
1. `F2Long` - side button 2 long press function
1. `M Long` - menu button long press function
1. `KeyLck` - auto keypad lock option
1. `TxTOut` - max transmission time limit
1. `BatSav` - battery save option, the rate between active time and sleep time (OFF/1:1/1:2/1:3/1:4)
1. `Mic` - microphone sensitivity (+1.1dB .. +15.1dB)
1. `MicBar` - microphone bar that appears while transmitting
1. `ChDisp` - channel display style (Name + Freq or Number)
1. `POnMsg` - power on message
1. `BatTxt` - additional battery value on the status bar in % or V(oltage)
1. `BackLt` - backlight duration  (OFF/ON/configured Time)
1. `BLMin` - minimal backlight brightness, when the screen backlight turns OFF it will go dim to this value
2. `BLMax` - maximal backlight brightness, when the screen backlight turns ON it will turn bright to this value
1. `BltTRX` - backlight activation on TX or RX
1. `Beep` - keypad press beep sound
1. `Roger` - roger beep at the end of transmission (OFF/ROGER/MDC1200)
1. `STE` - squelch tail eliminator, eliminates noise at the end of a transmission
1. `RP STE` - repeater squelch tail eliminator
1. `1 Call` - one key call channel, lets you quickly switch to the channel with `9 Call` button
1. `ANI ID` - DTMF communication radio ID
1. `UPCode` - DTMF code that is sent at the beginning of transmission
1. `DWCode` - DTMF code that is sent at the end of a transmission
1. `PTT ID` - sets if `UPCode` and/or `DWCode` should be transmitted
1. `D ST` - DTMF side tone switch, lets you hear transmitted tones in the radio speaker
1. `D Resp` - DTMF decoding response 
   * DO NOTHING: do nothing
   * RING - Local ringing
   * REPLY - reply response
   * BOTH - local ringing + reply response
1. `D Hold` - DTMF auto reset time
1. `D Prel` - DTMF pre-load time
1. `D Decd` - enables DTMF decoder
1. `D List` - list of DTMF constacts
1. `D Live` - displays DTMF codes received by radio in the middle of the screen
1. `AM Fix` - activates autogain AM fix function
1. `VOX` - voice TX activation sensitivity level VOX Setting (OFF/1 .. 10)
1. `BatVol` - battery voltage and percentage
1. `RxMode` - sets how how the upper and lower frequency is used
   * MAIN ONLY - always transmits and listens on the main frequency (NO extra characters on screen)
   * DUAL RX RESPOND - listens to both frequencies, if signal is received on the secondary frequency it locks to it for a couple of seconds so you can respond to the call (**`DWR`** on screen)
   * CROSS BAND - always transmits on the MAIN/primary and listens on the secondary frequency (**`XB`** on screen)
   * MAIN TX DUAL RX - always transmits on the primary, listens to both (**`DW`** on screen)
>    Explanation of how these modes function
>    * The main channel is marked `►` and with PTT active `►TX`
>    * A receiving channel is marked `RX` as soon as a signal is received. Other VFO/channel is blocked from RX.
>    * With DUAL RX RESPOND, the secondary VFO/channel is marked `>` as temporarily the main channel when something is received there. 
>    * If nothing is received after a timer of 4 seconds (`><` on screen), that status will expire.
60. `Remote` - control [communication between radio and PC](https://github.com/nicsure/QuanshengDock/wiki/30-%E2%80%90-Connection-between-radio-and-PC) (On/Off and default ON at power-up) 
1. `Sql` - squelch sensitivity level (0=OFF/1 .. 9)

### Tip
Set **33.`ChDisp`-channel display** style which can be set to `name + frequency`

## Hidden menu

Hidden menu is activated by holding `PTT` + `SIDE BUTTON 1` while turning on the radio and than Release All Keys.

The number in front of the menu-item-description is an **_menu item number_** that can be used for quick selection.

62. `F Lock` - sets the TX frequency band plan. 
    * DEFAULT+ (137-174, 400-470) - allows TX on default bands, plus options `Tx 200`, `Tx 350`, `Tx 500`
    * FCC HAM (144-148, 420-450)
    * CE HAM (144-146, 430-440)
    * GB HAM (144-148, 430-440)
    * (137-174, 400-430)
    * (137-174, 400-438)
    * DISABLE ALL - disables TX on all frequencies
    * UNLOCK ALL - enables TX on all bands (it has additional lock, read a wiki on [how to turn that on](https://github.com/nicsure/QuanshengDock/wiki/20-%E2%80%90-The-radio-firmware#tx-on-all-bands))
1. `Tx 200` - enables TX on 200MHz
1. `Tx 350` - enables TX on 350MHz
1. `Tx 500` - enables TX on 500MHz
1. `350 En` - enables RX on 350MHz
1. `ScraEn` - enables scrambler function
1. `BatCal` - battery calibration, measure the voltage on the back of the radio, and adjust the value in the menu accordingly
1. `BatTyp` - battery type, 1600mAh and 2200mAh battery has very different discharge curve, this is used to calculate battery level percentage
1. `Reset` - resets radio configuration settings
   * VFO - removes only channel settings
   * ALL - resets all radio settings

## TX on all bands

### Warning

**This modification is UNTESTED and is for RESEARCH PURPOSES ONLY, to explore the capabilities of the device and its chipset. DO NOT transmit on illegal frequencies. DO use a dummy load. The author(s) and contributor(s) of this repository are NOT liable for any damages, litigation, or other consequences of the misuse of this research firmware and do not accept any culpability. By installing any firmware from this repository, you accept full responsibility for any consequences that may arise and waive the right to pursue legal action against the author(s).**

This option won't give you ability to transmit in any other modulation than FM, this is a hardware limitation. Switching to AM or SSB only switches AF audio output mode of a RF IC. It doesn't switch the whole IC into AM/SSB mode. This is for listening only. This firmware is also built with additional lock that blocks TX when AM or SSB is on.

As an example against using this for actual communications, consider the following chart for transmission power for a transmission at 27.254MHz:


<img width="650" src="https://github.com/nicsure/QuanshengDock/assets/148579604/9a25e8a3-c96a-4f71-af76-8cd732e6758b" hspace="20" >

- 27.254MHz -> **228 microwatts**
- 54 Mhz -> 2.4 milliwatts
- 81 Mhz -> 230 milliwatts
- 109 Mhz -> 558 milliwatts
- 136 Mhz -> 412 milliwatts
- 163 Mhz -> 122 milliwatts
- 190 Mhz -> 14.8 milliwatts
- 218 Mhz -> 2 milliwatts
- And finally, on 245 Mhz -> 2.6 milliwatts.

CREDITS: https://github.com/Tunas1337/UV-K5-Modded-Firmwares#even-bigger-warning

### How to unlock TX on all bands

1. Go to [hidden menu](https://github.com/nicsure/QuanshengDock/wiki/20-%E2%80%90-The-radio-firmware#hidden-menu)
1. Enter menu `F-Lock`
1. Choose option `UNLOCK ALL`
1. Repeat steps 2-3 10 times. Do it carefully, if you confirm any other option in the process counter will get zeroed and you will have to repeat that 10 times more.

