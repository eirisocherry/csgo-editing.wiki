# Information

### How to use? 

Activate the command and rejoin the demo:  
`mirv_models replace byWcName add <WhatToReplace> <ReplaceWith>` -> replace a player model  

Example #1:  
`mirv_models replace byWcName add "models/player/custom_player/legacy/tm_phoenix_variantA.mdl" "models/player/custom_player/legacy/tm_anarchist_variantA.mdl"`  
This command replaces phoenix terrorist (varA) model with the anarchist terrorist (varA) model.  

Example #2:  
`mirv_models replace byWcName add "models/player/custom_player/legacy/tm_phoenix\*.mdl" "models/player/custom_player/legacy/tm_anarchist_variantA.mdl"`  
Replaces all phoenix models with anarchist (varA) model.  
The wildcard `\*` means that all models whose paths start with the specified path before `\*` will be replaced.  

`mirv_models replace byWcName print` -> show your replacements  
`mirv_models replace byWcName clear` -> clear your replacements  

### Custom player models  
https://gamebanana.com/mods/cats/7395  
http://gamer-lab.com/eng/source/Player_models/CSGO/Server-Side_Players  
 
### How to replace the models with the custom ones?  
1. Extract custom player's 'models' and 'materials' to the .../csgo  
2. Go to the 'models' folder and find .mdl file  
3. Copy the path to this .mdl starting with models/player/custom_player...  
ex: models\player\custom_player\toppiofficial\genshin\hutao.mdl  
4. Use it as <ReplaceWith>  
ex: mirv_models replace byWcName add "models/player/custom_player/legacy/tm_phoenix\*.mdl" "models\player\custom_player\toppiofficial\genshin\hutao.mdl"  
This command replaces all phoenix terrorist models with the hutao model  
5. Rejoin the demo, enjoy!  

> [!WARNING]  
> 1. You can't replace a viewmodel.  
> 2. After replacing player models, your viewmodel will most likely disappear, so make sure to record the POV before doing any replacements.  




# Player model list (Images by [Adenex](https://www.youtube.com/@AdenexVFX)) 

## Counter-Terrorists

![CT](https://github.com/eirisocherry/csgo-editing/assets/115040224/81c502c7-3fea-4e64-81c8-18239fca46a2)  

### Diver

### FBI

### Gendarmerie

### GIGN

### GSG9

### IDF

### SAS

### ST6

### SWAT

## Terrorists

![T](https://github.com/eirisocherry/csgo-editing/assets/115040224/27093506-66bf-4b0f-9d06-a6f01c0bfaa1)  

### Anarchist

### Balkan

### Jumpsuit

### Jungle Raider

### Leet
```
"models/player/custom_player/legacy/tm_leet\*.mdl"  
"models/player/custom_player/legacy/tm_leet_variantA.mdl"  
"models/player/custom_player/legacy/tm_leet_variantB.mdl"  
"models/player/custom_player/legacy/tm_leet_variantC.mdl"  
...
```

### Phoenix

### Pirate

### Separatist

### Professionals

