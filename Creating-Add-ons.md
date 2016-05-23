### Adding Add-ons
While I'm not entirely sure how add-ons are added on I can tell you that directory structure is very important to their operation. Look at other model add-ons and get a feel for how they are setup before taking on your own. Here's a good [example](https://www.dropbox.com/s/mpe0hk9ti1yeirs/littleMaidMob-KemonoMdl1.6.2a.zip?dl=0).
AI-modes are also a possible add-on, these allow you to give your maids jobs beyond the vanilla version of the mod. (Ex. Rubber Tree harvester maid) To make these you need to make a new project and use this project as a library. Have you new mode extend one of the existing AI-modes. The only requirement to make it load from a zip it that it needs to contain "Entity_Mode" in its name.

If you are a add-on on creator and you have noticed one of your add-ons is pre-installed and you would like it removed please open an issue and it will be removed promptly.

### Extra notes for adding new models in this version
---
Please have your model class override the following constructor
```java
public ModelClassNameHere(StringBuilder hack) {
	super(hack); // optional line
}
```