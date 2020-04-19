# Game States
* **ST_SETUP** - Game doesn't start. Players log in
* **ST_PLAY** - Game started
* **ST_FINISH** - Game finished


# Player States
## When Game in ST_SETUP
* **ST_UNKNOWN** - Player unknown (haven't logged in yet)
* **ST_WORDS** - Waiting for words from player
* **ST_WAIT** - Player waiting for game start
## When Game in ST_PLAY
* **ST_WAIT** - Player waiting for his move
* **ST_BEGIN** - Begin of turn, player selected in pair
* **ST_READY** - Player ready to start turn
* **ST_PLAY** - Playing (timer runs)
* **ST_LAST_ANSWER** - Waiting for last explanation results (time is out)
## When Game in ST_FINISH
* **ST_FINISH** - Finishing game

# State Diagram
![](https://github.com/vgrebenschikov/thehat/blob/master/doc/state-diagram.png)