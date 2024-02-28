# Network Host for QD - QDNH
_Quansheng Dock Network Host_ is [extra QD-project from Nicsure](https://github.com/nicsure/QDNH) that allows the radio to be hosted on a network (even over the internet) which Quansheng Dock can then connect to.

* QDNH is a cross-platform core .NET console application and should run on any platform that supports the .NET 6 runtime. Possibly even a Raspberry Pi

* QDNH is a program that accesses the network and is therefore seen detected as false-positive malware. This in and of itself is not uncommon and happens. So to use QDNH, you're going to have to review [the source code](https://github.com/nicsure/QDNH/releases) to confirm it is malware free and compile it yourself (see next chapter)


## Make the executable yourself - how2
* To use this, you have to have to compile it yourself
   * Download and install [Visual Studio](https://visualstudio.microsoft.com/vs/features/net-development) `Community 2022`
   * Start than Visual Studio Installer and activate .NET compiler 
<img width="400" src="https://github.com/nicsure/QuanshengDock/assets/148579604/8a8bf5cd-2296-4cd6-b4be-70565331c857" hspace="65" >

* Or just... for an easy way to make an executable. _If you have VS installed_. 
   * All you need to do is double click the _**solution file**_ of the project (*.sln) 
   * When VS is fully loaded, see the _dropdown_ at the top that says `Debug`, change that to `Release` 
   * Then go to menu **Build** and select "Build Solution" (Ctrl+Shift+B)
   * If there are _missing dependencies_ it will prompt to install them, so there's no need to get lost in the installation, you can pretty much just select all the defaults
   * Then it will compile 
   * After that _browse the source code folder_ and find .\QDNH\bin\Release\net6.0\ and the _**binaries**_ are in there.

## Configuration 

### QDNH configuration
When QDNH is started the screen looks like this

<img width="400" src="https://github.com/nicsure/QuanshengDock/assets/148579604/30258197-9f4b-4245-ba5d-6955cd4b7065" hspace="40" >

* It shows the set of parameters that can be selected and configured for the connection between NH and QD
* Parameters marked with `NH` are used to configure QDNH
* Parameters marked with `QD` must be taken over and configured in QD

   *  Quansheng Dock Network _Host versionnumber_
   * (* shows currently selected)
   * Available input devices `NH`
   * Available output devices `NH`
   * Available serial ports `NH`
   * Network Ports `QD`
   * Local Hostname `QD` or _determine and use the local IP number_
   * Login Password `QD`
   * Audio Latency `QD`
   * Enter Command (? for help) # ? _see next screen_

<img width="400" src="https://github.com/nicsure/QuanshengDock/assets/148579604/88d903da-bdcc-44be-a59f-0059636b6ea1" hspace="40" >

* And the `?` gives
   * `I n` - Change input audio device number
   * `O n` - Change output audio device number
   * `S n` - Change serial port device number
   * `N port` - Change network port(s). The ports used are sequential, so if you enter "N 12345" you'd set ports 12345 & 12346. Basically you just enter the first port and the second one is always +1
   * `P newpassword` - Set login password
   * `P none` - Clear login password
   * `L milliseconds` - Set audio latency
   * `Q` - Quit program

### QD-settings
* In Settings of Q-Dock some extra settings are included: 
   * `QDNH` Radio Serial Port
   * `QDNH-Host` - IP-address of the computer where is radio is connected and _QDNH is running_
   * `Port-Host` - Network port (s)
   * `Password-Host` 

<img width="400" src="https://github.com/nicsure/QuanshengDock/assets/148579604/aa285bc7-008f-49e2-a14e-65cdea8fbd8c" hspace="40" >

* `QDNH` for connection to the remote radio via this _virtual Radio Serial Port_ 
* `QDNH Host` - Configure the IP-address (or HOSTname) of the computer where is radio is connected and _QDNH is running_
  * To test locally with 1 PC. Run QDNH locally and use for IP-address **127.0.0.1** or **localhost**

* _More info will come..._

# Dire Wolf

## Dire Wolf is a modern software replacement for the old 1980's style TNC built with special hardware.

The name is the abbreviation of **D**ecoded **I**nformation from **R**adio **E**missions for **W**indows **O**r **L**inux **F**ans

Without any additional software, it can perform as:

* APRS GPS Tracker
* Digipeater
* Internet Gateway (IGate)
* [APRStt](http://www.aprs.org/aprstt.html) gateway

It can also be used as a virtual TNC for other applications such as [APRSIS32](http://aprsisce.wikidot.com/), [Xastir](http://xastir.org/index.php/Main_Page), [APRS-TW](http://aprstw.blandranch.net/), [YAAC](http://www.ka2ddo.org/ka2ddo/YAAC.html), [PinPoint APRS](http://www.pinpointaprs.com/), [UI-View32](http://www.ui-view.net/),[UISS](http://users.belgacom.net/hamradio/uiss.htm), [Linux AX25](http://www.linux-ax25.org/wiki/Main_Page), [SARTrack](http://www.sartrack.co.nz/index.html), [Winlink Express (formerly known as RMS Express, formerly known as Winlink 2000 or WL2K)](http://www.winlink.org/RMSExpress), [BPQ32](http://www.cantab.net/users/john.wiseman/Documents/BPQ32.html), [Outpost PM](http://www.outpostpm.org/), [Ham Radio of Things](https://github.com/wb2osz/hrot), [Packet Compressed Sensing Imaging (PCSI)](https://maqifrnswa.github.io/PCSI/), and many others.

More info of [The project Dire Wolf on Github](https://github.com/wb2osz/direwolf#dire-wolf) 

## Configuration 
* See this video 

[<img width="270" src="https://github.com/nicsure/QuanshengDock/assets/148579604/6a494d56-9d3e-406b-b0e6-b240a32916e5" hspace="40" >](https://www.youtube.com/watch?v=tNXIOwoKMxg)

> [!NOTE]
>Link to project and downloads
>* [Direwolf](https://github.com/wb2osz/direwolf/releases)
>* Null-modem emulator: The virtual serial port (driver for Windows) [com0com](https://sourceforge.net/projects/com0com/)

# What will be next ?