# HatGame
* **ST_SETUP** - Game doesn't start. Players log in.
* **ST_PLAY** - Game started.
* ST_TURNSTART -  Explainer/guesser selected, waiting for them to be ready. 
* ST_TURN - Timer is running!
* ST_AFTERTURN - Time us up, prepare for next turn.
* **ST_FINISH** - Game finished.


# Player
* **ST_UNKNOWN** - Player unknown (haven't logged in yet).
* **ST_WORDS** - Waiting for words from player.
* **ST_WAIT** - Player waiting for his move.
* **ST_BEGIN** - Begin of turn, player selected in pair.
* **ST_READY** - Player ready to start turn.
* **ST_PLAY** - Playing (timer runs).
* **ST_LAST_ANSWER** - Waiting for last explanation results (time is out).
* **ST_FINISH** - Finishing turn.

# State Diagram
![](https://github.com/vgrebenschikov/thehat/blob/master/doc/state-diagram.png)