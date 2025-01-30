# Video tutorials
Perfect masks with cryptomatte & emission passes: ...  
Perfect masks with z-depth: ...  
CSGO map to Element 3D: https://www.youtube.com/watch?v=BqCBHPktTWU  

#
I will show the After Effects & Blender workflow by using CSGO as an example  
For other games process should be similar  

<details>
<summary> Getting started </summary>
<br>

1. Record some CSGO cinematics with a z-depth and camera layer:  
https://github.com/eirisocherry/csgo-editing/wiki/How-to-make-CSGO-edit  
2. Learn how to make perfect 3d tracking in CSGO:  
https://github.com/eirisocherry/csgo-editing/wiki/Perfect-3D-tracking-for-CSGO  
3. [Optional] Relighting tutorial: https://www.youtube.com/watch?v=W4bK-22gUEk  
4. [Optional] Camera Time Remapping tutorial: https://www.youtube.com/watch?v=DuCIjltDq1I  

<br>
</details>



<details>
<summary> AE camera to Blender </summary>
<br>
<pre>

After Effects to Blender export script: https://github.com/adroitwhiz/after-effects-to-blender-export  

1. Export after effects camera via after-effects-to-blender-export script  
![Screenshot_1](https://github.com/eirisocherry/csgo-editing/assets/115040224/468f2b60-78a7-4c92-8c47-0209f18a866e)  
![Screenshot_2](https://github.com/eirisocherry/csgo-editing/assets/115040224/0e6feee6-5954-4ada-8134-92971b0591ea)  
2. Import exported camera to blender via after-effects-to-blender-export addon  
![Screenshot_3](https://github.com/eirisocherry/csgo-editing/assets/115040224/15a35db4-1860-4dd9-8c4c-d9b863fd62d9)  
![Screenshot_4](https://github.com/eirisocherry/csgo-editing/assets/115040224/042c55ba-3b6a-4a38-9171-74946a258204)  
</pre>
<br>
</details>



<details>
<summary> CSGO map to Blender </summary>
<br>

<details>
<summary> >>> Exporting CSGO map and importing it to Blender </summary>
<br>
<pre>

1. Install Blender 4.2.2 (3d software): https://download.blender.org/release/Blender4.2/blender-4.2.2-windows-x64.msi  
2. Download BSPSource (csgo map extractor): https://github.com/ata4/bspsrc/releases  
Extract a CSGO map (ex: de_mirage.bsp) via BSPSource, all you need is .vmf file (mesh of the map)  
3. Install Plumber 1.1.2 (csgo map importer for blender): https://github.com/lasa01/Plumber/releases/tag/v1.1.2  
![Screenshot_84](https://github.com/eirisocherry/csgo-editing/assets/115040224/49e3f953-d9af-47b1-a107-ad14a2671271)  
![Screenshot_83](https://github.com/eirisocherry/csgo-editing/assets/115040224/061ce35c-0352-4a5e-a738-b102984e0726)  
4. Import a CSGO map to Blender via Plumber addon:  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/86dce41b-ff5b-4854-bf2e-bef02be5834e)  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/6af23ea1-3719-4d2c-985f-f6019854e537)  
5. Fix skybox:  ...  

</pre>
<br>
</details>


<details>
<summary> >>> Rotating the map by 90 degrees, so imported after effects camera faces the right direction </summary>
<br>
<pre>

1. Move 3d cursor to the center of the world, so new objects spawn here  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/661933d1-26cd-441c-ad5f-a6e93c43d9ff)  
2. Add a null (empty "plain axes")  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/8ce653a7-403d-472b-8100-02437c2f4277)  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/0a469927-64e3-4301-96cd-e6e7ca582a71)  
3. Select the map  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/3f79d0dd-8cea-418e-acbd-a087c64fb4b1)  
3.1. Holding CTRL select the empty (the latest selected object will be the parent for all previous selections)  
3.2. Make sure you selected everything correctly, press `CTRL + P` and make the empty a parent for the map  
Be patient! The process may take a long time!  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/17d858b5-9dad-4348-9419-014562bfe5ec)  
4. Select the empty and rotate it by 90 degrees    
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/6f5b3233-1a73-4e97-80fd-361f540dcb9d)  

</pre>
<br>
</details>


<br>
</details>



<details>
<summary> Passes </summary>
<br>


<details>
<summary> >>> Emission </summary>
<br>
<pre>

</pre>
<br>
</details>


<details>
<summary> >>> Cryptomatte </summary>
<br>
<pre>

With cryptomatte pass you can mask any objects in 1 click  

ProEXR (ae plugin that allows you to work with .exr): https://www.fnord.com/  
1. Move 'Cryptomatte.aex', 'EXtractoR.aex', 'IDentifier.aex' with replacement to:  
`C:\Program Files\Adobe\Adobe After Effects CC <version>\Support Files\Plug-ins\Effects`  
2. Move 'OpenEXR.aex' with replacement to:  
`C:\Program Files\Adobe\Adobe After Effects CC <version>\Support Files\Plug-ins\Format`  

</pre>
<br>
</details>


<br>
</details>



<details>
<summary> Rendering </summary>
<br>
<pre>

### Super fast renderer settings
Best choise if you only wanna render emission + cryptomatte passes  

Renderer: evee
Samples: 16
Shadows: disabled
Raytracing: disabled

### Render settings
Output folder: any
File format: OpenEXR MultiLayer
Color Depth: Float (Full)
Codec: ZIP (lossless)  // if you wanna compress the size you can choose DWAA (lossy) but it may cause artifacts
![image](https://github.com/user-attachments/assets/a65b699a-8818-4193-b933-d986456675f8)

### Render
![image](https://github.com/user-attachments/assets/c8e83a8d-d130-4eab-bfdb-73ce0ee69e6e)  


<br>
</details>



<details>
<summary> Work in progress... </summary>
<br>

<details>
<summary> >>> Misc </summary>
<pre>

On EEVEE renderer transparent textures appear on z-depth pass incorrectly, to fix this, you need to adjust these two options: 
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/296bc8ec-ffdd-4566-aa6a-1532165ceb59)

</pre>
<br>
</details>


<details>
<summary> >>> Backlot </summary>
<pre>

If you want to add a backlot to the camera:  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/77776327-2c51-4424-bb6f-d1f093956333)  
If you want to see the original colors of the video in a viewport:  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/b564ce21-6ad2-4771-8e57-b985da3cd5f3)  
</pre>
<br>
</details>


<details>
<summary> >>> Z-depth combine </summary>
<br>
<pre>

Blender z-depth + CSGO z-depth  
![yep](https://github.com/user-attachments/assets/26d4bbd0-3904-4b58-8577-14f5aebec201)  

EFX Z Depth Tools (After Effects plugin): https://drive.google.com/file/d/1s9RA8GCvXfkevTXd6VQoXw7LzJasvyyS/view?usp=sharing  

</pre>
<br>
</details>


<br>
</details>



<details>
<summary>  CSGO map to Element 3D </summary>
<br>

### After Effects plugin
Element 3d  plugin): https://www.videocopilot.net/products/element2/  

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
1. Record a cinematic with camera layer enabled and import it to after effects  
2. Extract a csgo map (ex: de_mirage.bsp) with BSPSource, all you need is .vmf file (mesh of the map)  
3. Import a csgo map to blender via plumber addon with 0.01 scale  
4. Export the map as .obj with `501.78` scale  
![Screenshot_85](https://github.com/eirisocherry/csgo-editing/assets/115040224/64e4d8d0-be9a-413f-bc30-d6ecf36921c7)  
![Screenshot_86](https://github.com/eirisocherry/csgo-editing/assets/115040224/46ea17bd-0f97-41a1-95be-97040f678d3b)  
5. Import the .obj into element 3d  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/3a30d04e-219d-41a9-8787-7ec93f35ed06)  
6. Rotate the map by 90 degrees `y 180->270` and set alignment (anchor point) `from model`  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/e10992db-ad5a-4b9c-bf91-8d1113b7571e)  
7. Apply expressions and add slider control with `-11.545` value  
Make sure you camera name is "HLAE CamIO Camera", otherwise expressions will not work.  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/18ac896c-ff2b-4902-a077-b0a7871da24d)  
8. If the imported map doesn't perfectly fit the footage, try different slider control values from `-11.540` to `-11.550`  
8.1. If the map is completely off, make sure you properly imported hlae camera:  
Before importing the camera, composition's fps must be set to the original fps of a footage (ex: 300fps) and time remapping sholdn't be applied.  
9. If you did everything correctly, you can enjoy your perfectly 3d tracked obj map.  

<br>
</details>