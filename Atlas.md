
## API reference

### `getCosts(roomName, [opts])`
Retrieves CostMatrix instance associated with roomName; if no instance found, a new object is created and cached for future use

##### Arguments
| Name       | Type   |                 Description                  |
|:-----------|:-------|:--------------------------------------------:|
| `roomName` | string | roomName associated with CostMatrix instance |

##### opts
| Property            | Type            |                                  Description                                   |
|:--------------------|:----------------|:------------------------------------------------------------------------------:|
| `trackCreeps`       | [boolean=false] |                  If true, treat creep positions as unwalkable                  |
| `refreshMatrix`     | [boolean=false] |                     If true, a new CostMatrix is generated                     |
| `addArea`           | [Object[]]      |     Used to set the area around objects/positions to a certain cost value      |
| `addArea[].objects` | Object[]        | objects/positions that serve as the center reference point for area generation |
| `addArea[].size`    | number          |        The NxN size of the area to reflect around each reference object        |
| `addArea[].cost`    | number          |          The cost each position in the generated area will be set to           |
| `addArea[].replace` | [boolean=true]  |       Provide false to respect existing costs in matrix where value > 0        |

##### Return Value
| Type                  |     Description     |
|:----------------------|:-------------------:|
| PathFinder.CostMatrix | CostMatrix instance |

---
### `refresh(roomName, [opts])`
Accepts same arguments as getCosts(); updates and caches new CostMatrix, but does not return result

---
### `getWalkableArea(reference, size, [allowExits=true])`
Generates [x, y] pairs of all walkable tiles in a size x size square area around a reference object.  Any reference position (within normal room bounds) can be safely used with any desired area.  Tiles that extend past room boundaries excluded from return value;

##### Arguments
| Name         | Type                    |                               Description                                |
|:-------------|:------------------------|:------------------------------------------------------------------------:|
| `reference`  | RoomObject\RoomPosition |       Used as a central reference position to generate area around       |
| `size`       | number                  |                          The desired area size                           |
| `allowExits` | [boolean=true]          | If true, x,y coordinates of exit tiles will be included in return result |

##### Return Value
| Type    |                   Description                    |
|:--------|:------------------------------------------------:|
| boolean | true if wall at x,y position in room, else false |

---
### `isWallAt(x, y, roomName)`
Determines if wall at x,y position using Room.Terrain interface.  Visibility not required.

##### Arguments
| Name       | Type   |     Description     |
|:-----------|:-------|:-------------------:|
| `x`        | number |     x position      |
| `y`        | number |     y position      |
| `roomName` | string | name of target room |

##### Return Value
| Type    |                     Description                     |
|:--------|:---------------------------------------------------:|
| boolean | true if wall is at x,y position in room, else false |


## Usage and Examples
##### Setup
Assume room visibility and the following arbitrarily assigned values for all examples.
```node
const start = new RoomPosition(25, 25, 'E0S1')
const goal = {range: 1, pos: new RoomPosition(20, 20, 'E0S4')}
```

---
##### PathFinder roomCallback: all structures in a room
```node
const result = PathFinder.search(start, goal, {
  roomCallback: roomName => Atlas.getCosts(roomName)
});

```

---
##### PathFinder roomCallback: all structures AND creeps in a room
```node
const result = PathFinder.search(start, goal, {
  roomCallback: roomName => Atlas.getCosts(roomName, {trackCreeps: true})
});
```

---
##### Generate a fresh CostMatrix for all searched rooms
```node
const result = PathFinder.search(start, goal, {
  roomCallback: roomName => Atlas.getCosts(roomName, {opts.refreshMatrix: true})
});
```

---
##### Explicitly refresh a room's cached CostMatrix
```node
//Useful when building structures in a room
Atlas.refresh(start.roomName);
```

---
##### Assign high cost to 3x3 area around all hostile creeps
```node
const result = PathFinder.search(start, goal, {
  roomCallback: roomName => {
      const room = Game.rooms[roomName];
      if (!room) return;

      return Atlas.getCosts(roomName, {
        trackCreeps: true,
        refreshMatrix: true,
        addArea: [{targets: room.find(FIND_HOSTILE_CREEPS), cost: 225, area: 3}]
      });
  }
});
```
