General settings are options that apply to everyone's trails on your screen (as well as some other mod-specific stuff) These settings will _not_ be sent to other players online.

Some settings below have pictures attached to explain them, but some don't.

## Enable All Trails
This option is self explanatory. If turned on, trails will render/sample

<img width="800" alt="Enable All Trails" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/general/enabletrails.png" />

## Snap Trail to Wingtip
This option stores which emitter the trail came from, and tries to snap the first point to the position of that emitter. What this means in practice is that if this option is off, the front of the trail will jitter in proportion to your sample rate. if this option is on, it will always snap to the emitter it came from. This can look strange in sample rates below 20 per second.

![Snap Trail to Wingtip](https://github.com/dbrighthd/elytratrails-docs/blob/main/config/general/snapwingtips.gif)

## Check for FA+Player Wingtips
If this option is turned on, it will look for the left/right wings of the Fresh Animations Player resource pack, and then move the trail spawners accordingly. This option will be removed if FreshLX adds support for this mod

![FA+Player Wingtips](https://github.com/dbrighthd/elytratrails-docs/blob/main/config/general/faplayer.gif)

## Fade Trails Close to Camera
This _tries_ to fade trails that are too close to the camera, but with low sample rates it can get flickery, so it is off by default.

<img width="800" alt="log trails" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/general/cameradistancefade.png" />


## Sample Rate
this determines the max quality of the trail, and how often a new wingtip point is added to the trail point. This is in times per second (Hz???)
Can't sample faster than your framerate. To see performance benefits of turning this lower, it is good to turn off "Trail Spline Smoothing" as well.

> Note: "Trail Spline Smoothing" is turned off for the sake of demonstrating sample rate better
<img width="800" alt="log trails" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/general/samplerate.png" />


## Trail Spline Smoothing
Makes the trails look smoother using [Catmull-Rom Splines](https://en.wikipedia.org/wiki/Catmull%E2%80%93Rom_spline). This is here so that when you turn fast or twirl, the trail doesn't look choppy (without needing to sample much more often). The downside is that it will also smooth out low-sample rate trails, meaning if you turn that down for performance reasons it will still render a lot of faces. 

<img width="800" alt="log trails" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/general/usesplines.png" />



## Delay First Person Trail
this makes the first person trail delay a bit before showing up/fading in.
The way the camera works in Minecraft while elytra flying is that your camera is actually where your feet are?? so because of this, at higher FOVs it was possible to see your own trail in front of you, which was very annoying. This option exists to mitigate that

<img width="800" alt="firstpersondelayexplanation" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/general/firstpersondelayexplanation.png" />

## First Person Trail Fade Time
This changes the time it take for the trails to fade in when in first person
defaults to 0.2 seconds

## Resource Pack Overrides
If this is on, resource packs can override the settings of your elytra's trails. If you want to ignore that and keep your own settings, turn this off.

<img width="800" alt="Resource Pack Overrides" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/general/resourcepackoverride.png" />

## EMF Model Support
Looks for custom emitters in EMF models, and animates them properly (or animates the vanilla elytra if there are no emitters).
Turn this off to assume vanilla elytra

<img width="800" alt="emf model support" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/general/emfsupport.gif" />


## Extended EMF Support
Allows packs to define custom trail emitters in _any_ entity. This can be laggy, so I gave players the option to turn it off

<img width="400" alt="Extended EMF Support" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/general/emfextendedsupport.png" />


## Try Resource Pack Trails with No EMF Models
If there is a JSON defined for an entity trail but there is no corresponding EMF model/spawner defined (or if EMF isn't installed to begin with), try to put a trail there anyway. 

Packs can use this functionality to define one trail per entity without needing EMF, and they can specify an "offset" from the model's center to spawn the trail from (Used in the built in arrow and allay packs!)


## Log Trails
This logs trail creation and deletion. For the most part keep this off (as it causes logspam and potentially extra lag) unless I ask you to turn it on to debug something

<img width="800" alt="log trails" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/general/logsexample.png" />


## Shader Forces Glowing 
A lot of shader packs don't like it when I try to render translucent trails, but are okay with them if they are glowing. this option exists if people want the non-glowing translucent trails anyway. (Non-translucent non-glowing trails still work) (Except maybe wireframe)

<img width="800" alt="shade force glowing" src="https://github.com/dbrighthd/elytratrails-docs/blob/main/config/general/shaderforceglowing.png" />

## Clear All Trails 
if set to "CLEAR", will clear all trails. 
You can also just do the `/elytratrails clear` client command