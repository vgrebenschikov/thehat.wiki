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
| Command       | Direction      | Message                     | Comment |
| ------------- | -------------- | --------------------------- | -------------------
| setname       | User → Server | `{ "name": "user-name" }`   | Set player name (move to login phase?) |
| newgame       | Server → User | `{ "id": "<game-id>", "numwords": 10 }` | Greeting on first game connection |
| setwords      | User → Server | `{ "words": [ "w1", "w2" }` | Set player words for the game |
| players_ready | Server → User | `{ "players": [ "name1", "name2", ... ] }` |  All players ready, sit in specified order |
| turn          | Server → User | `{ "turn": 1 } | Send to all on turn begin |
| round         | Server → User | `{ "round": 3, "explains": "name1", "guess": "name2" }` | Round N in turn, Who explains and who guess |

