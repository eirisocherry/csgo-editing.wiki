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
Slider control value `-11.545`  

## Step by step  
1. Record some cinematics with camera layer enabled and import it to after effects:  
https://github.com/eirisocherry/csgo-editing/wiki/How-to-record-CSGO%3F  
https://github.com/eirisocherry/csgo-editing/wiki/Perfect-3d-tracking-for-CSGO-in-After-Effects 
2. Extract a csgo map (ex: de_mirage.bsp) with BSPSource, all you need is .vmf file (mesh of the map)  
3. Install Plumber 1.0 addon for blender 3.2  
![Screenshot_84](https://github.com/eirisocherry/csgo-editing/assets/115040224/49e3f953-d9af-47b1-a107-ad14a2671271)  
![Screenshot_83](https://github.com/eirisocherry/csgo-editing/assets/115040224/061ce35c-0352-4a5e-a738-b102984e0726)  
4. Import a csgo map into blender via this addon  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/86dce41b-ff5b-4854-bf2e-bef02be5834e)
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/6af23ea1-3719-4d2c-985f-f6019854e537)
5. Export map as .obj  
![Screenshot_85](https://github.com/eirisocherry/csgo-editing/assets/115040224/64e4d8d0-be9a-413f-bc30-d6ecf36921c7)
![Screenshot_86](https://github.com/eirisocherry/csgo-editing/assets/115040224/46ea17bd-0f97-41a1-95be-97040f678d3b)
6. Import the obj map into element 3d  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/3a30d04e-219d-41a9-8787-7ec93f35ed06)
7. Rotate the map by 90 degrees `y 180->270` and set alignment (anchor point) `from model`  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/e10992db-ad5a-4b9c-bf91-8d1113b7571e)
8. Apply expressions and add slider control with `-11.545` value  
Make sure you camera name is "HLAE CamIO Camera", otherwise expressions will not work.  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/18ac896c-ff2b-4902-a077-b0a7871da24d)  
9. If the imported map doesn't perfectly fit the footage, try different slider control values from `-11.540` to `-11.550`  
9.1. If the map is completely off, make sure you properly imported hlae camera:  
Before importing the camera, composition's fps must be set to the original fps of a footage (ex: 300fps) and time remapping sholdn't be applied.  
10. If you did everything correctly, you can enjoy your perfectly 3d tracked obj map.  