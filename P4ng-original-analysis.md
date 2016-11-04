# First analysis for P4ng

P4ng is a 4 player off and online version of the classic pong game.

## 1. Terminology
- __Client__ refers a program executed on the user side.
At first it should be a native application, but it might be ported to a web browser too.
The __Client__ carries the actual game logic and the lobby logic.

- __Server__ refers to a program running on a server, serving as central point for communication and organisation between __clients__.
The __server__ carries none of the game logic, it only deals with the lobby logic of the application:
  - it records the presence of players and stores them in the __lobby__.
  - it manages the protocol for starting a game
  - it transmits to __clients__ the realtime informations necessary for a game it receives from other __clients__
  - it might also manage a database of players and scores though this is not a primary goal for the application

- __"Game"__ refers to a instance of the game being currently played.
The use of quotation marks in documentation is mandatory to make a difference between an instance and the game in itself (__"game"__ == a game of P4ng, game == P4ng itself).

- __Lobby__ refers to the object which manages connection to the server, joining and creating __"games"__, players identifying mechanisms (determining name and id), optionally highscores and ranking crud, inter-player communication, etc...

## 2. Choice of technology
It seems that the best choice for the developpement of P4ng is the use of the Javascript stack
- It allows easy portability of the __client__ to a web browser
- It allows easy portability of the native app between operating systems
- It allows easy communication between __client__ and __server__ through the use of JSON to carry data
- It eases developpement by permitting the reuse of server parts for the client and vice-versa
- Javascript's web oriented nature fits an online game well

### _2.A. Client_
The __client__ should be developped using:
  - EcmaScript 6 specifications, because they're awesome.
  - Electron, to make a native application.
  - socket.io, for communication with the __server__.
  - HTML5 canvas for the game part of the graphics.

### _2.B. Server_
  The __server__ should be developped using:
  - EcmaScript 6 specifications, because they're awesome.
  - socket.io, for communication withe the __clients__.  

In the case where - for unforeseeable reasons - Javascript couldn't be used, the __server__ should be developped in Java, using:
  - Genson, for the translation of JSONs into POJOs.
  - A short research shows that [this](https://github.com/mrniko/netty-socketio) seems to be the best options for communication with the __client__ side of socket.io.
  The use of an alternative is left to the discretion of the developpers.  

In the case where the use of Java proves to be innefficient, a demand to reconsider their decision should be made to the unforeseeable reasons.

## 3. Architecture

### _3.A. Communication objects_
The game will use mostly __player__ objects to communicate.

A minimal player JSON will look like this:
```javascript
{id: 47}
```
A full blown player JSON could look like this (full blown should never be used):
```javascript
{
  id: 47,
  name: "Jacques",
  gameId: 47,
  coord: 21,
  side: 3,
  rank: 1,
  score: 10
}
```
- On the __server__, players are identified by __id__ and host ("host" meaning which socket it uses).
No two id can be the same on the __server__.
The name is also stored on the __server__ but not used as an identifier, this means several players can have the same name.
Id's are attributed by the __server__.
- On the __client__, players are identified by __id__ in the game logic and by name in the GUI.
- A __"game"__ is identified by the id of the player that created it.
- __side__ is which side the player is on.
It's a number from 0 to 3.
__side__ only represents the place of a player regarding to the others, clockwise: 0 has 1 on its left, 3 on its right and 2 in front. It means that the four pseudo-screenshots in fig. 1 are valid representation of the same __"game"__ at the same time.
- __coord__ corresponds to where the player's paddle is located on the player's side, still clockwise (0 to max is green to red on fig. 1).
- __rank__ is the player's ranking in the potential database.
- __score__ is the player's score
- other propriety might be added if the need arises

![fig. 1 - pseudo-screenshots](https://github.com/jy95/P4ng/blob/master/img_1.png?raw=true "fig. 1")  
_A, B, C and D are pseudo-screenshots of the same "game" at the same moment. The screenshot part is the black square, the rest is there as metadata._

### _3.B. Client_
  As is the use in Nodejs developpement, the application should be divided in several modules:
  - __game-logic.js__, containing the actual game logic (paddles and ball behavior) and __"game"__ state.
  - __game-view.js__, used to render on screen the current state of the game contained in __game-logic.js__
  - __game-to-server.js__, whose responsibility is to update __server.js__ with data from __game-logic.js__
  - __server-to-game.js__, whose responsibility is to update __game-logic.js__ with data from __server.js__
  - __game-controller.js__, whose responsibility is to manage everything keyboard/controller related
  - __lobby-logic.js__, where the logic behind the creation of a game and information regarding other players are stored
  - __lobby-view.js__, used to render the data and functionalities offered by __lobby-logic.js__
  - __server-to-lobby.js__, whose responsibility is to update __lobby-logic.js__ with info received from the server
  - __lobby-to-server.js__, whose responsibility is to update __server.js__ with info received from lobby.js
  - __lobby-controller.js__, used to transmit changes in the graphical interface to __lobby-logic.js__


  The application thus follows an MVC pattern, where the modules which file name contain _logic_ are the Models, _view_ are the Views, _to-server_, _server-to_ and _controller_ are the Controllers.
  The directory architecture should reflect that.

  ![fig. 2 - orga mvc](https://github.com/jy95/P4ng/blob/master/orga_mvc_1.png?raw=true "fig. 2")  
  _The arrows shows who is listening to who, meaning the dataflow actually goes the opposite way: some data goes from game-logic.js to game-view.js, and other data go from game-controller.js to game-logic.js.  
  Server.js could be considered part of the model, but I feel like he's a bit of a weirdo so I made it purple because it's the color of weird people like Gogol Bordello._

  A __main.js__ module should also be created to initiate components.

  __game-logic.js__ should expose the following methods:

```javascript
// called by main, sets everything that has to be set
initGameLogic(confObj)
// called by lobby-logic, does nothing during a "game"
initGame({id})

// called by lobby-logic, returns a boolean, does nothing during a "game"
setPlayer({id, side})

// called by game-to-server
startGame(angle)

// listener method
// called by game-control and game-to-server to move players around
update({id, coord})

// listeners are updated every 50 milliseconds
// listeners are game-to-server and game-to-screen
setListener(listener)
```
  __game-to-screen.js__ should expose the following methods:

```javascript
// called by main, sets everything that has to be set
initGameToScreen(confObj)

// listener method
// updates the screen when called
// pushing or pulling state is left to the programmers' discretion
update()

// listeners are updated on every key event
setListener(listener)
```
  __game-to-server.js__ should expose the following methods:

```javascript
// called by main, sets everything that has to be set
initGameToServer(confObj)

// listener method
// tells the server ONLY the local players' new position
// pushing or pulling state is left to the programmers' discretion
update()

// listeners are updated every time the server sends a position for a player
setListener(listener);
```
  __game-control.js__ should expose the following methods:

```javascript
// called by main, sets everything that has to be set
initGameControl(confObj)

// listener method
// called by game-to-screen on every event
update(event);

// listeners are updated every time the game-to-screen emits a meaningful event
// example: on left arrow keydown event, say "start moving left", on left arrow keyup event, say "stop moving"
setListener(listener);
```
  __lobby-logic.js__ should expose the following methods:

```javascript
// called by main, sets everything that has to be set
initLobbyLogic(confObj)

// listener method
// called by lobby-to-server and lobby-control
// updates its internal state
// pushing or pulling state is left to the programmers' discretion
update();

// listeners are updated every time the GUI emits a meaningful event
setListener(listener);
```
  __lobby-to-screen.js__ should expose the following methods:

```javascript
// called by main, sets everything that has to be set
initLobbyToScreen(confObj)

// listener method
// called by lobby-logic
// updates the GUI with the lobby-logic state
// pushing or pulling state is left to the programmers' discretion
update();

// listeners are updated on every document event
setListener(listener);
```
  __lobby-to-server.js__ should expose the following methods:

```javascript
// called by main, sets everything that has to be set
initLobbyToServer(confObj)

// listener method
// called by lobby-logic
// tells the server the new lobby-logic state
// pushing or pulling state is left to the programmers' discretion
update();

// listeners are updated everytime the server sends in information from its records of the lobby's state
setListener(listener);
```
  __lobby-control.js__ should expose the following methods:

```javascript
// called by main, sets everything that has to be set
initLobbyControl(confObj)

// listener method
// called by lobby-to-screen on every event
update(event);

// listeners are updated everytime lobby-to-screen contains new meaningful information
setListener(listener);
```


### _3.C. Server_

__Server__ will receive two kind of data, in JSON form:
- __"Game"__ data, which will consist in every __client__ currently partaking in a running __"game"__ sending the position of its local players every 50ms.
The __server__ will then retransmit said data to every other __client__ needing that data (meaning a maximum of 3 retransmission for one set of data received).
The JSON will look like this:

  ```javascript
{id : 47, coord: 21}
```
The server will be able to infer which __clients__ are interessed in those data by keeping in memory which __client__ belongs to which __game__.

- __Lobby__ data, which will consists in commands sent from __clients'__ __lobby-to-server__ module.
Those commands will have repercussions on the local representation of the lobby, and said repercussions will be transmitted to the __clients__ present in the lobby.
Those commands will take the following form:
  - Asking for an id:
  ```javascript
  {name: "Jacques", id: -1}
```
it will return the same object with the new attributed id instead of -1 and add a new player to the lobby.

  - Creating a game:
  ```javascript
  {id: 47, gameId: 47}
```
This will create a __"game"__, enroll player 47 in it and remove player 47 from the lobby.

  - Joining a game:
  ```javascript
  {id: 47, gameId: 69}
```
If __"game"__ 69 exists and is accessible, player 47 will added to that __"game"__ and removed from the lobby, and the server will return the samed JSON to its sender.  
Else, the __server__ will return the same JSON but with __gameId__ set to -1.

  - Leaving a __"game"__:
  ```javascript
  {id: 47, gameId: -1}
```
If the __"game"__ hasn't started and the player is also the creater of the __"game"__, the __"game"__ is cancelled and every __player__ already enrolled is returned to the lobby.
Else, only the __player__ is leaving the __"game"__ and returned to the lobby, and if it has already started, the __player__ is considered having lost.

  - Starting a __"game"__:
  ```javascript
  {gameStart: 0.8}
```
  When the __"game"__ creater decides it's time to start, it sends the __server__ an angle in radians at which the ball will be launched from the middle of the field.
  When the __server__ sends that JSON to everyone (including the creater), that is the start signal.

  - Notifying the end of a __"game"__:
  ```javascript
  [{id: 47, score: 10},{id: 69, score: 8},{id: 9001, score: 5},{id: 1337, score: 1}]
```
When a __"game"__ ends, every __clients__ involved sends that array containing __players__ with the __score__ attribute defined. The __server__ can avoid cheating by choosing the score most commonly attributed to a __player__, and then updates potential database and such.


## 4. Various remarks
1. Paddle behavior:
  - the middle of the paddle should send back the ball at an angle where the incoming angle's sinus equals the negative value of the outgoing sinus (I ain't to good with math so I'm not sure it makes sense, visualisation [here](https://www.mathsisfun.com/algebra/trig-interactive-unit-circle.html "Math is fun my ass") might help).  
  For example (with degrees 'cause it's easier):
    - 0° comes out at 0 °
    - 30° comes out at 330°
    - 300° comes out at 60°
  - The more it goes away from the center, the more it adds degrees to that output angle.  
  Example:
    - 0° slightly on the left of the paddle comes out at 5°
    - 0° slightly on the right of the paddle comes out at 355°

2. However, said behavior will cause many issues with realtime because each client will compute the angle using its current position for the paddle, which might not be the same as the actual position of said paddle, meaning discrepancies will happen between the state on the client of the hit paddle and the clients of the other players.
Those discrepancies might grow bigger each time the paddle is hit.  
__Please try to find a solution before reading what follows.__    
  Right now I can think of one solution to help with that:
  - Each client will keep the coordinate of its paddle it advertised last, and use that for computing.  
  There's still an issue because we're not sure the last coordinate we sent has already been received by the others.

  - So, if The client whose paddle has been hit uses coordinate "t", when it sends coordinate "t+1", it can set a flag saying it used the previous coordinate as computing basis.  
  If the other client got it right, they do no shit, else they correct the ball's position instantly.  

  I didn't write it in the doc because I'm not sure it's the best solution possible, experience will tell I guess.  

3. The ball speed will increase slightly every time it hits a paddle, restarting at its original speed when a point is scored.

4. The details of the lobby implementation should be analysed by the server side developpers, but server and client lobby will be very similar, especially if they're both in JavaScript.

5. At first everyone with a client can connect, but authentication in the future should be taken into account when developping both client and server (necessary to have fixed ID's for players, which are necessary for keeping track of highscores and ranking).

6. How does the app handle offline "games"?

7. In case not enough player join the "game", do we allow starting anyway? Are the missing players replaced by walls? Maybe "AI" player later?
