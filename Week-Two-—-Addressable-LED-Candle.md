# Week Two

**Weekly Observation Assignment: Lighting Moment**<br><br>
_Take a photo or video, or choose a pre-existing photo or painting of a scene. Post it online. Describe the quality of the light, and the composition of the light.  Describe the sources, the directions, the colors, the focus, and any other property you can discern. Your description should be 1-2 paragraphs, about 1-300 words. Include the location, time, and date. If it’s the work of another person, cite your sources._

_Your goal here is not to take great photos, but to capture the moment in words and images. If your focus is off, or your camera can’t capture the subtle details of the light, then describe it in your caption. Avoid filters and retouching, in order to capture the scene as you saw it. If the  moment calls for video instead of a still image, or a time-lapse, use it._

_Focus on the phenomena you see, not the concept or how it makes you feel. Concept and feeling are rooted in the phenomena you sense. If you can’t describe a phenomenon, you will have trouble producing it. This assignment should help you develop that vocabulary._

_Once we cover light sensing techniques, use the tools we cover to estimate the approximate light levels and the spectral power distribution at various parts of the scene, and from various sources._

_Do one of these every week. Use the notes in the syllabus schedule as a guide if you have nothing else in mind. If you do have another moment in mind, look for these ones as well. Attempt to capture the scene with its natural light, do not use flash._

_Early morning, exterior._

![](https://github.com/matthewlaujh/itpnyu-lightandinteractivity/blob/ee973dde28199b8fb890d898d88c1df6d1fbdca4/week2/itpnyu-lightandinteractivity-weektwo-lightingmoment.JPG)

This moment is very on theme with the candle I made, The sunlight was really strong one morning and casting hard shadows because of the items I had on my windowsill, but I noticed something interested. I had this glass lemonade jar that I repurposed to put some dried flowers in and it was doing this thing. It had the hard shadow of the bottle, but there was also like "refraction" of light due to what I'm assuming is because of the shape, type of glass and patterns on the bottle but also because of the flowers in the there too? just this hodgepodge of different factors, creating this somewhat liquid-like line texture.

***
**Writing Response:**<br><br>
_Create an [artificial candle or lantern](https://tigoe.github.io/LightProjects/candles) using a NeoPixel jewel or other programmable LED. Your candle should include a base and a shade or diffuser. Try to capture the colors and behavior of a real candle in programming your candle. Here’s a [quickstart guide to the WS281x NeoPixel](https://tigoe.github.io/LightProjects/WS281x/) library._

_Measure and document the lux and color temperature output of your candle from a distance of about 1m, or the distance from the center of a 2-top restaurant table to your eyes. Take your measurements under realistic use conditions. For example, if your candle was intended for a quiet, intimate setting, then testing under the full lights at ITP is not realistic. Testing in a space with subdued, indirect light is more realistic._

_Work alone or in pairs on this assignment._

Had this idea to make a candle that was a candle but the candle was missing leaving only the properties of light. I wanted to combine three properties of light one the shadow, two an aesthetic property of a candle holder and three some utilitarian practicality for use and not just vibes. 

I was inspired by looking at this tall candle I had at home and noticed that while it illuminates the area, the interesting part here was the shadow that was moving about. So that was the first property that I wanted to mimic, having a shadow move about but with the small leds we had initial test showed that while slightly possible, I could not get large movements in space, so throwback to primary school physics lessons I remembered glass lenses and how they either converged or refracted light (what I forgot here was focal length and distances but we'll get into that later). Ordered some lenses and started experimenting. Although in my head I thought I needed concave lenses to disperse the light to get a larger area, a convex lens actually worked better at creating these oval-circular shapes, and by fading the LEDs, I could make it darken those shapes mimicking the shadows. I also forgot about focal length and distance and 3D 3D-modelled my holder/lampshades before they arrived, and I could play with them, so I was stuck at one distance. I initially printed a white lampshade but too much light was spilling out of it so I did a black one instead, what I really wanted was to had the outer shade be black so as to "contain" the light but had the middle be white so that I could control the amount of light that spilled out, but I'm not too good with 3d-modelling and I think although my 3d printer could do multicolour prints I kept failing when switching colours due to some issues with how I modelled it, guess it's a lesson for next time. With more experimenting next time, maybe I could get less sharp shapes, (I tried diffusing with frosted acrylic and paper I had lying around, but it just made everything too soft), but luckily I also ordered tiny little convex lenses and stuck them directly on the LEDs and that help with soften the shape slightly and made it rounder, but now there's this slightly sharp edge that's not with the shadow but it's casting a slight red hue but I can't control that not with my current knowledge. 

BUT! That brings me to my next property that I wanted to mimic, so I had this really nice glass candle holder back in Singapore, I wish I had a picture of it, but I do not, but I remembered some properties that it had and it did make the light have some sort of edge to them and also kinda "dispersed" the light further out creating some lines, which this convex lens was doing. I wasn't the best at physics, so maybe I remembered things wrongly and forgot that the lens would do this, but hey, happy mistakes, right?! Lastly, I was thinking about the LED candles in restaurants and bars and how I could not read the menu, I noticed that in my candle video I got this white glow in the middle (yes it's probably because it's a video and how its recorded) BUT! I thought that might be a good idea to have in my now I guess this is an "interpretation of a candle", so I had only the middle LED give off some white — one to mimic the candle's flame without the candle being there, two so that you can read a menu in that spot.

[Link to Candle Video](https://drive.google.com/file/d/1RN2Ja4qEc9Kz2ZIhvQHsZXyicgZbH-T5/view?usp=sharing)<br>
[Link to Candle (Light Only) Video](https://drive.google.com/file/d/1lzNNnJpzZKutEHO1nSRkcT7BHvTVfKqN/view?usp=sharing)<br>
[Link to Candle Inspiration Video](https://drive.google.com/file/d/1nxW5Vlx0-fDD_d8z6wGx22ZdbnqF1wie/view?usp=sharing)<br>
[Link to Candle Inspiration 2 Video](https://drive.google.com/file/d/1Yruf2O3g9WzmAzE6FO5Sdo-HUQHBLtbo/view?usp=sharing)<br>
[Link to Code](https://github.com/matthewlaujh/itpnyu-lightandinteractivity/tree/4cecf4e6b4cc91a38e82fe0af1724d1523fed54c/week2/ledcandle)

Convex Lens
![](https://github.com/matthewlaujh/itpnyu-lightandinteractivity/blob/ee973dde28199b8fb890d898d88c1df6d1fbdca4/week2/itpnyu-lightandinteractivity-weektwo-addressableledcandle-convexlenswithblocker.JPG)

Tiny Convex Lenses
![](https://github.com/matthewlaujh/itpnyu-lightandinteractivity/blob/ee973dde28199b8fb890d898d88c1df6d1fbdca4/week2/itpnyu-lightandinteractivity-weektwo-addressableledcandle-smallconvexlenses.JPG)

White Lampshade version spilling light
![](https://github.com/matthewlaujh/itpnyu-lightandinteractivity/blob/ee973dde28199b8fb890d898d88c1df6d1fbdca4/week2/itpnyu-lightandinteractivity-weektwo-addressableledcandle-whiteshade.JPG)
***