---
title: Kensington SlimBlade Pro Modifications
date: 2026-12-12
---

I’ve been using trackballs for at least 25 years now and have tried out many different models. 
I’m currently using the Kensington SlimBlade Pro Trackball, which I really like because of its 
ergonomic design and its scroll wheel emulation which is achieved by rotating the ball. But unfortunately, it also has a few issues. 
To be precise, there are two things about this trackball in its original state that really bother me:

The trackball suffers from what’s known as “stiction,” which is short for static friction, the initial resistance when the SlimBlade’s ball is at rest. 
It can feel like the ball hesitates or catches, then moves more freely once you push past that resistance. 
In practice, this means that tiny, precise movements can feel less smooth than continuous rolling.

The second problem is that you can’t remap the buttons in the firmware. You can only do so temporarily via software. 
My personal computer runs Linux, so there are a few ways to do this, but I can’t install my own software on my work computer. 
The reason I want to remap the buttons is that Kensington decided to assign the “back” function to the upper-right/smaller button. 
I’d rather have the right mouse button there. First, because it feels more natural; second, because I sometimes accidentally hit it, and then all sorts of crazy things happen.

![](/img/slimblade-01.jpg)

## Modification 1: New Bearings

To fix the stiction problem, I ordered new bearings made of Si3N4 silicon nitride. These 2mm black balls have significantly better properties than the original white ones:

![](/img/slimblade-03.jpg)

After almost completely disassembling the trackball, you can remove the three screws marked with red arrows that hold the bearings and then replace the original bearings underneath with the Si3N4 version:

![](/img/slimblade-02.jpg)

Here you can see the three new bearings installed in the SlimBlade:

![](/img/slimblade-04.jpg)

## Modification 2: The Right Mouse Button

Some problems call for drastic solutions. This one involves cutting the circuit trace for the upper-right mouse button (the one with the “Back” function) and simply 
connecting it in parallel with the actual right mouse button. To do this, you have to desolder the “Back” mouse button, since the circuit trace to be cut is located 
on the top side of the circuit board. Unfortunately, I forgot to take a photo of this. I simply cut the trace of the middle pin with a scalpel and then soldered the 
microswitch back in. After that, it’s initially inactive but still has a connection to ground. 
Finally, I simply connected the middle pins of both microswitches with a thin wire. 
The result is that both mouse buttons on the right side of the trackball now have the same function. Or in other words: both are effectively right-click buttons now.

![](/img/slimblade-05.jpg)

## Modification 3: A better Ball

The third modification is the simplest but also the most expensive. After I replaced the bearings, the stiction problem improved significantly, but it still wasn't perfect. 
After reading a lot of positive reviews about the PERIPRO-304 balls from Perrix, I ordered the 55 mm version and installed it in the Kensington. 
This has now completely resolved the problem and gives the trackball a completely different and significantly better feel.
