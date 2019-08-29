This is meant as pseudo code, representative of the structure, it likely wouldn't run as is.

```js
SecretAgent = {
  game: new Game(),
  die: new Die()
};

Game = {
  id: '',
  players: [],
  agents: [],
  board: new Board(),
  currentTurn: null
};

Player = {
  name: ''
};

Agent = {
  id: '',
  color: '',
  name: '',
  image: '',
  currentLocation: null,
  facts: 0
};

Board = {
  locations: [],
  counters: []
};

Location = {
  id: '',
  name: '',
  value: 0,
  secretFile: false
};

Turn = {
  player: null,
  rolled: 0,
  remaining: -1,
  moves: []
};

Move = {
  agent: '',
  newLocation: null
};
```

Looking at the above structure, I can see somethings which will likely change, but I'm going to try and represent the various game data structures which each player will need to know to survive a refresh. The game is the only one which isn't built into the page itself.

```js
var agents = [
  {name: "Mr. Gray", card: "mr-gray.png"},
  {name: "Mr. Blue", card: "mr-blue.png"},
  {name: "Mr. Red", card: "mr-red.png"},
  {name: "Mr. Purple", card: "mr-purple.png"},
  {name: "Mr. Green", card: "mr-green.png"},
  {name: "Mr. Yellow", card: "mr-yellow.png"},
  {name: "Mr. Orange", card: "mr-orange.png"}
];
var locations = [
  {name: "Church", points: 0},
  {name: "House 1", points: 1},
  {name: "House 2", points: 2},
  {name: "House 3", points: 3},
  {name: "House 4", points: 4},
  {name: "House 5", points: 5},
  {name: "House 6", points: 6},
  {name: "House 7", points: 7},
  {name: "House 8", points: 8},
  {name: "House 9", points: 9},
  {name: "House 10", points: 10},
  {name: "Ruin", points: -3},
];
var game = {
  "id": "GUID",
  "state": 2,
  "players": ["Alice", "Bob", "Carl", "Dave"],
  "agents": [0, 2, 3, 4, 5, 6],
  "board": {
    "file": 4,
    "counters": [{"0":23},{"2":19},{"3":21},{"4":21},{"5":26},{"6":18}],
    "agents": [{"0":2},{"2":3},{"3":10},{"4":0},{"5":11},{"6":0}]
  },
  "currentTurn": {
    "player": "Bob",
    "rolled": 5,
    "remaining": 1,
    "moves": [{"5":4}]
  }
};
var states = ['initial', 'awaiting players', 'playing', 'game over'];
```