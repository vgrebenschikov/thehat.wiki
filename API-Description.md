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
Legend:
* **U** - User (all users)
* **G** - User who guess
* **E** - User who explains
* **S** - Server

| Command    | Dir.   | Message                                   | Comment |
| ---------- | ------ | ----------------------------------------- | -------------------
| setname    | U → S  | {<br>  "name": "user-name"<br> }                   | Set player name<br>(move to login phase?) |
| newgame    | S → U  | {<br>  "id": "gameID",<br>  "numwords": 10 <br>}     | Greeting on first game connection |
| setwords   | U → S  | {<br>  "words": [ "w1", "w2" ]<br>}                 | Set player words for the game |
| prepare    | S → U  | {<br>  "players": [ "nm1", "nm2", ... ]<br>}  |  All players ready,<br>sit in specified order |
| play       | U → S  | { }                                       | Start Game |
| round      | S → U  | { "round": 1 }                            | Send to all on round begin |
| turn       | S → U  | {<br>  "turn": 3,<br>  "explains": "name1",<br>  "guess": "name2"<br>} | Turn N in round,<br>Who explains and who guess |
| ready      | GE → S | { }                                       | I am ready to guess/explain |
| start      | S → U  | { }                                       | Timer started |
| start      | S → E  | { word: "firstword" }                     | Timer started, explain word X |
| start      | S → G  | { guess: true }                           | Timer started, guess word |
| guessed    | G → S  | { right: true }                           | Word was guessed right or not | 
| explained  | S → U  | { word: "explained-word" }                | Word was explained right | 
| missed     | S → U  | { }                                       | Word was explained wrong | 
| stop       | S → U  | { }                                       | Time is out,one guessed <br>command expected after stop |
| finish     | S → U  | { "results": ...see below... }            | Game is over, results below |
| error      | S → U  | { "error: "id", "message": "xxx" }        | Something went wrong |