# 11 july 2023 changelog

1. Layers (streams) were completely revamped 
- Ton of useless layers were deleted
- Old layers were fixed (for example, 2viewmodelALPHA now takes a shadow from world objects)
- Some new layers were added (ex: 5worldNoSkyALPHA - world layer with a transparent sky)
- Layers got better description (i hope) 
- Depth layers were inverted (you don't need to invert it for "fl dof" anymore) 
- All layers are compatible with Better Particles addon now (https://gamebanana.com/mods/421226)
I use p_betterparticlesmod_lesssmoke if anyone wonders
2. M bind speeding up the demo much harder

### Pay attention!
1. Better Particles smoke turns green on normal layers when you record greenscreen layers, so record ALPHA (transparent) layers only
2. All transparent layers being recorded in .mov format
To be able to import .mov footage you have to install the quicktime codec: support.apple.com/kb/dl837?locale=en_US
Transparent .mov only works in after effects or vegas pro 19+
Transparent layers have white outline, to get rid of it apply "Simple Chocker" effect to them in after effects
3. DON'T USE .MP4 AND .MOV TOGETHER OR YOUR LAYERS WILL BE UNSYNCED!
If you wanna keep your layers in sync, either record in .mp4 only or use .mov + .avi combo
PRORESXQ //.mov preset
utAlpha, utTrue, utLossless, utGood //.avi presets
LOSSLESS, GOOD, LITE, LOSSLESS13, GOOD13, LITE13 //.mp4 presets
More information you can find by typing `ffmpeg` in-game

How to install/update cfgs?
Simply download the cfgs and paste them to csgo\cfg
Don't forget to adjust _core.cfg