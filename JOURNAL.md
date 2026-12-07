---
title: "Prelude"
github: "https://github.com/LtBrain/Prelude"
description: "A lightweight and low-power postpartum patient monitoring wristband designed to operate in rural regions. This project aims to enter the Conrad Challenge as a way to cheaply provide maternal healthcare to underrepresented communities. "
created_at: "2026-11-29"
total_time: "28h"
---

# November 29, 2026: Ok so what are we doing?
<!-- fabricate:entry 4207 -->

So this project has kind of been brainstormed for a bit when my partner and I decided to focus on the gap of maternal healthcare in rural areas such as Arkansas. These areas suffer from long response times, lacking infrastructure and often times do not have particularly good communication. This project aims to deploy a low-cost state funded wristband and communication system that directly links faraway patients to their clinics. This is just the prototype, so it will probably spend a bit more time flipping between chipsets that may be replaced in the production version.

I've drawn up some schematics based on the STM32U3 (low power) and Murata Type 1SC modem, but am in the process of switching my design over to a NRF9151 based design just because the price and featureset are unbeatable! This allows me to do a mesh network which provides much more robust comms while also dropping my price to around 17 bucks per chip. I'm aiming to keep the production wristband to be around 50 dollars, so any dollars saved here really do help. 

Without further ado, here's the schematic I've drafted over the past 2 weeks while I was really figuring out what I really wanted to implement and test: 

![](https://fabricate.hackclub-assets.com/fd554c59df4dd2257cfd47b02000b85ed6b3aa99cd50aaeb614be117e3d26535/image-png/image.png)

This is the STM32U3C5CIUXq which has been placed on its own hierarchal sheet (just for blocking simplicity). Don't get me wrong, it's a really capable chip, but its price point at around 9.57 for one-off productions, and around 5 bucks for production kinda throws off my budget. Currently I have a temporary USB-C port placed just to do debug and programming. 

Here's my current motion sensor setup: 

![](https://fabricate.hackclub-assets.com/b2af93096212ab98692e53cdf6589488c3801a28a46112479c0f1d91abcb6ebb/image-png/image.png)
This allows me to blank out my analog front-end sensors that actually measure biomarkers when motion will add too much noise or inaccuracy to my measurements. Metrics derived from SPO2 are really dependent on this, and if we want the wristband to be easily adoptable by many wearers we should really ensure that they can retain their daily movements uninterrupted. 

I haven't really gotten around to drawing out the schematics for the biosensors just because there has been so much NDA stuff that hides the datasheets from students. We've managed to find a workaround where discrete chips from Analog Devices can be cobbled together for this prototype to replace an integrated chip such as the MAX86178. 

The MAX86178 provides a lot of nice and integrated features like heart rate and variability, blood oxygen sat., ECG and also BIOZ (this allows me to measure hydration and interstitial fluid for edema detection). This chip retails for around 10 bucks on Digikey at bulk quantities, but I'm not able to obtain the datasheets as I'm not a big corporation with the ability to legally sign NDAs to get those chips. What I'll be doing for the prototype instead is actually integrating a MAX30009 + MAX86171 AFE to provide really high-res BIOZ, blood oxygen sat. and other metrics that the MAX86178 would have provided. The only thing that's really missing is the ECG functionality, which could be useful for BP measurements. 

I also sketched out the schematic and made the symbol for the CC2340R2 for BLE connectivity so I can just talk to a phone and save some power. Here's what that looks like: 

![](https://fabricate.hackclub-assets.com/e1eef16eba2c6879f750fea059852c7c3e98322df0d905fd231a7c81db79420d/image-png/image.png)

This will either go to an IGNION antenna which are surprisingly cheap or I'll route out a MIFA antenna that goes down the length of the wristband. The only thing I need to watch out for is antenna detuning from the wrist of the person who's wearing it. This will probably be able to be fixed with some antenna matching but I'm not too sure about that yet because I'll have to deal with some RF dark magic. 

Also, here's  my powerpath thingy. This will probably be replaced by a Nordic PMIC as there are some chips that are actually substantially cheaper than whatever I have in here and integrate a battery charger, 2 bucks and a fuel gauge: 

![](https://fabricate.hackclub-assets.com/5c883cb50dcea79ebf31b7bdb3d210b91213e01e807799112de6a0e351ebae43/image-png/image.png)

Something like the NPM1300 will probably replace all of this. 

Anyways, that's pretty much what we are starting with. I'm going to try speedrunning this board in around 1 1/2 weeks so I can get it into production ASAP with JLCPCB.

**Total time spent: 8h**

# November 30, 2026: New Power System
<!-- fabricate:entry 4278 -->

Alright, remember how I said the power path chipset was kinda bad in terms of cost, area and performance? Well we don't have to worry about that anymore as we are switching to the nPM1300. The nPM1300 is a really cool chip will 2 buck converters, a battery charger, fuel gauge and 2 software controllable LDOs. This means that we can provide some high efficiency drop down from the battery itself for 1V8 and 3V3 rails. There are also abilities to provide very quiet LDO outputs for the AFEs. 
  
This will all occur over I2C comms, and also provides me the ability to "load-switch" a lot of devices or dynamically address their power output to save battery life. 

Here's the schematic that I drew up to use this chip: 

![](https://fabricate.hackclub-assets.com/d25c54e75059852e7e6547e55d4cba0eb4e34aa29bb16ec509775f7ce67b3a6b/image-png/image.png)

My 1V8 is being used for VDDIO and all the rest of the chips besides the NRF9151, and the 3.3V rail will be useful for powering my biosensor LEDs which allows me to only supply them the voltage that I need for the diodes to actually work. My NRF9151 will be powered off of VSYS which is effectively battery passthrough. This allows me to shove as much power as possible through there without a higher current spike during TX. The quiet LDO rails (1V8/VDDA2) and secondary LDO rail provide isolated power for the AFE chips like the MAX86171 and MAX30009, while the 2nd rail provides isolated haptics driver power to isolate inductance. 

This chip is nice because I can directly connect it to the VBUS on the USB interface and just directly pull power from it via something like magnetic pogo pins. This can give me passthrough power as well as those regulated 200 mA channels and quiet supplies. 

Also had to make the footprint and symbol for this chip which took up some time, was kind of fun to make all the pins come out of nice looking places for a lined up design.

**Total time spent: 4h**

# December 6, 2026: More Schematics and Pivot Again?
<!-- fabricate:entry 4860 -->

Ok so its been kind of a while since the last update as I've been adding a lot of components and redoing everything so I thought it would be better to just clump it into a big update/journal. Without further ado, let's get started on changes: 

Firstly, BLE has been fully implemented with the CC2340R2. This is a really small and cheap chip that doesn't have very many requirements for routing out, which was definitely a factor for choosing it. I decided to draw up my symbol for this chip to standardize all my pin blocking, but Kicad decided to do some really cool crashing issues that took up a good hour or 2 to fix. Right now I have the chip set up to use MIFA antennas (Meandered Inverted-F Antennas), but I might switch to using an Ignion antenna as those are easy to setup and are decently cheap. Everything here is done with UART (I prefer using UART on my RF chips because it keeps everything simple and commonplace) with hardware flow control. 

![](https://fabricate.hackclub-assets.com/971f360a32321eb43b803e48c918cee9558e430ec4f5c0dd175c165436f199d9/image-png/image.png)

This chip needs a bunch of other stuff to run though, including 2 oscillators, which is making me lean towards just ditching my STM32 for a nRF54 or similar chip that already has BLE built in and can really easily do TinyML models which would be great for interpreting patient data. 

Something that was easy to implement was the DRV2605L, which is just my haptic driver for something like a LRA motor for nice and crisp actuations. This chip communicates with I2C and is really nice for this application as it has the Immersion haptics library integrated which allows me to do standardized and certified haptics for my patients. 

![](https://fabricate.hackclub-assets.com/1a4391383910f81305500794871889d8b5097bcdd099dda170c40ba7acf2203e/image-png/image.png)

But lets get the most annoying and time-consuming chip that I have on this board so far. Since I discovered that the MAX86178 which was the chip that this whole project was supposed to hinge on was closed to the public and required a NDA, I shifted the prototype over to using a MAX86171 for PPG and optical detection of the wrist's blood vessels, and a MAX30009 in conjunction to allow for BioZ to gauge interstitial fluids. I thought this would make my life easier, except all of these chips had really annoying procurement as they were out of stock from my preferred vendors, and their datasheets had some interesting quirks that led me down many rabbitholes. 

One of these rabbit holes was the photodiode-LED combination, as I thought that the current pulse limits on the internal drivers of the MAX86171 would not be able to power sufficiently large LEDs, which turned out to be completely fine! That burned a bunch of time because I was already being quite paranoid about the power budget of this device with such a current-heavy cellular chip on the board. 

Another rabbit hole that was a subset of the previous one was how I should arrange my optical frontend to get optimal reading, which led me to do a whole bunch of looking at anatomy to determine which photodiodes I would need. I had originally selected the SFH 2705A but realized that the cost detriment of switching to the VEMD8081 from Vishay (around 18 cents more per unit) would be greatly offset by its really large sensor size and rectangular bar shape. I also went down a big research journey for my LEDs and debated whether or not I should implement VCSELs, which are high penetration lasers that could be used for better BP measurement. 

This was the rough layout I sketched in MS Paint (really good quality :D) 

![](https://fabricate.hackclub-assets.com/519afeb53a9628c3d4fc9cf9633f6bc1ff1a2d97b6a1ef7115bf884adf0ff334/image-png/image.png)

Essentially I have a SFH 7018B (higher output intensity LED than the regular variant) sandwiched tightly between 2 VEMD8081s that are aligned radial to ulnar to get the most reflected photons from across the wrist. This also allows me to calculate the delay in propagation of blood flow as one sensor is downstream of the other, and the wide design of the VEMD8081 allows really good resistance to shifting sensors. 

This was the MAX86171 sheet I drew up: 

![](https://fabricate.hackclub-assets.com/f98afc9aec36d0fd8354efb90981b7f93e3ccf1ae26acd943b0ccdc85dbd2129/image-png/image.png)

Funnily enough, all that work I just put in will be replaced by a new chip, the AS7058, as I realized just how much more economical it would be for its featureset. I'll talk more about this in the next journal, but I'm just going to log my research hours in here because I feel like its more concise to log it with the reason that I stumbled across it (in one of the rabbit holes)

**Total time spent: 11h**

# December 6, 2026 (entry 2): AS7058 design and firmware shenanigans
<!-- fabricate:entry 5006 -->

So remember how I said that I'm going to transition to the AS7058? Well I drew out the symbol, making sure to keep it really similar to the symbol I drew out for the MAX86171 as I didn't want to redraw a lot of the sheet. This essentially just meant that I kept the supply pins to the top left, the chip comms. on the middle of the left side, and the grounding on the bottom left. All my analog and optical inputs are kept on the right side by sensor functionality just for ease of viewing. Here's what that looked like: 

![](https://fabricate.hackclub-assets.com/0b95696eb950bc9a2822388282449936d55a26b4a1e8b6bf68f9d23c9a62cabb/image-png/image.png)

I also made the BGA footprint with the symbol editor: 

![](https://fabricate.hackclub-assets.com/4c3139bbfc78534200d024955b027b148df27835678f2f4df8b92a25fd490986/image-png/image.png)

This is about the time that I realized that this PCB would probably need microvias to breakout the pins on the board, which led me to question if a FlexPCB was even possible as JLCPCB can't really do those features yet. I decided to push this off until I start actually routing out the board. I really hope that I can get away with really small mechanically drilled holes because HDI is going to be really expensive. 

Anyhow, this is what I had up until that point: 

![](https://fabricate.hackclub-assets.com/97b6c0dcf584009c023d7dcf3d1120d24a0a4fbef621f9937d4db359bf4e11d5/image-png/image.png)

There's pretty standard decoupling and all of that going on (I decided to supply the LEDs with VLED, which is branched off from VSYS), but then I hit another issue. Turns out the ChipLib SDK for the AS7058 is propriety and closed source. That made me freak out as my prototype needs to be done ASAP and waiting around for AMS Osram to say no would throw a massive wrench into my plans (both time and hardware wise). Luckily, I was able to figure out how to extract their chip register configurations from their GUI tool with some tuned amplifier gains and such, and I'm pretty sure that with the register descriptions that are provided in the datasheet and the frame timing charts I should be able to cobble together a decent driver. 

After that was sorted out I went in and finished up the full sheet. This was pretty much just making the symbol and footprint for the AMS SFH7018B chip. The symbol itself was really easy to make, but the footprint was really really annoying to draw out. Here's the symbol I came up with: 

![](https://fabricate.hackclub-assets.com/f77702cfeb1371b809b384a588a0aed4469af4e31b92f14b307c8ad00e0ad399/image-png/image.png)

It has nice LED symbols that indicate the cathode and anode, labeled colored, and all that nice stuff. But lets get to the really fun to make footprint: 

![](https://fabricate.hackclub-assets.com/5a4534da8c19e66dea816491436672aa689a368a414de1b00ff677c9e2f2d766/image-png/image.png)

You see, I never really had to make a footprint with custom pads from scratch before, and that certainly didn't help when OpenGL crashed and wiped out a bunch of progress. The datasheet for this chip had a bunch of weird shapes for the pads, solder paste stencil and extra copper outside of the footprint, so it was kind of confusing to design. Anyways, I was able to make a finished footprint, and I dropped this into the schematic so that the drivers on the AS7058 would be able to pull the cathodes of the individual LEDs to GND to drive them with VLED power. 

Here is the whole actual schematic: 

![](https://fabricate.hackclub-assets.com/5f8ce08d7aef818e15a71d2eb1c60f76c7673d47956836db56a28245eabf4dc9/image-png/image.png)

As you can see, the sensor stackup is pretty much the exact same, except I've used a slightly better LED. The big change is the ECG and BioZ circuitry, which I got from the datasheet along with the passive component values. I didn't really want to change much here because it is some pretty sensitive stuff that needs good design and I don't trust myself to tune those leads. I have my ECG system hooked up to the exact same electrodes as the BioZ though, which saves some time making the electrodes. 

That's pretty much all for this update, but in the next one I'll probably be fixing and pivoting all my compute to do some nRF stuff instead of STMicro.

**Total time spent: 5h**
