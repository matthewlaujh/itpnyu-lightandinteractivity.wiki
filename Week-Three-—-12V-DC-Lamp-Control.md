# Week Three

**Weekly Observation Assignment: Lighting Moment**<br><br>
_Take a photo or video, or choose a pre-existing photo or painting of a scene. Post it online. Describe the quality of the light, and the composition of the light.  Describe the sources, the directions, the colors, the focus, and any other property you can discern. Your description should be 1-2 paragraphs, about 1-300 words. Include the location, time, and date. If it’s the work of another person, cite your sources._

_Your goal here is not to take great photos, but to capture the moment in words and images. If your focus is off, or your camera can’t capture the subtle details of the light, then describe it in your caption. Avoid filters and retouching, in order to capture the scene as you saw it. If the  moment calls for video instead of a still image, or a time-lapse, use it._

_Focus on the phenomena you see, not the concept or how it makes you feel. Concept and feeling are rooted in the phenomena you sense. If you can’t describe a phenomenon, you will have trouble producing it. This assignment should help you develop that vocabulary._

_Once we cover light sensing techniques, use the tools we cover to estimate the approximate light levels and the spectral power distribution at various parts of the scene, and from various sources._

_Do one of these every week. Use the notes in the syllabus schedule as a guide if you have nothing else in mind. If you do have another moment in mind, look for these ones as well. Attempt to capture the scene with its natural light, do not use flash._

__

![](https://github.com/matthewlaujh/itpnyu-lightandinteractivity/blob/1aff2eb7a3a122bd6edfdc87a7370f1a3db32d9a/week3/itpnyu-lightandinteractivity-weekthree-lightingmoment.JPG)

Hmm snow looks like a pretty good diffuser here? Was out the other day when it started snowing and cause I like to stare into lights, I started staring at the street lamp as the snow fell around it. And it was just interesting to look at how far the light "travelled" (assuming snow falls consistently across a plane, which it probably doesn't but just thinking about it simply), it was interesting to see that sort of gradient visualized from the light source as it moved away from the starting point.

***
**Assignment:**<br><br>
_Make a test rig for a 12V DC lamp, either a corn bulb, MR-16 spot, or E26 bulb. Your rig should include:_

_A socket for the appropriate lamp_
_Cable at least 1m in length_
_Adapter for a 12V DC power supply_
_Controls that allow you to dim the bulb._
_Optional: add capability for on/off control in addition to dimming, and for fade curve control._
_A housing for the controls so that you can carry it around without it falling apart._
_Make the connections reliable enough that you can use this as a test rig for several weeks in class._
_You can make your 12V control with a transistor like the [IRLZ34NPBF](https://www.digikey.com/en/products/detail/infineon-technologies/IRLZ34NPBF/811725) which we have in the shop, and works well with the MR-16 bulbs we have in stock. Or you could use an LED driver like the [Femtobuck](https://learn.sparkfun.com/tutorials/femtobuck-constant-current-led-driver-hookup-guide-v13) which has a max. current output of 330mA, works fine with the corn-cob style bulbs we have in stock._
_Make a skeletal structure around it from wire or or other material that you can use to hang different diffusers and color filters in front of the lamp. An old lampshade with the fabric removed will work fine. You can also buy an off-the-shelf [lamp shade support or ring](https://grandbrass.com/shades/lamp-shade-making/) if you prefer._
_Measure and record the lux and color temperature output of your rig from a distance of 1m, 2m, and 3m. Take your measurements under realistic use conditions, i.e. with the other lights in the room off or subdued._

Made this test rig with modularity in mind. Circuit wise I soldered down all three options so that they are there if I need them, adding a potentiometer as an option as well and used clips so that I can switch which output I wanted, most of the time here was spent writing code to make it "modular" giving me different options for the driver and also different modes for the potentiometer just by changing a setup variable (more on that in the code file).

In terms of the enclosure/skeletal structure that's where I had more fun with this project. Firstly made two round circles using junkshelf wood to serve as the stand held together with two threaded bolts and drilled a bunch of mounting hole options for how I would attach the circuit, and the lamp socket as well as the shade. For the socket mount I decided to use the screw holes on the side of the hickey(?), but for my mount I made it more of a slot so that the socket could be tilted in different directions and also move up and down depending on the light source size as an option. As for the lamp shade mounting, I designed some rods that could attach to either the holes on wood or in the hickey mount and then built up from there. The idea here was to be able to 3d print different size rods or rods of different shapes and then mount it there to create a skeletal frame as needed for whatever whim I wanted to follow. This week's whim was domes, so I printed a skeletal dome shape which could drape fabric around as an option and also a circular base which could fit these 3d printed domes.

Domes are hard to print especially since I was trying to use the spiral vase technique, I could never quite reach the top layer so now they're more like open top domes, which also work as a lamp as not all lamp shades are fully covered and happy mistakes it also allowed me to play with them in terms of shaping the light (more in the video). I printed out a couple of options and as I am writing this blog pos I am printing more options which we could look at in class later!

[Link to Lamp Shade Options Video](https://drive.google.com/file/d/1W4Br3hzgOS8igESF1ajwIHLshq2SE_mN/view?usp=sharing)<br>
[Link to Lamp Mount Features Video](https://drive.google.com/file/d/1Zua8PAzZXDbyD4qjqP_L2uKbDU7oL1Ys/view?usp=sharing)<br>
[Link to Code](https://github.com/matthewlaujh/itpnyu-lightandinteractivity/blob/b0dc0ce2fb1f27f7932045edaad194c85be31f48/week3/12vdclampcontroller.ino)

Domes are hard to print:
![](https://github.com/matthewlaujh/itpnyu-lightandinteractivity/blob/b0dc0ce2fb1f27f7932045edaad194c85be31f48/week3/itpnyu-lightandinteractivity-weekthree-12vdclampcontrol-domesarehardtoprint-2.JPG)

![](https://github.com/matthewlaujh/itpnyu-lightandinteractivity/blob/b0dc0ce2fb1f27f7932045edaad194c85be31f48/week3/itpnyu-lightandinteractivity-weekthree-12vdclampcontrol-domesarehardtoprint-1.JPG)
***