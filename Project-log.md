### 2016/02/06 - Humble beginnings
After completing the "[Building Your First App](http://developer.android.com/training/basics/firstapp/index.html)" tutorial, I decided to investigate more on REST service calls and JSON handling.

Since I was eager to start invoking webservices, I tried doing it the foolish way, without thinking about threading (duh!). So I calmed my jeeters and started searching... and then! I found [this libary](http://loopj.com/android-async-http/) that makes it so easy!
But instead of downloading the jar, I decided to [add it on gradle dependecies](https://github.com/joaogsant/androidRestTesting/wiki/How-TODOs#adding_graddle_dependency).

After [configuring my android manifest](https://github.com/joaogsant/androidRestTesting/wiki/How-TODOs#configure_android_manifest) and performing some minor tweaks, it started working! THE WEB WAS NOW IN MY REACH! MUAHAHAH :satisfied:

I started by testing with a [weather api](http://openweathermap.org/api), just to get a feeling on how to handle results and exceptions.