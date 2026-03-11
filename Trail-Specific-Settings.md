These are the settings in the "Your Trails" or the "Other's Trails" sections.

The "Your Trails" settings apply to your trails, and will be sent to other clients if the server has the mod/plugin. If the server doesn't have the mod, the other clients will see your trails as their "Other's Trails" setting.

# Normal Settings

## Enable Elytra Trail
Name in preset/config: `"enableTrail"`, Default Value: `true`

This setting toggles YOUR trail specifically, unlike the one in general settings which disables all trails.

<img width="800" alt="Enable Elytra Trails" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/enabletrail.png" />

## Translucent Trails
Name in preset/config: `"translucentTrails"`, Default Value: `true`

This settings determines whether or not your trails can have transparency. If trails look weird with shaders, try turning this off!
Image below is using the "actionsandstuff" preset to show this more clearly.

<img width="800" alt="Translucent Trails" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/translucent.png" />

## Glowing Trails
Name in preset/config: `"glowingTrails"`, Default Value: `false`

Whether or not your trails glow. Turn this ON if you are lagging, because this makes the trail render skip the lightmap calculations, which is the laggiest part of trail rendering!

<img width="800" alt="Translucent Trails" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/glowingtrail.png" />

## Width Variation
Name in preset/config: `"enableRandomWidth"`, Default Value: `false`

Determines whether the trail should variate its width based on perlin noise (seeded by position). The way this is coded makes it make the trail width slightly smaller. The gif below shows what it looks like with width 0.2

<img width="800" alt="Random Width Variation" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/widthvariation.gif" />

## Speed Dependent Trail
Name in preset/config: `"speedDependentTrail"`, Default Value: `true`

Determines whether the trail should only activate when the player is moving over a certain speed. This speed is defined in the "Minimum Speed For Trail" setting.

<img width="800" alt="Speed Dependent Trail" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/speeddependent.gif" />

## Trail Width
Name in preset/config: `"maxWidth"`, Default Value: `0.05`

The width of the trail at its "maximum" width in blocks. (not counting other width-changing effects)

<img width="800" alt="Max Width" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/maxwidth.png" />

## Trail Duration
Name in preset/config: `"trailLifetime"`, Default Value: `2.5`

How long a trail point should exist for before disappearing. Value is in seconds

<img width="800" alt="Trail Duration" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/traillifetime.png" />

## Trail Color
Name in preset/config: `"color"`, Default Value: `-1` (parsed as "#FFFFFFFF". Alpha is included in this stored value!!)

Color of the trail in hex. if a right trail color is defined then this only applied to the left trail.

<img width="800" alt="Trail Color" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/trailcolor.png" />

## Trail Alpha
Name in preset/config: SEE ABOVE, alpha is internally stored with color. Default is 255

Alpha value of trail from 0 (invisible) to 255 (opaque). if a right trail color is defined then this only applied to the left trail.

<img width="800" alt="Trail Alpha" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/trailalpha.png" />


## Pride Trail/Texture
Name in preset/config: `"prideTrail"`, Default Value: `""`

Looks for a texture in `assets/elytratrails/textures/trails`. If a texture is set for the right trail, then this option only applies tot he left trail.  built-in textures are:
<details>
<summary>CLICK TO SEE FULL LIST OF BUILT IN TEXTURES</summary>

* abrosexual
* agender
* aroace
* aromantic
* asexual
* bigender
* bisexual
* demiboy
* demigender
* demigirl
* gay
* genderfluid
* hide
* intersex
* lesbian
* neptunic
* nonbinary
* omnisexual
* pansexual
* polysexual
* rainbow
* trail (default)
* transgender
* unpleasant

</details>
<img width="800" alt="Pride Trail" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/pridetrail.png" />


## (OPTIONAL) Pride Trail/Texture for Right Trail
Name in preset/config: `"prideTrailRight"`, Default Value: `""`

Looks for a texture in `assets/elytratrails/textures/trails` to use for specifically the *right* trail.
Example below uses "transgender" as the prideTrail value.

<img width="800" alt="Pride Trail Right" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/pridetrailright.png" />

## Minimum Speed for Trail
Name in preset/config: `"trailMinSpeed"`, Default Value: `0.8`

What the minimum speed for trails to appear when "Speed Dependent Trails" is turned on.

<img width="800" alt="Pride Trail Right" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/trailminspeed.gif" />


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