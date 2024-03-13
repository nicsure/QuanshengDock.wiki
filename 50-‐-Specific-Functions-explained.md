# What's all included in the Q-Dock program

## Features
- Enhanced preset/channel scanner
- Hardware level VFO (experimental)
- Enhanced LCD display cloning. Font and color selection.
- Channel Editor with ability to adjust multiple channels simultaneously. [See video](https://youtu.be/F-0XeIchMQg?t=65)
- RepeaterBook Integration
- Spectrum Analyzer with monitor mode
- Waterfall display
- Audio passthrough

## Recent Changes 
- Microphone level indicator bar (must be activated in Settings)
- Added microphone level boost on passthrough up to 10x amplification
- VOX (in XVFO)
- Logging received frequency (in CSV-format)
- Various Keyboard shortcuts added
- Reordering of channels in a scan list
- Scanner windows now follow LCD colour settings
- CAT Control via real or virtual serial port (currently only frequency adjustment)
- Connect to a networked radio hosted via QDNH
- DTMF decoding implemented
- Messenger
- XVFO CW Mode
- CHIRP Fix
- Preset selector wheel
- Watch and Respond feature
- Multiple VFOs A, B, C and D added
- Mouse wheel changes XVFO freq by set step when pointer is over jog wheel.
- Individual digit adjustment with mouse wheel
- XVFO Scanner facelift
- XVFO preset scanner (very early design, functional but ugly. Just like me). 
- Fixed two erroneous DCS codes
- Added Ultra Wide and Ultra Low bandwidth settings, not sure how useful they'll be though. (XVFO)
- Fixed bug in channel editor preventing entry of negative offset frequency.
- Auto Squelch (XVFO).
- Channel import to XVFO Presets.
- Mic Gain (XVFO).
- RX CTCSS/DCS Implemented (XVFO).
- XVFO TX implemented as well as other features. [See video](https://www.youtube.com/watch?v=yiDKJ1loVbg)

# Multiple Radios on the same PC
* Supply config file name in command line to allow multi instance (control more than 1 radio)
* See the video, for instructions (_press picture_) 

[<img width="270" src="https://github.com/nicsure/QuanshengDock/assets/148579604/3206761c-9d51-418f-b7e8-2527c63dd574" hspace="40" >](https://www.youtube.com/watch?v=c0sFIm8gHmw)

# XVFO functions

## 4 VFO's
* The XVFO now has 4 distinct VFOs, `A`, `B`, `C` and `D`. 
* Swap between these with the `VFO` button or with the `Tab` key on the keyboard. 
* _**Watch and Respond**_ mode is also available with these.

## RANGE memory channel
XVFO channels can now define _**a range of frequencies**_ for the scanner. To do this:

<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/84d127a7-d82d-4ab2-aa53-011b3c624f6a)" hspace="30" >

* Create a channel with a split frequency, the RX frequency is the start of the range, the TX frequency is the end
* It will scan through the range in steps defined by whatever the step is set to.
* When saving the channel save it with a name that starts with `RANGE` (must be UPPER CASE)
* Scanning of Multiple RANGE(s) also works.
<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/252ca909-00d5-4595-8eee-e644005e7f67)" hspace="30" >

### Scanning RANGE(s) Extended configuration 
* Define the memory channels per band, with "RANGE" at beginning of channelname.
* Add those memory channels to an XVFO setting. This example `ALL RANGE(s)`
<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/8ca1b6b6-fda9-4469-b263-8e28e05228c3)" hspace="30" >

* Start `Scan` in and enjoy ;-)
<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/5fbb769c-ac9f-4fe8-a539-3e703850d4c9)" hspace="30" >

### Better bar-graph plotting for scan RANGEs.
_and also:_ **Monitor message in scan window now displays the actual frequency being monitored in a RANGE.**

That looks like this 

<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/34ccfdbc-3460-48db-8cd2-f48d758d951c)" hspace="30" >

But have a LOOK at THIS .... it all works 

<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/a0ea0692-e4e3-4d19-b9c0-3b898abbb130)" hspace="30" >

## AGC or RF-gain adjustable
* AGC is the normal mode , `RF Gain` overrides it
* When the RF Gain button is lit, the AGC is disabled and the specific gain represented by the position of the slider is applied
<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/d59bc32a-44a4-4359-9013-4c81abde40ba)" hspace="30" >

## DTMF decoding
<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/2631ac5b-69c2-4f44-b1e3-c7222a6100b5)" hspace="30" >

## Unlock TX
* Bij default TX is locked (see panel-key in red circle).
   * When mouse clicking on PTT button, a window that inform's that "you have to unlock TX"

<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/e96b1034-12f4-48fe-ad63-ece246bc792e)" hspace="30" >

##  Keyboard key-assignment
- `A B C D` select distinct VFO: A, B, C or D
- `Tab` swap between the _**VFO's**_. Or use `VFO` on the screen
- `PgUp` and `PgDown` selecting/change presets/channels. Or use `lower rotary encoder` on the screen 
- `Q` toggle _**squelch**_ open/close 
- `S` toggle _**squelch setting**_ (SQ-1 ..- 4 or -R) (Same function as clicking the button)
- `W` _**bandwidth**_
- `F` FM _**Wide/Narrow**_ toggle; _quick select_ to _Modulation FM_ and toggle _Bandwith FM-Wide/Narrow_
- `G` _**Mic**_ gain
- `T` pressed during transmit (PTT active), sends 1 second _**1750Hz tone**_
- `M` _**modulation**_ toggle _RX-mode_ (TX-mode is always FM)
   * FM
   * AM (No TX)
   * USB
   * BYP (_just for test_)
   * RAW (_just for test_)
   * CW1 (TX carrrier only, no audio, squelch open)
   * CW2 (TX with Tone)
- `P` for vary _**Power**_
- `.` `,` or `*`  decimal separator
- `Numbers` and `.` for entering frequency
- `Case DTMF` key `0..9  A..D * #` _**starts TX temporarily**_ and generates the corresponding _**DTMF tone**_ 
- `ENTER` accept (possible) entered numbers
- `BACKSPACE` and `-` (_Numeric keypad_) delete entered _numbers_ "." or "*" 
- `Arrow` change VFO frequency
- `Space` is assigned to _PTT_ (and will _Stop_ scanning)
   * When **_TX is NOT enabled_**, there is **_NO reaction_** (like pressing _PTT gives popup_)
   * During an XVFO scan, it toggles _Pause_ and _Continue_ the scan

<img width="350" src="https://github.com/nicsure/QuanshengDock/assets/148579604/0b4678dc-2813-4112-b90e-61cba647fdb7)" hspace="65" >

- `Esc` stops scanning

## Logging received frequency (in CSV-format)

* Can be activated in Settings. 

<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/6460c57f-a9ec-4d68-9a7e-b8b545def5aa)" hspace="30" >

* A unique file (in CSV-format) is created in the directory ...Documents\QuanshengDock\scanlogs, with the extension .CSV

* After closing Q-dock, the file can be inserted into Excel for analysis

<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/26c26c86-dd5d-4964-84e7-3416fee6f8da)" hspace="30" >

* A date, B time, C RX frequency, D modulation, E signal strength, F Channel name, G Duration

## VOX
* When VOX activates the PTT, the TX turns RED and the VOX letters turn BLUE
<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/7d2aefd2-d410-4021-b7c0-74991d7c8849)" hspace="30" >

* VOX Sensitivity can be controlled in Settings
<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/0efac558-34b0-45b1-a7ce-b9c6c05904c4)" hspace="30" >

## Microphone boost & level indicator bar (On Passthrough) 

<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/d2b3cd47-03f4-4ac7-8a42-0ac40ce8ca2e)" hspace="30" >

* Must be activated in _Settings_

* Only works with _Passthrough ON_. That's what it takes the data from

* Must be adjusted yourself, with _Microphone Boost_ 
   * boosts on passthrough up to 10x amplification

<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/4ff31e1d-51c7-432f-b15c-a1587ea4a7e9)" hspace="30" >

* Then should look like this

<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/0d7635a9-282a-4c3c-b949-541bf80c0bfd)" hspace="30" >

## TX on FM only 
When SET (default) NO TX when PTT-button is pressed and MODE is not FM, CW1 or CW2
   * For testing purposes it is possible to disable this setting. 
   * Radio only can TX in FM-mode
   * **BEWARE when UNSET**: Transmitting (mode FM) on AIR-band frequencies (mode AM) is possible !

<img width="450" src="https://github.com/nicsure/QuanshengDock/assets/148579604/780c32f4-15ea-4fe7-aef0-ec429c73b91b)" hspace="30" >

## EXIT - wait 5 seconds
When `EXIT` is pressed, XVFO Q-Dock returns to the main screen (Normal mode).
The screen does not respond to keys (e.g. PTT) for the first 5 seconds. 
   * This delay is necessary because the radio and the Q-Dock program must first synchronize the initialization properly.
   * The delay also occurs when Q-dock is started.

## Messenger
* Select the `Messenger` button and this screen will appear

<img width="270" src="https://github.com/nicsure/QuanshengDock/assets/148579604/030d1a8b-55cd-469e-b9ed-6423ff85f6eb)" hspace="30" >

* You can determine the `Callsign` in Settings

# Features are explained in videos

The best thing you can do now is [watch this video explaining the XVFO-basics](https://www.youtube.com/watch?v=0osEyeROTGc)

More specific XVFO functions are explained and demonstrated in separate videos

[See page 80 - All the videos](https://github.com/nicsure/QuanshengDock/wiki/80-%E2%80%90-Reviews-on-Youtube)

