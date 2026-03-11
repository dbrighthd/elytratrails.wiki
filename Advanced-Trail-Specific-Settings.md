

# Advanced Settings

this is where settings start to get a bit more technical so I split them up into a seperate section


## Wireframe Trails
Name in preset/config: `"wireframeTrails"`, Default Value: `false`

Makes the trail render as a wireframe. This was initially added to debug a UV mapping issue (Thanks Flamgop) but we thought it looked cool so we kept it. These are 1 pixel thin so they might be hard to see!

<img width="800" alt="Wireframe Trail" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/advanced/wireframetrail.png" />

## Dynamic Wingtip Position
Name in preset/config: `"trailMovesWithElytraAngle"`, Default Value: `true`

This shifts where the trail is emitted from based on the elytra's spread. This exists because without it, the contrails would not be coming from the edge of the elytra in that angle! (This does not apply if there is a custom emitter with an elytra model. They can re-add this with EMF animations if they want)

<img width="800" alt="trailMovesWithElytraAngle" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/advanced/dynamicwingtipposition.gif" />

## Wingtip AOA Correction
Name in preset/config: `"trailMovesWithAngleOfAttack"`, Default Value: `true`

This shifts the vertical position of the wingtip depending on your pitch relative to your velocity angle. This is here in order to make sure the trail doesn't go "through" the wing when rapidly pitching down. This is really hard to show, so the pictures aren't 1 to 1.

Ignore the wobbling of the trail, focus on _where_ the trail is being emitted from:

<img width="800" alt="trailMovesWithAngleOfAttack" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/advanced/aoacorrection.png" />

## Vertical Wingtip Position
Name in preset/config: `"wingtipVerticalPosition"`, Default Value: `0.5`
REQUIRES "Wingtip AOA Correction" TO BE OFF!

> Note for resource pack creators: the following wingtip position settings are different than the `offsetX`, `offsetY`, and `offsetZ` for non-EMF entity trails, as these have two very different scales and meanings.

This lets you define a specific vertical position for trails to emit from. Wingtip AOA Correction must be off for this to work! This is used in the "actionsandstuff" preset to account for the thicker trail start. It is also a useful setting if you are using certain capes that dont have the same wingtip as vanilla (For example the 15 year anniversary cape, its best so set this value to `1.0` for that one and disable AOA correction!). The default is `0.5` as to prevent the clipping that Wingtip AOA Correction tries to reduce.

`0.0` is the bottom of the elytra, and `1.0` is the top of the elytra.

<img width="800" alt="trailMovesWithAngleOfAttack" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/advanced/verticalwingtipposition.png" />


## Horizontal Wingtip Position
Name in preset/config: `"wingtipHorizontalPosition"`, Default Value: `1.0`

This lets you define a specific horizontal position for trails to emit from

`0.0` is the base of the elytra, and `1.0` is the end of the elytra.


<img width="800" alt="wingtipHorizontalPosition" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/advanced/horizontalwingtipposition.png" />


## Depth Wingtip Position
Name in preset/config: `"wingtipDepthPosition"`, Default Value: `1.0`
REQUIRES "Dynamic Wingtip Position" TO BE OFF!

This lets you define a specific depth position for trails to emit from

`0.0` is the front of the elytra, and `1.0` is the back of the elytra.


<img width="800" alt="wingtipDepthPosition" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/advanced/depthwingposition.png" />