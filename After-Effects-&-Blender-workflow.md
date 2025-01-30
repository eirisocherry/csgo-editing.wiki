# Video tutorial: ...

### Benefits  
Why would you do that? What's the point of importing hlae camera to blender?  
- Cryptomatte pass (with this pass in after effects you can mask any object in 1 click)  
- You can properly compose a 3d scene into your 2d footage  

## Tutorial 
<details>
<summary> Getting started </summary>
<br>

1. Record some CSGO cinematics with a z-depth layer:  
https://github.com/eirisocherry/csgo-editing/wiki/How-to-make-CSGO-edit  
2. Learn how to make perfect 3d tracking in CSGO:  
https://github.com/eirisocherry/csgo-editing/wiki/Perfect-3D-tracking-for-CSGO  
3. Relighting tutorial: https://www.youtube.com/watch?v=W4bK-22gUEk  
4. Camera Time Remapping tutorial: https://www.youtube.com/watch?v=DuCIjltDq1I  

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