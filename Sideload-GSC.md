# Sideload GSC
## Why use sideload
.gif files are much bigger than .png files. When GifSpireCard (GSC) completes all 75 cards of Ironclad, it will reach 150MB. Using GSC as a dependency of your mod means all cards in GSC need to load, while sideload GSC will only load patches (almost) in GSC.  
### Example
To sideload GSC, please using @SpireSideload:  
```java
@SpireInitializer
@SpireSideload(modIDs = {"GifSpireCard"})
public class YourModInitializer implements .. {
    ...
}
```
For more infomation, please read [SpireSideload-ModTheSpire](https://github.com/kiooeht/ModTheSpire/wiki/SpireSideload)  
## Note
When you add @SpireSideload and your player download GSC, ModTheSpire will load patches in GSC even if GSC is not chosen in the mod list. But what will happen if GSC does not exist? Well, no fatal crush here. CustomCard can load a .gif file as card image, but the game will only render the first frame of the gif. Or, your gif can not move, but the game will run well. Thus, please **not** write GSC as your dependency everywhere -- your ModTheSpire.json, your steam page, etc, for avoiding potential misunderstandings.