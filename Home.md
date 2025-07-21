Welcome to the SpireMod_GifSpireCard wiki!  
This wiki will tell you how to use GifSpireCard as a tool on your own mod. Note: GifSpireCard is not a welldone tool mod, you may face some fatal problem when using it. If that happened unluckly, please using issues and PRs to let me know. Thanks!  

# Build
Please change your Steam's path in line 17 of [pom.xml](https://github.com/sleepyHolo/SpireMod_GifSpireCard/blob/main/pom.xml): 
```
        <Steam.path>D:/SteamLibrary/steamapps</Steam.path>
```
Dependencies (say BaseMod) are located by local path of steam workshop. Thus, please make sure you subscribe to them. Or you can change the paths in `<dependency></dependency>`.