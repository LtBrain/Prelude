---
title: "Prelude"
github: "https://github.com/LtBrain/Prelude"
description: "A lightweight and low-power postpartum patient monitoring wristband designed to operate in rural regions. This project aims to enter the Conrad Challenge as a way to cheaply provide maternal healthcare to underrepresented communities. "
created_at: "2026-11-29"
total_time: "8h"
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
