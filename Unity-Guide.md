To get the needed models into your game you need to open your AssetBundle you made using the ModLoader guide.

## Assets_Guide:
- grap all files under "needed Unity files" from the Source.
- open your Asset Bundle and paste them all into your Unity Assets.
- make sure the textures of the object are loaded
- create a prefab like you would for all files and name it "bolt_nut" -> final name is then bolt_nut.prefab
- add the prefab to your AssetsBundle so that it can be loaded in code.
- add a Collider (I used the Sphere Collider, just make sure it is big enouth (best to do like in the picture))

See the image for reference. If you are done continue to the next Material_Guide 
![](https://github.com/DonnerPlays/ScrewablePartAPI/blob/master/Guide-Images/Unity-Guide_Assets.png)

## Material_Guide:
- go into your AssetsBundle folder "Materials"
- check and make sure a file named "bolt-texture.mat" is created and that it has a texture
- add it to your AssetsBundle too!

See the image for reference. If you are done continue to the Code Guide
![](https://github.com/DonnerPlays/ScrewablePartAPI/blob/master/Guide-Images/Unity-Guide_Materials.png)


### You should be done with your AssetsBundle now. Build it and replace your old one like you would when changing parts.
### You can now continue to the Code Guide