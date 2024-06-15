```
Helpful detailed guide: https://steamcommunity.com/sharedfiles/filedetails/?id=314801693


────────────────────────────────────────────────────────────────────────────────────────
How to comment?

add "//" before the line

ex: //this line will be ignored by a console
────────────────────────────────────────────────────────────────────────────────────────
Main must know commands:

find <name>
ex: find ragdoll  				//will echo every command that has ragdoll in its name

help <command> 
ex: help host_timescale			//will view the info about host_timescale command

echo "text"
ex: echo "hi, world"			//will echo 'hi, world into' a console

play <path to the sound>
ex: play buttons\bell1			//plays bell sound
http://paste.dy.fi/isy/plain	//sound list

exec <config_name>
ex: exec _editing				//executes _editing.cfg
all configs should be placed here -> "Counter-Strike Global Offensive\csgo\cfg"
!!! very important, they should have .cfg extension, not .txt
if you can't see the extensions -> https://www.youtube.com/watch?v=5CJY7nbjpRk

clear							//clears a console 

https://developer.valvesoftware.com/wiki/List_of_CS:GO_Cvars	//all csgo commands (use f3 to search)
────────────────────────────────────────────────────────────────────────────────────────
What is bind? Bind is the command you use to link a console command to a key.

How to bind?

bind <key> <"command1; command2; commandN">

ex1: bind k "+jump"						//binds jump action to 'k'
ex2: bind m "volume 0; voice_scale 0"   //binds mute actions to 'm'

https://totalcsgo.com/binds/keys						//key codes
Steam\userdata\#########\730\local\cfg\config.cfg		//game config (you can copy binds from here)
────────────────────────────────────────────────────────────────────────────────────────
How to unbind?

unbind <key>	//unbinds a key
unbindall		//unbinds all keyboard keys

ex: unbind k 	//unbinds "k"
────────────────────────────────────────────────────────────────────────────────────────
What is alias?

I would call it trigger, it's the same thing as bind but for words you type in console not for keyboard keys

How to create an alias?

alias <word> <"command1; command2; commandN">

ex1: alias fps "fps_max 120"						//every time you type in 'fps', your fps will be locked at 120
ex2: alias ding "r_cleardecals; play ui\beepclear" 	//every time you type in 'ding', all decals will be cleared and ding sound will be played
────────────────────────────────────────────────────────────────────────────────────────
How to remove an alias?

alias <word>
or you can simply rejoin the game

ex: alias fps 	//will clear the 'fps' alias
────────────────────────────────────────────────────────────────────────────────────────
How to create a toggle alias?

alias "function" "function_on"														//'function' triggers 'function_on' alias
alias "function_on" "<alias function function_off; command2; command3; commandN>"	//'function' triggers 'function_off' now and executes certain commands
alias "function_off" "<alias function function_on; command2; command3; commandN>"	//'function' triggers 'function_on' now and executes certain commands

ex:
alias "botstop" "botstop_on"																								//'botstop' triggers 'botstop_on' alias
alias "botstop_on" "alias botstop botstop_off; bot_stop 1; echo [x] BOTS have been STOPPED; play common\wpn_denyselect"		//'botstop' triggers 'botstop_off' now, stops bots, echoes a text + plays a sound 
alias "botstop_off" "alias botstop botstop_on; bot_stop 0; echo (+) BOTS are MOVING; play ui\beepclear"						//'botstop' triggers 'botstop_on' now, unstops bots, echoes a text + plays a sound 
────────────────────────────────────────────────────────────────────────────────────────
How to create a toggle bind?

Same as toggle alias but you have to bind the main alias

bind <key> "function"																//binds 'function' alias to a key
alias "function" "function_on"														//'function' triggers 'function_on' alias
alias "function_on" "<alias function function_off; command2; command3; commandN>"	//'function' triggers 'function_off' now and executes certain commands
alias "function_off" "<alias function function_on; command2; command3; commandN>"	//'function' triggers 'function_on' now and executes certain commands

ex:
bind p "chat"																					//binds 'chat' alias to "p"
alias "chat" "chat_on"																			//'chat' triggers 'chat_on' alias
alias "chat_on" "alias chat chat_off; cl_chatfilters 63; echo +chat; play ui\beepclear"			//'chat' triggers 'chat_off' now, enables the chat, echoes a text and plays a sound
alias "chat_off" "alias chat chat_on; cl_chatfilters 0; echo -chat; play common\wpn_denyselect"	//'chat' triggers 'chat_on' now, disables the chat, echoes a text and plays a sound
────────────────────────────────────────────────────────────────────────────────────────
How to create a hold bind?

bind <key> "+function" 								//binds '+function' alias to a key (yes, '+' and '-' at the beginning of aliases create a holding bind)
alias "+function" "<command1; command2; commandN>"	//commands that will be activated when you will hold a key
alias "-function" "<command1; command2; commandN>"	//commands that will be activated when you will unhold the key

ex:
bind b "+slow" 																													//binds '+slow' alias to 'b'
alias "+slow" "host_timescale 0; host_framerate 300; demo_resume; mirv_input cfg ksens 0; mirv_input cfg msens 0.12"			//when you hold b, it slowly plays the demo 
alias "-slow" "host_timescale 0; host_framerate 10000000; demo_resume; mirv_input cfg ksens 30000; mirv_input cfg msens 2000"	//when you unhold b, it pauses the demo
────────────────────────────────────────────────────────────────────────────────────────
How to make an alias that will echo mini-ui without creating another config?

alias text "text1; text2; text3; text4; text5; textN"	//main alias that triggers all other aliases
alias text1 "echo place your text here"
alias text2 "echo place your text here"
alias text3 "echo place your text here"
alias text4 "echo place your text here"
alias text5 "echo place your text here"
alias textN "echo place your text here"

But since you can't use double quotes it's not the best solution

Better solution will be using HLAE 'mirv_exec' command

alias text "text1; text2; text3; text4; text5; textN"	//main alias that triggers all other aliases
mirv_exec alias text1 "mirv_exec echo {QUOTE}Place your text between those quotes{QUOTE}"
mirv_exec alias text2 "mirv_exec echo {QUOTE}Place your text between those quotes{QUOTE}"
mirv_exec alias text3 "mirv_exec echo {QUOTE}Place your text {QUOTE2} between those {QUOTE2} quotes{QUOTE}"		//will echo quotes between 'between those', very useful feature since you can't echo quotes using default commands 
mirv_exec alias text4 "mirv_exec echo {QUOTE}Place your text between those quotes{QUOTE}"
mirv_exec alias text5 "mirv_exec echo {QUOTE}Place your text between those quotes{QUOTE}"
mirv_exec alias textN "mirv_exec echo {QUOTE}Place your text between those quotes{QUOTE}"
────────────────────────────────────────────────────────────────────────────────────────
```