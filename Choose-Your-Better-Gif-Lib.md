This page will describe differences between GifTheSpireLib (GTSL) and GifSpireCard (GSC) to help modders who want to add gif animation to find the better one (based on their demands).  
Typically, I will never do mods that others have done. But I searched GifTheSpireLib in workshop after I did core of GifSpireCard. Embarrassment.  
> GTSL's GitHub repository page: https://github.com/lobbienjonsji/GifTheSpire  
> GTSL's Steam workshop page: https://steamcommunity.com/sharedfiles/filedetails/?id=1685625583  

I have never used GTSL. All infomation of GTSL from [GTSL's wiki](https://github.com/lobbienjonsji/GifTheSpire/wiki). If something goes wrong, please tell me and I will correct it.  
# Where to add animation
If you want to add animation everywhere, please use GTSL.  
GifTheSpireLib supports custom animation for backgrounds, cards, events, and ui (animation in front, from GTSL wiki), while GSC only supports animation for cards.  
  
If you want to add animation to cards only, you can use either. For me, I recommend GSC, for GSC is easier to write code.  
# Which assets you use
Note: you can change your assets easily, so this part depends on which assets you want to use. For example, GTSL offers a way to turn .gif files to sprite sheets.  
  
GTSL needs sprite sheets, while GSC needs .gif files. You can choose what you like.  
# Dependency or not
GTSL must be added as a dependency, while GSC needs to be sideloaded. But GTSL is very small (11MB), while GSC is really big (GSC includes .gif files).  
<small>To be honest, I like the smaller GTSL.</small> This part should never change your option.  
# New project or not
In this part, I assume you just want to add animation into cards. (If not, use GTSL please.)  
If your project is old, GSC can be applied with less changes in code (than GTSL). You just need to change the imgUrl in CustomCard, and things will be done by patches on `basemod.abstracts.CustomCard`. If use GTSL, you sholud call the `.create()` method for every instances of GifAnimation. 

If your project is new, you can use what you want.  
# Control animation or not
In the runtime of STS, you can change the visibility, frame duration, looping of an animation in GTSL. But in GSC, you can control none.  