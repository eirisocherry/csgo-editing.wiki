There is some info about what every cfg does, so you can feel more confident while adjusting them.

### _reset.cfg
It allows you to reset all the settings in case you wanna play some mm/faceit, for example  
[!!!] YOU HAVE TO SETUP THIS CFG MANUALLY, IT WON'T MAGICALLY RESET ALL THE SETTINGS TO THE ONES YOU HAD BEFORE

### _core.cfg
Start-up cfg
1. Here you can set up an output folder for your layers and adjust their recording settings
2. You can change a console color (by default the echo color is pink and responses are green)
3. It has demo optimization commands, aliases to execute other cfgs (fe, reset, fake, menu) and some dev logs adjustments 
4. It echoes a menu with a pretty cat
5. Actually, feel free to paste any commands here, they will all be activated once you typed `fe`  
for example you can put this line in _core.cfg: "1abnormal; 6depth; camera"  
it means once you typed `fe` all those layers will be automatically set to record

### _editing.cfg
Main config that activates all other cfgs in this order (_streams.cfg -> _ffmpeg.cfg -> _core.cfg -> _infoediting.cfg)  
(you can activate this cfg by typing `fe`)  
#### This config includes:
1. All (but one) my self-made binds (campath binds, timeskip binds, hud bind)
the last bind is located in _infoediting.cfg, it allows to activate `fe` cfg menu by pressing mouse wheel
2. Demo optimization commands for smoother experience
3. Viewmodel, fov, hud, logs, killfeed settings
4. POV shortcuts (hud0/hud1/hud2/list/see etc...)
5. Aliases to execute other cfgs (pov [_infopov.cfg], sky [_sky.cfg], animate [_infoanimate.cfg], calcs [_calcs.cfg], models [_infomodels.cfg], misc [_infomisc.cfg])

### _infoediting.cfg
Portable in-game wiki for my configs. You can activate this cfg by typing `fe`.

### _streams.cfg
All the layers (audio and camera layers as well) are stored here, each of them has its own code. You can activate this cfg by typing `streams`. 
If you wanna view/adjust the code of a layer, simply press "ctrl + f", type in a layer name (1abnormal, for example) and here you go
feel free to adjust the settings (please, make a copy of this config before making any changes to it, so you can always backup if something went wrong)  

### _ffmpeg.cfg
Includes my own ffmpeg presets that allows you to record csgo demos straight up to ".mp4", ".mov" or ".avi".  
You can activate this cfg by typing `ffmpeg`, it will echo a ton of useful information about these presets).

### _infopov.cfg
Echoes an information about pov cfg. You can activate this cfg by typing `pov`.  
All the pov binds and aliases stored in _editing.cfg

### _sky.cfg
Sky config. You can activate this config by typing `sky`.

### _infoanimate.cfg
Echoes a guide on how to animate specific commands. You can activate this cfg by typing `animate`.

### _calcs.cfg
Calcs config. You can activate this cfg by typing `calcs`.

### _infomodels.cfg
Echoes a guide on how to replace player models. You can activate this cfg by typing `models`.

### _infomisc.cfg
Echoes some interesting commands. You can activate this cfg by typing `misc`.

### _agr.cfg
Agr config. You need it for 3d csgo editing.