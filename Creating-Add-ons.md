### Adding Add-ons
Look at other model add-ons and get a feel for how they are setup before taking on your own. Here's a good [example](https://www.dropbox.com/s/mpe0hk9ti1yeirs/littleMaidMob-KemonoMdl1.6.2a.zip?dl=0).
AI-modes are also another possible add-on, these add-ons will give your maids functionality beyond that of vanilla version of the mod. (Ex. Sugarcane farmer) To make a new AI-mode you need to make a new project in Eclipse and add this mods jar to your buildpath. Have you new mode extend one of the existing AI-modes, such as Mode_Basic. The only requirement to make it load is that the class name begins with "Entity_Mode". Compile your class(es) into a zip file and place it into your mods folder to and the zip loader will take care of the rest.

Tips:
* The directory structure and names for this mod are changing constantly, there is a compatibility framework built in to deal with this but it is a very manual process to match all of the classes with their equivalent location and names in the other versions of this mod, meaning some are missed. If your add-on happens to lose compatibility or you have found one that has lost compatibility open an issue and I'll see what I can do.  
* If you want your mod to maintain compatibility for the longest time and potentially work between versions of Forge avoid using Forge or Minecraft exclusive methods and classes. Minecraft and forge change names and create and delete new methods all the time, usually it makes it easier for new mods to be coded but this can make older mods hard to bring up, if you avoid using their classes and methods and rely more on you own, you should be able to keep your add-on running longer. 

If you are a add-on on creator and you have noticed one of your add-ons is built in and you would like it removed please open an issue and it will be removed promptly.

### Extra notes for adding new models in this version
---
Please have your model class override the following constructor
```java
public ModelClassNameHere(StringBuilder hack) {
	super(hack); // optional line
}
```