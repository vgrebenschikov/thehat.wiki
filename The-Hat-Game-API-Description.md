# Static Pages
* **GET /static/...** - All files under static to be served directly, like http://site.example.com/static/images/logo.png will lead to /static/images/logo.png
* **GET /** - Root path will lead to /static/index.html 

# http requests
* **POST /login** - form submitted here, data:
`{
   "login": "login-name",
   "password": "password"
}` 
* **POST /logout** - to close sessions 

* **UPGRADE /ws** - entry-point for websocket 

# Web-socket messages
U - User (all users)
G - User who guess
E - User who explains
S - Server
| Command    | Dir.   | Message                                   | Comment |
| ---------- | ------ | ----------------------------------------- | -------------------
| setname    | U → S  | { "name": "user-name" }                   | Set player name (move to login phase?) |
| newgame    | S → U  | { "id": "<game-id>", "numwords": 10 }     | Greeting on first game connection |
| setwords   | U → S  | { "words": [ "w1", "w2" }                 | Set player words for the game |
| all_ready  | S → U  | { "players": [ "name1", "name2", ... ] }  |  All players ready, sit in specified order |
| turn       | S → U  | { "turn": 1 }                             | Send to all on turn begin |
| round      | S → U  | { "round": 3, "explains": "name1", "guess": "name2" } | Round N in turn, Who explains and who guess |
| ready      | GE → S | { }                                      | I am ready to guess/explain |
| start      | S → U  | { }                                       | Timer started |
| start      | S → E  | { word: "firstword" }                     | Timer started, explain word X |
| start      | S → G  | { guess: true }                           | Timer started, guess word |
| guessed    | G → S  | { right: true }                           | Word was guessed right or not | 
| explained  | S → U  | { word: "explained-word" }                | Word was explained right | 
| missed     | S → U  | { }                                       | Word was explained wrong | 
| stop       | S → U  | { }                                       | Time is out, one guessed command expected after stop |

