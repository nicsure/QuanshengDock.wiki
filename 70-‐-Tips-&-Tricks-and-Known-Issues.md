> [!WARNING]
> After some unfortunate incidents by users I'm going to put this warning and disclaimer up. 
> DO NOT attempt to transmit without the proper precautions in place. 
> Transmitting 5W of RF energy centimetres away from a PC can LITERALLY destroy it, it's almost like an EMP at that distance. 
>
> Get your antenna away from the PC by [using an external antenna](https://github.com/nicsure/QuanshengDock/wiki/70-%E2%80%90-Tips-%26-Tricks-and-Known-Issues/_edit#suggest-to-use-an-external-antenna)


<br>

# HUGE text on the LCD screen in QS-Dock
If upgrading from a version before 0.27.3q the new version will likely have HUGE text on the LCD screen. This is because I had to change the way the "F Stretch" feature worked. **If this happens open up your settings and change "F Stretch" to a value around 0.20**

<br> 

# Chirp does not work

This is caused by [Radio control](https://github.com/nicsure/QuanshengDock/wiki/30-%E2%80%90-Connection-between-radio-and-PC#radio-control) communication between radio and PC via the programming interface.

Solution is to STOP the communication

   * Change Menu 60.`Remote` to **OFF**
   * Now Chirp can be used.
   * When ready, switch **ON** 60.`remote` or _**Power-Off** and -**On**_ (`Remote` is default ON after power-up)

<br>

# Suggest to use an external antenna
> [!NOTE]
> Almost all TX problems are going to be down to RF energy from the radio clobbering your PC, your programming cable or any related hardware. The majority are issues with the programming cable, it gets hammered by RFi and either starts sending garbage data to and from the radio or cuts out altogether leaving the software in a state where it is no longer controlling it which both cause all sorts of random events.
> Info on [Wikipedia about radio-frequency interference (RFI)](https://en.wikipedia.org/wiki/Electromagnetic_interference)


## Use and SMA-female to BNC-female connector/adapter

<img width="300" src="https://github.com/nicsure/QuanshengDock/assets/148579604/8a73976a-241d-4355-9037-a92f157fc32b" hspace="40" >

* so you can easily connect the external antenna cable to the radio

<br>

* extra option is to extend that to PL256 with is adapter

<img width="300" src="https://github.com/nicsure/QuanshengDock/assets/148579604/6af4e626-8f83-48a7-82e3-5b30c2bfc3d3" hspace="40" >

## Converter cable
An other suggestion is this converter cable

<img width="300" src="https://github.com/nicsure/QuanshengDock/assets/148579604/4d7ea84c-5786-4493-9816-7d5b8248bd87" hspace="40" >

# Where is the channel-editor in XVFO ?
It imports from the channel editor on the main interface.

* Use the channel editor as normal to read the radio or load from a saved channel file.
Then go to the XVFO and select `All` to pull all your channels from the Channel Editor into the XVFO

* `Update` is used to compare the channels in the XVFO against the ones in the Channel Editor and apply any differences.


