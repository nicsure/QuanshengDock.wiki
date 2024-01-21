The functionality of Dock will be explained here

# Introduction

A [WFP Windows app](https://en.wikipedia.org/wiki/Windows_Presentation_Foundation) that allows remote operation of the Quansheng UV-K5 (and equivalent) hand-held radios via the programming cable.

It requires .NET als a "driver" to make this nice graphical interface on the PC.

# Install

**Download**
: A pre-compiled release is available [here](https://github.com/nicsure/QuanshengDock/releases/)


**Installation**
: The app is essentially portable and can be placed anywhere. If installing from the release build, just unzip it to a location of your choice and run the "QuanshengDock.exe" inside the folder.

## Remark
- If upgrading from a version before 0.27.3q the new version will likely have HUGE text on the LCD screen. This is because I had to change the way the "F Stretch" feature worked. If this happens open up your settings and change "F Stretch" to a value around 0.20

# Initial screen
<p align="center">
  <img width="750" src="https://github.com/nicsure/QuanshengDock/assets/148579604/06d44418-74f1-4da7-ac8d-e0f31f8b09d4">
</p>


# Settings

Select Settings - Link below
<p align="center">
  <img width="350" src="https://github.com/nicsure/QuanshengDock/assets/148579604/2d18192f-c3fb-4ec2-817e-96d7ef45aa11">
</p>

<p align="center">
  <img width="750" src="https://github.com/nicsure/QuanshengDock/assets/148579604/9749b982-b96c-4f0e-acf8-acf3fd9ea5fd">
</p>


# And all the other functionality

First UNLOCK PTT
<p align="center">
  <img width="750" src="https://github.com/nicsure/QuanshengDock/assets/148579604/69dccae3-98fb-4e38-a67a-4b42dac381ac">
</p>

# What's all included in the QS-Dock program

## Features
- Enhanced preset/channel scanner.
- Hardware level VFO (experimental)
- Enhanced LCD display cloning. Font and color selection.
- Channel Editor with ability to adjust multiple channels simultaneously.
- RepeaterBook Integration.
- Spectrum Analyzer with monitor mode.
- Waterfall display.
- Audio passthrough.

## Recent Changes
- Preset selector wheel
- Watch and Respond feature
- Mutiple VFOs A, B, C and D added
- Mouse wheel changes XVFO freq by set step when pointer is over jog wheel.
- Individual digit adjustment with mouse wheel
- XVFO Scanner facelift
- XVFO preset scanner (very early design, functional but ugly. Just like me)
- Fixed two erroneous DCS codes
- Added Ultra Wide and Ultra Low bandwidth settings, not sure how useful they'll be though. (XVFO)
- Fixed bug in channel editor preventing entry of negative offset frequency.
- Auto Squelch (XVFO).
- Channel import to XVFO Presets.
- Mic Gain (XVFO).
- RX CTCSS/DCS Implemented (XVFO).
- XVFO TX implemented as well as other features.



More info on page [50 - Specific-Functions-explained](https://github.com/nicsure/QuanshengDock/wiki/50-%E2%80%90-Specific-Functions-explained)

and on page [90 - Tips-&-Tricks-and-Known-Issues](https://github.com/nicsure/QuanshengDock/wiki/70-%E2%80%90-Tips-&-Tricks-and-Known-Issues)