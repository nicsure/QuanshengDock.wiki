# Connections for Control and Sound
## Radio control
with the **_programming cable_** (TX & RX data)
* the radio _tells_ continuously the _information on the radio screen_
* the radio _listens_ continuously to _instructions given from the PC_

## Sound
In parallel, the Microphone and Speaker are connected to the PC (as Line-In and Line-out)

# Hardware Requirements
The app will work with just the programming cable but you won't be able to hear the radio's audio as the programming cable cuts out the main speaker. You also won't be able to properly transmit as it cuts out the radio's microphone too. So to transmit voice you'll need an external microphone also.

## Initial idea: Interface using Y-cables

In order to hear the audio you'll need to make a simple wiring harness. I made mine from 2.5mm/3.5mm stereo Y cable adapters, a 47k resistor and a 3.5mm stereo patch cable.
- Cut one of the tails of the 2.5mm adapter in half and isolate the inner conductors on both sides, there will be three, An outer shield which is ground, and two wires, one of which carries the audio and the other carries the serial TX.
- Determine which of these is the audio. It is the wire connecting to the tip (end) of the 2.5mm jack plug, you can use a multi-meter in continuity mode to do this.
- Cut back and isolate the audio wire on the tail side (non radio side) as this is not used.
- On the radio side connect a 47k resistor to the audio wire.
- Cut off one of the ends of the patch cable and isolate the inner conductors, there will be three, an outer shield for ground and two inner wires which carry the left and right audio channels.
- Connect the inner wires together and then connect this combined wire to the other side of the resistor.
- Connect both sides of the tail grounds (outer shield) back together and connect those to the patch cable's outer shield.
- Connect the tail's TX data lines back together.

<img width="550" src="https://github.com/nicsure/QuanshengDock/assets/148579604/264fa656-c187-4596-b686-d964306d619d" hspace="30" >

<img width="550" src="https://github.com/nicsure/QuanshengDock/assets/148579604/d5286db1-e7da-4910-958e-cd3e83cfed75" hspace="30" >

You may be wondering why you can't just use an external speaker, the reason is because the audio needs to be converted to high-impedance to prevent the audio bleeding over the serial data. If you just connect a low impedance speaker (like in a speaker microphone) and the programming cable using the Y adapters, when there's any audio from the radio, the serial line gets flooded with garbage data.

### Hardware Configuration
As previously mentioned you can just use a programming cable alone without any audio, but if you're using the wiring harness
- plug the programming cable's 3.5mm jack into either of the 3.5mm Y cable's tails.
- The programming cable's 2.5mm jack should be plugged into the **UNMODIFIED** tail of the 2.5mm Y adapter.
- The microphone's 2.5mm jack should be plugged into the **MODIFIED** tail.
- Plug the microphone's 3.5mm jack into the remaining tail.
- Plug both Y adapter's jacks into the radio.
- Connect the 3.5mm patch lead to your PC's line input or you may use any device that can accept audio line input.

<img width="550" src="https://github.com/nicsure/QuanshengDock/assets/148579604/3213a529-0f9f-4ca1-8d11-bbfe4e2e1b0c" hspace="30" >

## Integrated solution with AIOC

* Provides the combined function of **_programming cable_** and _**sound card**_ in one

<img width="270" src="https://github.com/nicsure/QuanshengDock/assets/148579604/1f202917-8501-4fbc-b39f-38474ac05877" hspace="30" >
<img width="270" src="https://github.com/nicsure/QuanshengDock/assets/148579604/085fa57d-5fe7-4af2-b3df-39c5ac131439" hspace="30" >

* More detail info on [https://github.com/skuep/AIOC](https://github.com/skuep/AIOC)

### Solder and Flash the AIOC

[<img width="270" src="https://github.com/nicsure/QuanshengDock/assets/148579604/dcdbaee5-5ff3-4146-98ae-f8c6ba337013" hspace="30" >](https://www.youtube.com/playlist?list=PL68-sSojEohPYc4szYuVAu885jg2jpMtT)

### Settings for QD

* The soundcard can be activated and heard via Enabled Passthrough

<img width="400" src="https://github.com/nicsure/QuanshengDock/assets/148579604/1c3ed1af-d670-42c8-8060-1407bdee8d02" hspace="30" >

### How2 configure Windows optimal
* In this video the optimal configuration is explained

[<img width="270" src="https://github.com/nicsure/QuanshengDock/assets/148579604/96d40987-e892-4b5f-af97-72a05612ecec" hspace="30" >](https://www.youtube.com/watch?v=IrnzWVdOlu8)

### Demo AIOC
* See here [aioc-works-fine-with-qs-dock](https://github.com/nicsure/QuanshengDock/wiki/80-%E2%80%90-Reviews-on-Youtube#aioc-works-fine-with-qs-dock)

<br>

# Options for connectivity that are being investigated

## Alternative wiring of Hardware Configuration

The microphone has an earplug at the bottom.

The radio audio also comes from there. You do have 2 cables to your microphone, but it is just as easy to make.

Possibly add a resistor internally and possibly also a capacitor due to DC voltage from the UVK5(8) on the audio-signal

<img width="550" src="https://github.com/nicsure/QuanshengDock/assets/148579604/da533a4c-dd1e-456e-8317-3a20a3609b40" hspace="30" >

###  Another idea

You can also use a second 2.5 mm Y-cable/Split cable to split the audio to the PC.

* And then insert the resistor into the 2.5mm plug in the line to the PC.

### Or buy this 3-way-splitter

<img width="200" alt="3-way-splitter" src="https://github.com/nicsure/QuanshengDock/assets/148579604/a7fbdd52-70fa-4b98-b929-970b0268f274" hspace="30" >

* And then insert the resistor into the 2.5mm plug in the line to the PC.

## Better HF shielding of Y-cable
The 3.5 mm hads No Gound signal. So the 3.5 mm Y-cable is _RFI-sensitive to HF-interference._

## Digirig
.... see [Issue #5](https://github.com/nicsure/QuanshengDock/issues/5)

_reference:_ Use [Digirig](https://digirig.net/) for [Computer Aided Transciever (CAT)](https://en.wikipedia.org/wiki/Computer_Aided_Transceiver)

## PCB with connectors

This nice board combines all the Y-wiring. _Credits to Paul Bartlett_

<img width="400" alt="3-way-splitter" src="https://github.com/nicsure/QuanshengDock/assets/148579604/3609bd41-058d-407d-bf70-b81ca2da4d79" hspace="30" >

* Top-left (2x); 2.5 mm and 3.5 mm _**cables to the radio**_
* Top Right; _**audio to the PC**_
* Left bottum (2x); the _**Programming cable**_
* Right bottum (2x); the _**External Microphone**_


<br>

## Just for scanning interface

If you use QD just for scanning, you can make a **_very simple interface_** without a _microphone_ connector.
Credit to @Karol 👍 

The original USB-to-radio cable is missing the audio line.
* So replace it with a 2.5 mm cable and a 3.5 mm cable to the USB-program-interface
* Internally connect the audio to an extra 3.5 mm cable to line in of your PC.
* Do not forget to add the 47 KOhm resistor (I also advise an 47uF elco in series)

<img width="500" alt="Just for scanning Interface" src="https://github.com/nicsure/QuanshengDock/assets/148579604/93d3e395-2da2-4321-9c56-779f39efe981" hspace="20" >

<img width="250" alt="Just for scanning Interface" src="https://github.com/nicsure/QuanshengDock/assets/148579604/bdb829fa-7a0c-4615-a6a7-7f309a1d028f" hspace="40" >

## 4-pin (almost) AIOC
If the PC has an 4 pin connector. The MICrophone can also be connected to Speaker or Line-out of your PC. Than it is (almost) an AIOC.

This cable works pretty well with **js8call** with voice cat control
* Cat is going via USB
* Voice via jack

<br>

## GAIOA - Ghetto All In One Abomination
It's a combination of easily sourced; off the shelf parts that will function in just the same way as an AIOC but not in such a small elegant package. But seeing as obtaining an AIOC seems tricky, an alternative that anyone can source and build seems like a good compromise.

### Initial schematic
This is my initial schematic for the GAIOA

<img width="550" src="https://github.com/nicsure/QuanshengDock/assets/148579604/5f277dd3-8132-4ede-9646-2e3ceb2de0a1" hspace="30" >

And here is the mockup of the connections on the radio side jack plugs. 

<img width="300" src="https://github.com/nicsure/QuanshengDock/assets/148579604/0b654593-96ad-4ded-97f7-9d44642f12d5" hspace="30" >

A mockup of the PC side jacks will be done in short order.

### Testing the first revision PCB
See the video (press on picture below)

[<img width="270" src="https://github.com/nicsure/QuanshengDock/assets/148579604/8f9f7d67-61be-416e-a294-6cb403b9b69f" hspace="40" >](https://www.youtube.com/watch?v=-eXm5xLLJQg)

![QD-adapter  - Testing the first revision PCB](https://github.com/nicsure/QuanshengDock/assets/148579604/8f9f7d67-61be-416e-a294-6cb403b9b69f)

<br>

# Schematic drawing
Ludwich66 is [documenting this project on his Wiki](https://github.com/ludwich66/Quansheng_UV-K5_Wiki/wiki/Quansheng%E2%80%90Dock)



