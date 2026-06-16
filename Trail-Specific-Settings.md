These are the settings in the "Your Trails" or the "Other's Trails" sections.

The "Your Trails" settings apply to your trails, and will be sent to other clients if the server has the mod/plugin. If the server doesn't have the mod, the other clients will see your trails as their "Other's Trails" setting.

These are what I would consider the "regular" trail specific settings. There are many more options to configure, but those are in the [Advanced Trail Specific Settings](Advanced-Trail-Specific-Settings) section!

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

## Trail Width
Name in preset/config: `"maxWidth"`, Default Value: `0.05`

The width of the trail at its "maximum" width in blocks. (not counting other width-changing effects)

<img width="800" alt="Max Width" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/maxwidth.png" />


## Width Variation
Name in preset/config: `"enableRandomWidth"`, Default Value: `false`

Determines whether the trail should variate its width based on perlin noise (seeded by position). The way this is coded makes it make the trail width slightly smaller. The gif below shows what it looks like with width 0.2

<img width="800" alt="Random Width Variation" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/widthvariation.gif" />


## Trail Duration
Name in preset/config: `"trailLifetime"`, Default Value: `2.5`

How long a trail point should exist for before disappearing. Value is in seconds

<img width="800" alt="Trail Duration" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/traillifetime.png" />

## Speed Dependent Trail
Name in preset/config: `"speedDependentTrail"`, Default Value: `true`

Determines whether the trail should only activate when the player is moving over a certain speed. This speed is defined in the "Minimum Speed For Trail" setting.

<img width="800" alt="Speed Dependent Trail" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/speeddependent.gif" />

## Minimum Speed for Trail
Name in preset/config: `"trailMinSpeed"`, Default Value: `0.8`

What the minimum speed for trails to appear when "Speed Dependent Trails" is turned on.

<img width="800" alt="Pride Trail Right" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/trailminspeed.gif" />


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


## Trail Color
Name in preset/config: `"color"`, Default Value: `-1` (parsed as "#FFFFFFFF". Alpha is included in this stored value!!)

Color of the trail in hex. if "Use Same Color for Both Sides" is off, then this only applied to the left trail.

<img width="800" alt="Trail Color" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/trailcolor.png" />

## Trail Alpha
Name in preset/config: SEE ABOVE, alpha is internally stored with color. Default is 255

Alpha value of trail from 0 (invisible) to 255 (opaque). if "Use Same Color for Both Sides" is off, then this only applied to the left trail.

<img width="800" alt="Trail Alpha" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/trailalpha.png" />

## Use Same Color for Both Sides
Name in preset/config: `"useColorBoth"`, Default Value: `false`

This option toggles the following two, allowing for the right trail to have a different color than the left trail.

## Right Trail Color
Name in preset/config: `"colorRight"`, Default Value: `-1` (parsed as "#FFFFFFFF". Alpha is included in this stored value!!)

Color of the right trail in hex. ONLY WORKS IF "Use Same Color for Both Sides" IS TURNED OFF!

<img width="800" alt="Trail Color" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/trailcolorright.png" />

## Right Trail Alpha
Name in preset/config: SEE ABOVE, alpha is internally stored with color. Default is 255

Alpha value of the right trail from 0 (invisible) to 255 (opaque). ONLY WORKS IF "Use Same Color for Both Sides" IS TURNED OFF!

<img width="800" alt="Trail Alpha" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/trailalpharight.png" />

## Fade Trail Edges
Name in preset/config: `"edgeFade"`, Default Value: `false`

When turned on, the edges of the trail (top and bottom) will fade to give it a more realistic feel. Inspired by the [KerbalFX](https://github.com/bimo1d/KerbalFX) mod for KSP!

<img width="800" alt="Edge Fade" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/trailspecific/edgefade.png" />



## Advanced Settings
For advances settings go to the [Advanced Trail Specific Settings](Advanced-Trail-Specific-Settings) section!