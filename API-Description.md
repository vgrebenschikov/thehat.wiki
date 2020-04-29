# Static Pages
* **GET /static/...** - All files under static to be served directly, like http://site.example.com/static/images/logo.png will lead to /static/images/logo.png
* **GET /** - Root path will lead to /static/index.html 

# Create Game
**POST /games** 

Create a new game

request body:
```javascript
{ 
  "name": "Secret Tea", 
  "numwords": 6, 
  "timer": 20 
}
```

response body:

```javascript
{ 
  "id": "ccf5ab95-99c5-485d-bb91-b65d25799fe1", 
  "name": "Secret Tea", 
  "numwords": 6, 
  "timer": 20, 
  "state": "setup" 
}
```

# Get Existing Game
**GET /games/{id}** 

Query existing game

response body:

```javascript
{ 
  "id": "ccf5ab95-99c5-485d-bb91-b65d25799fe1", 
  "name": "Secret Tea", 
  "numwords": 6, 
  "timer": 20, 
  "state": "play" 
}
```
 
* **UPGRADE /ws/{id}** - entry-point for game {id} websocket 

# Web-socket messages
Legend:
* **U** - User (all users)
* **G** - User who guess
* **E** - User who explains
* **S** - Server

| Command    | Dir.   | Message                                   | Comment |
| ---------- | ------ | ----------------------------------------- | -------------------
| name       | U → S  | {<br>  "name": "user-name",<br>"avatar": "uri"<br> }                   | Set player name<br>(move to login phase?) |
| game       | S → U  | {<br>  "id": "gameID",<br>"name": "game name",<br>"numwords": 10,<br>"timer": 20,<br>"state": "play"<br>}     | Greeting on first game connection |
| words      | U → S  | {<br>  "words": [ "w1", "w2" ]<br>}                 | Set player words for the game |
| prepare    | S → U  | {<br>  "players": { "nm1":[0, "//"], "nm2":[3, "//"], ... }<br>}  |  On any new/ready player,<br>send payers info to all  |
| play       | U → S  | { }                                       | Start Game |
| wait       | S → U  | { }                                       | Not all players ready |
| tour       | S → U  | { "tour": 1 }                             | Send to all on tour begin |
| turn       | S → U  | {<br>  "turn": 3,<br>  "explain": "name1",<br>  "guess": "name2"<br>} | Turn N in tour,<br>Who explains and who guess |
| ready      | GE → S | { }                                       | I am ready to guess/explain |
| start      | S → U  | { }                                       | Timer started |
| next       | S → E  | { word: "word" }                          | Next word |
| guessed    | G → S  | { guessed: true }                         | Word was guessed right or not | 
| explained  | S → U  | { word: "explained-word" }                | Word was explained right | 
| missed     | S → U  | { }                                       | Word was explained wrong | 
| stop       | S → U  | { "reason": "timer" }                     | Turn stop, reason timer or empty<br>one more guessed after timeout |
| finish     | S → U  | { "results": ...object... }               | Game is over, [[Game Results]] |
| error      | S → U  | { "error: "id", "message": "xxx" }        | Something went wrong |
| setup      | U → S  | { "numwords": 5, "timer": 15 }            | Setup HatGame parameters |