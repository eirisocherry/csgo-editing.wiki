# work in progress...

# Video tutorial: 

### Benefits  
Why would you do that? What's the point of importing hlae camera to blender?  
- Cryptomatte pass (with this pass in after effects you can mask any object in 1 click)  
- You can properly compose a 3d scene into your 2d footage  

### Stuff
BSPSource (csgo map extractor): https://github.com/ata4/bspsrc/releases  
Blender 3.2 (3d software): https://download.blender.org/release/Blender3.2/blender-3.2.2-windows-x64.msi  
Plumber 1.0 (csgo map importer): https://github.com/lasa01/Plumber/releases/tag/v1.0.0  
After Effects 2019  
After Effects to Blender export script: https://github.com/adroitwhiz/after-effects-to-blender-export  
EFX Z Depth Tools: https://drive.google.com/file/d/1Io_iAaDzJjf464NgjyCCYAO_bGz5Q8B1/view


## Step by step  
<details>
<summary> Recording </summary>
<pre>

Record some cinematics with camera layer enabled and import it to after effects:  
https://github.com/eirisocherry/csgo-editing/wiki/How-to-record-CSGO%3F  
https://github.com/eirisocherry/csgo-editing/wiki/Perfect-3d-tracking-for-CSGO-in-After-Effects  
</pre>
<br>
</details>



<details>
<summary> Exporting AE camera to blender </summary>
<pre>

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
<summary> Exporting csgo map and importing it to blender </summary>
<pre>

1. Extract a csgo map (ex: de_mirage.bsp) with BSPSource, all you need is .vmf file (mesh of the map)  
2. Install Plumber 1.0 addon for blender 3.2  
![Screenshot_84](https://github.com/eirisocherry/csgo-editing/assets/115040224/49e3f953-d9af-47b1-a107-ad14a2671271)  
![Screenshot_83](https://github.com/eirisocherry/csgo-editing/assets/115040224/061ce35c-0352-4a5e-a738-b102984e0726)  
3. Import a csgo map into blender via this addon  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/86dce41b-ff5b-4854-bf2e-bef02be5834e)  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/6af23ea1-3719-4d2c-985f-f6019854e537)  
4. Fix skybox  
</pre>
<br>
</details>



<details>
<summary> Rotating the map by 90 degree, so imported after effects camera faces the right direction </summary>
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
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/17d858b5-9dad-4348-9419-014562bfe5ec)
4. Select the empty and rotate it by 90 degrees    
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/6f5b3233-1a73-4e97-80fd-361f540dcb9d)
</pre>
<br>
</details>



<details>
<summary> Fixing skybox and transparent textures </summary>
<pre>

On EEVEE renderer transparent textures appear on z-depth pass incorrectly, to fix this, you need to adjust these two options: 
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/296bc8ec-ffdd-4566-aa6a-1532165ceb59)
</pre>
<br>
</details>



<details>
<summary> Rendering </summary>
<pre>

If you want to add a backlot to the camera:  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/77776327-2c51-4424-bb6f-d1f093956333)  
If you want to see the original colors of the video in a viewport:  
![image](https://github.com/eirisocherry/csgo-editing/assets/115040224/b564ce21-6ad2-4771-8e57-b985da3cd5f3)  
</pre>
<br>
</details>

<details>
<summary> Z-depth combine in blender </summary>
<pre>
 
![Screenshot_47](https://github.com/eirisocherry/csgo-editing/assets/115040224/765b5284-a464-4d67-a4d0-ee1e8c22f090)
</pre>
<br>
</details>

<details>
<summary> Z-depth combine in after effects </summary>
<pre>

EFX Z Depth Tools...
</pre>
<br>
</details>



<details>
<summary> Cryptomatte pass </summary>
<pre>

ProEXR: https://www.fnord.com/  
</pre>
<br>
</details>



<details>
<summary> 3d point triangulator </summary>
<pre>
 
</pre>
<br>
</details>



<details>
<summary> After Effects Camera Time Remapping </summary>
<pre>
 
</pre>
<br>
</details>
