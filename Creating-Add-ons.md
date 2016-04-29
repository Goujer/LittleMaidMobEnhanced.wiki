### Adding Add-ons
While I'm not entirely sure how add-ons are added on I can tell you that directory structure is very important to their operation. Look at other model add-ons and get a feel for how they are setup before taking on your own. Here's a good [example](https://www.dropbox.com/s/mpe0hk9ti1yeirs/littleMaidMob-KemonoMdl1.6.2a.zip?dl=0).
As a side note please know that adding AI-modes is at this time not supported, this will be added in the future though with the hope that it will add maid modes for specific mods. (Ex. Rubber Tree harvester maid)

### Extra notes for adding new models in this version
---
Please have your model class override the following constructor
```java
public ModelClassNameHere(StringBuilder hack) {
	super(hack); // optional line
}
```