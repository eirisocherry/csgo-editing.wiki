# 6 january 2024 changelog

### How to install/update cfgs?  
Simply download the cfgs and paste them to csgo\cfg  
Don't forget to adjust `_core.cfg`  

### Bugs
1. Changed recording presets in `_core.cfg` from `good` and `lossless` to `good13` and `lossless13`, because some gpu's don't support multi-layer recording with these presets.  
If you have no issues with `good` and `lossless`, then switch them back in `_core.cfg`.  
2. Disabled `shouldForceNoVisOverride` on almost every layer, because this function causes crashes on de_inferno and unhides small 3d skybox that is visible through the walls.  
If anyone wondering: when this function is enabled (set to 1), it removes the black screen when you fly into the wall.  
3. Disabled glow/lamps/garland on particle layers.  
4. Fixed `5wh` layer. Now you able to record it.  
5. Renamed `5abnormalNoSkyNoViewmodelALPHA` to `5abnormalNoSkyNoGunALPHA`, cuz it was causing `Alias name is too long` error. Now you can use it as well!  

### New HLAE 2.153.1 feature
Type in `fe`, `advanced`. There will be the new `mirv_input cfg rotLocalSpace 1` command.  
![Screenshot_5](https://github.com/eirisocherry/csgo-editing/assets/115040224/9e1350c2-5ea8-46b3-af7f-0ab090d6f9dc)  

### New layers
`1abnormalNOSMOKE` // normal layer without smoke, hud and flash  
`6depthEXR` // advanced 24bit depth map for after effects (it has insanely big size, but the depth is very smooth)  
![Screenshot_4](https://github.com/eirisocherry/csgo-editing/assets/115040224/84ff5b5b-8a66-456a-b1a7-400e46aa312f)  

### Depth map change
Increased `depthVal` from `2048` to `4096` on all depth maps (6depth, 6wdepth, 6depthNoViewmodel). You can change this parameter in `_streams.cfg`.  

`depthVal` is the distance to the farest object on the depth map. If `distance to an object` > `depthVal distance`, then the object won't be drawn on the depth map.  
Why not to use a huge number (ex: 999999) for this parameter then? Because the depth map will look ugly! But you need to keep it clean, so all effects, which are using depth, will work properly.  

> [!TIP]
> If you don't wanna see `particular [trapcode suit for after effects]` particles through the walls, then choose your depth map and set `z at black` to `4096`, this parameter must be equal to `depthVal`.  
![Screenshot_3](https://github.com/eirisocherry/csgo-editing/assets/115040224/290b5a13-a80d-4cc8-9001-fe6d5c0a8d53)

### Link
Fake demo cfgs and hlae cfgs will be in the same archive from now.  

### Fake demo configs (_fake.cfg, _items.cfg)
1. Delayed dropped weapons clean up from 15 to 30 seconds (`sm_barrearmas_interval 30` -> `sm_barrearmas_interval 60`)  
2. Changed slow down from x0.5 to x0.2 (because killing bots that are bhoping/hitting 360s is hard)  
`bind "mouse5" "toggle host_timescale 0.5 1"` -> `bind "mouse5" "toggle host_timescale 0.2 1"`
3. Deleted knife aliases from `_items.cfg`, because new knife plugin update broke them.  
4. Deleted `I` `[` `]` binds that were for `!skins` `!knife` and `!gloves`. It's much easier to type all these words in chat, rather than remember what keys they bounded to.  
5. New useful command that allows you to ignore flashbangs: `mat_fillrate 1`  
![Screenshot_6](https://github.com/eirisocherry/csgo-editing/assets/115040224/0c0e134f-1d2c-429a-b051-0171677b4065)  

# 11 july 2023 changelog

1. Layers (streams) were completely revamped  
- Ton of useless layers were deleted  
- Old layers were fixed (for example, 2viewmodelALPHA now takes a shadow from world objects)  
- Some new layers were added (ex: 5worldNoSkyALPHA - world layer with a transparent sky)  
- Layers got better description (i hope) 
- Depth layers were inverted (you don't need to invert it for "fl dof" anymore)   
- All layers are compatible with Better Particles addon now (https://gamebanana.com/mods/421226)  
I use p_betterparticlesmod_lesssmoke if anyone wonders  
2. M bind speeding up the demo much faster  

### Pay attention!  
1. Better Particles smoke turns green on normal layers when you record greenscreen layers, so record ALPHA (transparent) layers only  
2. All transparent layers being recorded in .mov format  
To be able to import .mov footage you have to install the quicktime codec: https://support.apple.com/kb/dl837?locale=en_US  
Transparent .mov only works in after effects or vegas pro 19+  
Transparent layers have white outline, to get rid of it apply "Simple Chocker" effect to them in after effects  
3. DON'T USE .MP4 AND .MOV TOGETHER OR YOUR LAYERS WILL BE UNSYNCED!  
If you wanna keep your layers in sync, either record in .mp4 only or use .mov + .avi combo  
PRORESXQ //.mov preset  
utAlpha, utTrue, utLossless, utGood //.avi presets  
LOSSLESS, GOOD, LITE, LOSSLESS13, GOOD13, LITE13 //.mp4 presets  
More information you can find by typing `ffmpeg` in-game  