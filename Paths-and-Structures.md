# Generation

## Start
On generation, a path will first randomly select a path style from all available path styles for the biome the paths origin is in. 
Then it will spawn 1-2 connection paths off from its origin position up to 7-14 nodes away.

The distance between nodes depends on the width of the path style picked for that location. 

### Sizes
```
* Name   | Path Width | Node Distance |
* Mini   |     1      |       5       |
* Small  |     2      |       6       |
* Medium |     3      |       9       |
* Large  |     4      |       12      |
```

## Structures
Nearby structures are then found, and a path is created from the either the ends of the connections or the path origin.
This takes into account the path offset.

Structures can be found up to 30 chunks away from the path's origin.
The structures that can be pathed to can be found in the structure tag "path_structures"

There is also a list that can be added to in the mods config file for ease of use.


