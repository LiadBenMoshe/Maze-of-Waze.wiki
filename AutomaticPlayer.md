### The class represents an efficient "automatic driving" of the robots in the game, it places the robots at the beginning of the game in the best way (next to the most equal fruit) and chooses the shortest paths for fruit.
---
#### AutomaticPlayer methods:
1. ClosestFruitbyShortestpath - return the closest fruit to the current robot
2. mostValue - return the most worth fruit
3. nearestNode - return the current edge that a fruit is on as a pair src and dest of the edge
4. moveRobotsAuto - control the move of the robots - giving them destination, while reading new information from the server