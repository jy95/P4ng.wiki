# Synchronizing strategy
Since this game can be played online, small discrepancies can appear because of latency.
It is thus very important to plan a strategy to ensure that every player is in the same state at the same point in time.

## A. The issue at hand
Luckily the game is very simple and so only one point can be problematic: the collision of the ball with the paddle.
For a simple example, we will take a game with only two players.
Each player updates its state every X ms, let's say 17 ms because it's probably the value we'll use.

### A.1. the non-problematic case

The states of each player at the beginning can be represented as such:

|  | Jacques | Theodor |
|:---|:---:|:---:|
| **Jacques's paddle position** | j | j |
| **Theodor's paddle position** | t | t |
| **ball position** | b | b |

So now 17ms went by and both players update their state and send it.
The ball position is computed using a function taking only the previous state of the ball

|  | Jacques | Theodor |
|:---|:---:|:---:|
| **Jacques's paddle position** | j' | j |
| **Theodor's paddle position** |t| t'|
| **ball position** | b' = f(b) | b'= f(b) |

As you can see, they don't know yet the other player's position, that's where the discrepancy exists, but it is a minor one and not problematic yet.

Now the user receive each other's state and everything goes back to normal.

|  | Jacques | Theodor |
|:---|:---:|:---:|
| **Jacques's paddle position** | j' | j' |
| **Theodor's paddle position** |t'|t'|
| **ball position** | b' | b' |

Everything is shiny in the land of milk and honey.

### A.2. The problematic case: collision

Collision is an issue because it is computed using the paddle's position and the ball position.
The new state of the ball is computed using the ball and paddle positions, creating great discrepancy.
In the wost case scenario, one player can think the paddle was hit while the other thinks a point was scored.

This situation can be represented as such:

Original states:

|  | Jacques | Theodor |
|:---|:---:|:---:|
| **Jacques's paddle position** | j | j |
| **Theodor's paddle position** | t | t |
| **ball position** | b | b |

State after collision with Theodor's paddle.
This time the ball state is computed using previous ball state and the state of Theodor's paddle:

|  | Jacques | Theodor |
|:---|:---:|:---:|
| **Jacques's paddle position** |j'|j|
| **Theodor's paddle position** |t|t'|
| **ball position** |b' = f(t,b)|b' = f(t',b)|

As you can see, Theodor uses _t'_ to compute the position, while Jacques uses _t_.
The ball position is thus different between Jacques and Theodor.

## B. The solution
Counting on a reliable connection (meaning the latency between each host is less than the time between each update), the solution might be simple:
- Every client will keep an instance of the previous position of each paddle.
We can cleverly call it _previousPosition_, and the actual position will be refered to as _currentPosition_.
- if a paddle belongs to the player, the player will compute the new ball state using _f(previousPosition, ballPosition)_.
- Else, it will compute it using _f(currentPosition, ballPosition)_


 Since a short online research shows that the previous situation is pretty rare, the solution might be slightly more complicated:
- Each player will keep an incremental ID for the ball state and each paddle state .
- At every update, the ID is incremented
- On collision, if the latest available paddleStateID for the hit paddle doesn't match the ball ID, the ball requests to be warned when a matching stateID is received for the hit paddle.
- the ball also stores a new instance of itself corresponding to the state it's in at collision time.
- Meanwhile, it computes its position using the latest paddle state available for the hit paddle.
- The ball will use the command pattern to store every action regarding itself happening between collision and reception of the matching paddle state.
- When a matching paddle state arrives, the ball makes its past instance execute the stored commands, and uses the newly computed state as its own.

This solution can be thought of as extrapolation, meaning the game might appear "jumpy".
However, if the maximum latency is reasonable, this shouldn't be to noticeable.

__Nota bene__: measures should be taken to mercilessly kick high-latency players out of the game, This-is-Sparta style.

To do so, define a maximum difference between current paddle state and current ball state.
If the difference is bigger than max, send the server a Slowpoke event with the slow connection player's ID.
The server will implement a three strikes policy, meaning if everyone in the game denounces a player as a slowpoke, he gets kicked out (One strike from three different player, not three strikes total).
