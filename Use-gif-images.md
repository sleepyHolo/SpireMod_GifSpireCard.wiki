## Fit GSC to your mod
If your mod uses CustomCard, you can change them with gif images very quickly by using GifSpireCard (GSC) :  

> 1. make sure you [sideload GSC](https://github.com/sleepyHolo/SpireMod_GifSpireCard/wiki/Sideload-GSC) or load it.  
> 2. change your imgUrl in CustomCard's constructor from *.png to *.gif .  

Done.  
### Example?
Hey, maybe you don't believe me. Here is my proof.  
You original code may be like:  
```java
public class Strike_Red extends CustomCard {
    public Strike_Red() {
        super("Strike_R", cardStrings.NAME, "path/to/it/strike_r.png", 1, cardStrings.DESCRIPTION, 
                CardType.ATTACK, CardColor.RED, CardRarity.BASIC, CardTarget.ENEMY);
        ...
    }

... // other methods

}
```
In CustomCard's constructor, change the file you given:  
```java
public class Strike_Red extends CustomCard {
    public Strike_Red() {
        super("Strike_R", cardStrings.NAME, "path/to/it/strike_r.gif", 1, cardStrings.DESCRIPTION, // just change here
                CardType.ATTACK, CardColor.RED, CardRarity.BASIC, CardTarget.ENEMY);
        ...
    }

... // other methods

}
```
The reason is that GSC runs with patches. Patched CustomCard has a GifRender for every instance. When constructor called, it will check whether imgUrl ends with ".gif" or not. If so, your card will render and update image every frame. To minimize heap consumption, all card instances with same imgUrl will get the same GifRender instance.  
## Override other cards
When a new card added to CardLibrary, it will never check its map includes the new cardID or not, which means you can override cards in CardLibrary simply by given your card the same id. Overriding original cards has no problem: your mod is certainly loaded later. If you want to override cards from another mod, things goes into chaos. ModTheSpire will search and load mods in a certain order, but what the order is? Maybe name your mod with a starter 'Z' will work? I'm not sure. Another better choice is using a patch to make sure your cards loaded lastly.