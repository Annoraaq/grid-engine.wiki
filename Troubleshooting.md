## Invalid Scene Plugin: gridMovementPlugin

![](https://snipboard.io/OXtASb.jpg)


This error will prevent loading of the plugin, and can occur if your bundler doesn't require * as for commonjs modules. To resolve this, try changing the following line:

```typescript
import * as GridMovementPlugin from "phaser-grid-movement-plugin";
```

to

```typescript
import GridMovementPlugin from "phaser-grid-movement-plugin";
```

## Clash with Phaser Physics Engine

Make sure that you disable collisions of the physics engine for all the sprites that you add to the plugin. Otherwise you might be observing unexplainable misplacements of the characters.