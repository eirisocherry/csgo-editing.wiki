# Video tutorial: https://www.youtube.com/watch?v=BqCBHPktTWU

### Stuff
BSPSource (csgo map extractor): https://github.com/ata4/bspsrc/releases  
Blender 3.2 (3d software): https://download.blender.org/release/Blender3.2/blender-3.2.2-windows-x64.msi  
Plumber 1.0 (csgo map importer): https://github.com/lasa01/Plumber/releases/tag/v1.0.0  
After Effects 2019  
Element 3d (after effects plugin): https://www.videocopilot.net/products/element2/  

### Settings
Plumber scale `0.01`  
OBJ scale `501.78`  
Element 3d orientation `y 180->270`  
Element 3d alignment `from model`  
Element 3d group position:  
```
x = thisComp.layer("HLAE CamIO Camera").transform.position[0]*effect("Slider Control")("Slider");
y = thisComp.layer("HLAE CamIO Camera").transform.position[1]*effect("Slider Control")("Slider");
[x, y];
```
```
z = thisComp.layer("HLAE CamIO Camera").transform.position[2]*effect("Slider Control")("Slider");
z;
```
Slider control value = `-11.545`  