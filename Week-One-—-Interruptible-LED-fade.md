# Week One

**Weekly Observation Assignment: Lighting Moment**<br><br>
_Take a photo or video, or choose a pre-existing photo or painting of a scene. Post it online. Describe the quality of the light, and the composition of the light.  Describe the sources, the directions, the colors, the focus, and any other property you can discern. Your description should be 1-2 paragraphs, about 1-300 words. Include the location, time, and date. If it’s the work of another person, cite your sources._

_Your goal here is not to take great photos, but to capture the moment in words and images. If your focus is off, or your camera can’t capture the subtle details of the light, then describe it in your caption. Avoid filters and retouching, in order to capture the scene as you saw it. If the  moment calls for video instead of a still image, or a time-lapse, use it._

_Focus on the phenomena you see, not the concept or how it makes you feel. Concept and feeling are rooted in the phenomena you sense. If you can’t describe a phenomenon, you will have trouble producing it. This assignment should help you develop that vocabulary._

_Once we cover light sensing techniques, use the tools we cover to estimate the approximate light levels and the spectral power distribution at various parts of the scene, and from various sources._

_Do one of these every week. Use the notes in the syllabus schedule as a guide if you have nothing else in mind. If you do have another moment in mind, look for these ones as well. Attempt to capture the scene with its natural light, do not use flash._

_Candlelight._

Was out at a bar the other day and was reminded of what we talked about in class where most bars no longer use actual candles but instead they used the LED ones, but over here they still had actual candles and I was staring at it for such a long time (sorry to my friends who were there with me) but one thing I noticed was that the bar had quite consistent lighting throughout the space but also, the overhead lights kind of mimic-ed candles, the had a blue sort of flame coming into the fixture then it became orange for the main tube, not sure how they did that, need to look into it further but I've been at this place so many times and never quite noticed that.

While it's interesting to see how a flame moves I think I was more focused on how the inner flame was blue and then sort of white then orange, and the overhead lighting also mimic-ed that which helped with the overall consistency in tones in the place, well of course it wasn't a 100% match but the orange glows in the are felt cohesive and played well with each other.

![](https://github.com/matthewlaujh/itpnyu-lightandinteractivity/blob/8ae72ea4da7e00500c335aec82d9e2afc331c1b2/week1/itpnyu-lightandinteractivity-weekone-lightingmoment.JPG)

![](https://github.com/matthewlaujh/itpnyu-lightandinteractivity/blob/8ae72ea4da7e00500c335aec82d9e2afc331c1b2/week1/itpnyu-lightandinteractivity-weekone-lightingmoment2.JPG)

![](https://github.com/matthewlaujh/itpnyu-lightandinteractivity/blob/8ae72ea4da7e00500c335aec82d9e2afc331c1b2/week1/itpnyu-lightandinteractivity-weekone-lightingmoment3.JPG)

***
**Writing Response:**<br><br>
_Create a fading LED attached to a microcontroller. Your LED should be interruptible by either a pushbutton, analog input, or serial input. Your[ fade speed and fade curve](https://tigoe.github.io/LightProjects/fading.html) are yours to determine. Don’t use programmable LEDs for this, keep it simple and use a single-channel source. Either fade an LED directly from your microcontroller, or use a [DC source](https://tigoe.github.io/LightProjects/led-lamps)._

Got obsessed with this idea of creating "white" light when I saw the LED passed around in class with 8 different colours and the thought of using colours to make white was interesting to me. So I had this idea of having a white led on a fade curve and then having red, green and blue leds on an inverse fade curve, so that they are both fading in different directions but overall they cancel out each other and it maintains a kind of "white" light. Got somewhat close to the idea but currently it's still not the best, kind of cheated by having the max brightness of the white LED not be that high, cause I could not achieve white at the scale of diffusion and space between RGB LEDs, but overall they kind of maintain a similar colour across the fading duration.

To get some form of further diffusion, I also used copier paper to wrap around the LEDs, then stuck them into a table tennis ball, that kinda worked? Haha!

[Link to Video](https://drive.google.com/file/d/1XjpLvxgI9XJYQI3BUKKam2tewVqpUc5h/view?usp=sharing)
[Link to Code](https://github.com/matthewlaujh/itpnyu-lightandinteractivity/blob/main/week1/interruptibleledfade.ino)
***