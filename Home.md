# Pimp My Lamp

In the led world, building your own lamp is basically a right of passage - So who was I to buck the trend!
My initial intention was to take a conventional lamp and add some bling but it's starting to evolve into something being built from the ground up.
I'm looking to build a lamp with the following features:
* programmed light pattern with optional auto cycle
* programmed light patterns responsive to music
* wifi enabled with web socket controls
* Google home enabled

I decided my starting point would be this:

![paper lantern](https://lh3.googleusercontent.com/pw/ACtC-3czqmeQSbWkr960Mej5EQKBRSFdhIGxXs4wzTcjNlgcXS5XPFheJG58GcYY1WB1LCyK9m0pYpBriLohuG_EdNGcjc6Ae1UImqbLUMY17F_W5KQHP9h1zPFqXtR5TSTY4Auk7FnZLjShHrpCqXcaskYX7Q=w500-h384-no?authuser=0) 

My aim is to provide a lamp that both emanates a soft glow as well as washing the adjacent walls with coloured light.

It all looks very innocuous until I tell you it's 160cm (5'2") tall. If the store package details can be believed then yes, it truly is that tall!

So why the paper lantern style? Well, it's cheep for starters which is a bonus if I'm looking to perform a few iterations to get it just right. I'm also keen for the lamp to look good both on and off. Finally, I'm pining my hopes on the rice paper serving perfectly for defusing the laser pins of led lights - fingers crossed!

The store in fact sells the lamp as two items so I just bought the shade and passed on buying the base and light fittings

Instead, I plan to use a 50mm PVC waste pipe to run up through the centre (conveniently sold at the same store - go figure!) to serve as the lamp base. This will provide a frame to stretch the shade to it's full length but more importantly it possesses special mathematical qualities for mounting the led strip.

If my calculations are correct I should be able to wind the 5m led strip around the pipe in a spiral fashion for 150cm of its length provided I allow the strip to advance along the pipe by 5cm for each rotation. And if my maths hold true, this will result in 5 beautifully aligned vertical columns of leds around the circumference with each column having 30 leds running the length of the pipe. On reflection, a 5cm gap for each led is a stretch but I'm hoping the rice paper will do it's job and effectively defuse the light - we'll just have to wait and see.

So I put my ideas out for peer review and a very good point was raised by [u/Johnny5canuck](https://www.reddit.com/r/FastLED/comments/lhiqpc/building_a_lamp_seems_to_be_a_right_of_passage_in/gmxrqzu/?context=3) - Surely an SK6812 rather than WS2812b led strip would be more suitable. 

![led strip](https://lh3.googleusercontent.com/pw/ACtC-3dGEcvWkV44AarB4ekKo2Can1jyar4behp5rul9bz8HoYI9aqIrChkLc6xd0uB3jBLeg22S-8xjX0exVE8xszfV2Uy-XHXB6hEV-ahWEq2CjM5EoIC8Ope_0LfFlr51vVrqKrEKncevmzaHy7kdrRIK8Q=w586-h449-no?authuser=0)

So I did some digging around and it turns out that for each led on an SK6812 led strip there are 4 elements - RGB and the extra one White(W). This has two major benefits:
1. You get a much cleaner white as the led is dedicated to radiating white light.
2. The strip uses less power using the dedicated white led rather than having to combine all three RGB elements to make white.

This is quite important because if the lamp is to be left unattended or left on for long periods it could very well be set to white. With WS2812 strip, this would mean running close to its max wattage, whereas the SK6812 would be less wattage for the same brightness. And of course less power means less heat which is inherently safer. 

So how much less power are we talking about. Thankfully, [Edgar](https://wiki.logre.eu/index.php/%C3%89clairage_%C3%A0_base_de_ruban_%C3%A0_LEDs_SK6812-RGBW/en) has done all the heavy lifting and has come up with a formula:
![SK6812 Ampage](https://lh3.googleusercontent.com/pw/ACtC-3fl6qO3QjpdWYyxNFinc1NRLctzXvidC5LckLPw8XeIG0Gm8dMhXXBIATc2KbbNfWlcg7nMjr4xFtTFixuJ2HwsHF0S9AhzfIxJTQlkomPQcyzJqX7772E0m70grqgq86m0e7VtFyqv3fF-VVDZUBMAYw=w532-h57-no?authuser=0)

Plugging the numbers in for just white we have:

I = 150 x (0.72 + 14.8)

I = 2328mA or just under 2.5amps

That's amazing!

In fact if we were to ramp up every element to max we would get:

I = 150 x (0.72 + 7.4(1 + 1 + 1) + 14.8)

I = 5658mA or just under 6 amps

Wow, the next generation has really improved its efficiency!
And of course less power means less heat, which in turn means safer :-)
Finally, the SK6812 strips come in three different whites
* Warm white
* Natural White
* Cold White

I reckon the warm white is best suited for my purposes.

No wait, one further last thing on leds; there is the matter of the IP rating - basically, how resistant the strip is to water. 

* IP30 and the leds are practically naked
* IP65 provides a coating of silicon on the face of the leds and 
* IP67 means the strip is entirely shrouded in a silicone sheathe 

Personally, I've found the silicone shrouding difficult to work with and hard to adhere to anything!
So I think I'll go for the IP65 rating.

On the subject of safety, we have a 150cm waste pipe held vertically in place with a shade made from flimsy strips of wire and rice paper - Stability could be an issue. To address this, I'm looking to mount the waste pipe to a weighty wooden base. Not exactly sure what, we'll just have to see what comes to hand.

Hey, this should do nicely:

![Log](https://lh3.googleusercontent.com/pw/ACtC-3eOFKdotMPrlXMp22THvGiTTQvVtFw8QHY2SDdT1Yp0e_xAOhxs08efumvqq5YrU-Amb9x3szLMgVtSZm9dN4oKUoIcEf3ZFgE0K3-zt4mgT2xa8Iqek-FBDhIxeeZLl1e4FjoAxq-KY-tCnw3yh95DaQ=w288-h366-no?authuser=0)

And after a bit of grunt work, I've got myself a base:

![log slice](https://lh3.googleusercontent.com/pw/ACtC-3c_D1jrSS71ZYhrWPZ_oFSxQFVSulaF4CvRqqoMy7RDVojDH5QxoRdsBXbjBmNxdKDOIQBPC9KN075l3_kXLVKuso37Zzhqa17dJgqwyGtEzLoK-EZuGkse4IVJEv84FXcyV622yxw2NYoZIcinLGFsqQ=w360-h358-no?authuser=0)


And that pretty much covers the physical elements of the lamp. Lets move on to the electronics.

The led strip has a three pin connector. I can use this to connect to a length of three core cable that runs from the lamp base to the led controller box. The box will have the power cable leading into it as well as the three core cable leading out to the lamp. The box already has a hole for an 8mm led which I may simply use for the mic.
The circuit diagram for the electronics inside the control box is provided below:

![Circuit diagram](https://lh3.googleusercontent.com/pw/ACtC-3cGZ_pLGcY4oe4aLa-dLS-c6u5ZEmHc1LT68OYGFWRnQKCZsc92_pYICIDBR8WD9b_2cMDe5u0ZvOtxkjfoVmcX2Ctgb5x2GHU7iv8V-pcU1OKKw1w7GhDHtsRHwf-RnFx5_SXPGgoU9HgkyMnRxVbqAw=w382-h639-no?authuser=0)

For a lamp, the circuitry looks a bit of an over kill but I'm looking to incorporate a mic so that I can get the lamp's leds to respond to sound. In the past I've used a max4466 mic courtesy of [Dave](https://www.youtube.com/watch?v=OStljy_sUVg&t=0s) who first introduced me to the wonders of audio spectrum analysis using Fast Fourier Transform (FFT). However [Scott Marley](https://www.youtube.com/watch?v=9PEjvFkdpIE&t=401s) has now drawn my attention to the INMP441 digital microphone which accounts for the extra wiring. I'm assured the extra effort is worth it but we'll just have to wait and see. 

At this stage, I think I should mention how I intend to power the lamp. There are metal power cages out there that promise to light up an entire village but we are trying to build something aesthetic so the block adaptor seems the better candidate

![Power](https://lh3.googleusercontent.com/pw/ACtC-3cg8C_8ripXsX_DxDYsja9R6OCKXR5UAertHhCJMFLJwsTvsWxezI3h0XQ-JZtrK1ByyHVPI3v3Yid0qYxKYuco-7ZO9QpNcewj5Ikl2zWhFQ1PpP_gr6uLLKY96JKha4aLnjYTY1SBAHu0xDBIhWvfAQ=w616-h248-no?authuser=0)

I've gone for a 5v 6amp output which seems to be the highest power for an adaptor of this style. So lets see if it is enough. We have 150 leds each capable of running at 60mA which comes to a grand total of 9amps - Oooops, a shortfall of 3 amps. Actually it's no great hardship. More often then not, 2 thirds power will be more than sufficient for my low key mood lighting. I'll just have to make sure I have code in place to throttle the power if I inadvertently try to draw too much.   

STOP PRESS: I'm changing from WS2812b leds to SK6812 leds. The conservative power consumption and the cleaner rendering of white light to me justifies the extra cost :-)

There is a whole bunch of other stuff crammed into the control box which I've skipped but things such as the ESP32 board, the SN74HCT245N stepper etc are all covered in my [previous project](https://github.com/Charles-Goodwin/esp32-fastled-webserver/wiki)

And so onto the code.

## Code
Thankfully, I'm not trail blazing here. As pointed out by [Scott Marley](https://www.youtube.com/watch?v=9PEjvFkdpIE&t=401s), [Andrew Tuline](https://github.com/atuline/FastLED-SoundReactive) forked Cookie's work over at [WLED](https://github.com/Aircoookie/WLED/wiki) and has done a sterling job at handling the digital mic capture and so I'll be looking to them for inspiration. 

In fact, I'm quite looking forward to writing the code. I'll use what I learnt from my previous project and customise it accordingly. I'm pretty relaxed about the whole thing as I have a month to wait for the parts to arrive from China :-)

### Coding considerations
The shade is not strictly a cylinder shape as it bulges in the middle - perhaps I will need to alter the intensity of the light to accommodate for the expansion in the middle.
I have designed the lamp so that the leds are arranged in five vertical columns running round the circumference of the tube. It shouldn't be too difficult to code an XY function to address the leds as rows(rings) and columns.
Patterns that I think will work with this lamp:
* Solid warm light
* A warm light with a moderate breathing variation in brightness
* Candle flame effect
* Lava lamp effect
* Plasma effect
* light chasing effect showing off spiral arrangement
* And a half dozen patterns reacting to music

   









 
 






  








