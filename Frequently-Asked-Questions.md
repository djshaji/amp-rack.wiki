### What is Amp Rack?
Amp Rack is a Guitar Effects Processor for Android. You can use it to put some effects on your Guitar, voice, or any other instrument.

### But what is What is Amp Rack really?
Amp Rack is a LADSPA Plugin Host for Android. It supports LADSPA SDK v1.1 plugins. Since ANdroid does not (easily) support loading dynamic modules, a lot (!) of plugins (shared files) have been included in the APK. 

Amp Rack takes in audio input, runs it through loaded plugins, and sends output to an audio device, optionally recording it to an audio file.

We use the [Oboe](https://github.com/google/oboe) framework by Google, and Amp Rack achieves Low Latency due to native code and high performance tuning.

### How do I connect my guitar to my phone?
[This is how](https://amprack.acoustixaudio.org/connect.html)

### How do I put effects on my guitar?
Click this button to start the effects engine.

![record](https://user-images.githubusercontent.com/17184025/179359462-cd945362-1def-4b1f-bcd2-100620211fd1.jpg)

Click the + Effect button to add an effect to the effect chain

![add](https://user-images.githubusercontent.com/17184025/179359605-17855b7b-74fe-44b0-9ef9-63074bbad009.jpg)

By default the list shows all available effects. You can add some plugins to your favorites, and toggle the show favourites button to show only _liked_ effects

![show favs](https://user-images.githubusercontent.com/17184025/179359861-73bf2d04-c8d2-44eb-b673-a64b9b3d4ba1.jpg)

