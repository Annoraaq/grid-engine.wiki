## npm

Install the dependency:

```
npm i --save phaser-grid-movement-plugin
```

And import it to your code:

```typescript
import * as GridMovementPlugin from "phaser-grid-movement-plugin";
```

## Web

You can also download the GridEngine.min.js from the dist folder and import it via:

```html
<script src="GridEngine.min.js"></script>
```

In your GameConfig add:

```typescript
const gameConfig = {

  // ...

  plugins: {
    scene: [
      {
        key: "gridEngine",
        plugin: GridEngine,
        mapping: "gridEngine",
      },
    ],
  },

  // ...

};

const game = new Phaser.Game(gameConfig);
```

In your Scenes create method add:

```typescript
function create () {

  // ...

  const gridEngineConfig = {
    characters: [{
      id: "player",
      sprite: playerSprite,
      walkingAnimationMapping: 6,
    }],
  };

  this.gridEngine.create(tilemap, gridEngineConfig);

  // ...

}
```

That's all you need for a minimum configuration. See the examples folder for a complete example.