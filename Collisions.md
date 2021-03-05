To enjoy the build in collision detection, your tiles need to have a custom boolean property called `collides`. To read more about creating compatible tilemaps, take a look at the following blog post: https://medium.com/swlh/grid-based-movement-in-a-top-down-2d-rpg-with-phaser-3-e3a3486eb2fd.

## Tile Properties

* `collides: boolean`
  
  If set to `true`, the tile will collide with characters.

* `gm_collide_left: boolean`
  
  If set to `true`, the tile will collide with trying to enter it from the left

* `gm_collide_right: boolean`
  
  If set to `true`, the tile will collide with trying to enter it from the right

* `gm_collide_up: boolean`
  
  If set to `true`, the tile will collide with trying to enter it from above

* `gm_collide_down: boolean`
  
  If set to `true`, the tile will collide with trying to enter it from below