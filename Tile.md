Represents a tile of the game. If Tihi steps on a tile it can harm or heal him. Food heals him instant, water slows down the hp loss for a while, rest heals him to max hp. Tihi cannot move to obstacles, regular tiles does nothing. The game ends if Tihi founds the paradise tile.
TileCache contains one instance of each sub-classes (prototype design pattern, [source](https://www.tutorialspoint.com/design_pattern/prototype_pattern.htm))

### Sub-classes:
     * Food
     * Obstacle
     * Water
     * Regular
     * Rest
     * Paradise

### Utility class:
     * TileCash

### Extends:
     * Karma

### Implements:
     * Cloneable