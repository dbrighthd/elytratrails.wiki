# Custom textures

Put textures into `assets/elytratrails/textures/trails` in your resource pack, then players can select it by typing in the name of the png into their "Pride/Trail Texture" settings.

You can also use these textures in your own trail overrides, explained below.


# EMF Trails

Below is how you define custom entity trails using EMF:

## Custom Wingtips

To create custom trail spawning points / wingtips in an EMF model, create a bone that contains the word "wingtip" or "trailspawner" in its name.

Some player settings change things about trails depending on if they come from the left or right wing, so to preserver that behaviour it is recommended to also include the words "left" on left wingtips and "right" on right wingtips.

Here is an example from my Elytras+ resource pack:

And this is the in-game result:

If your custom elytra model has any custom wingtips, it will use those instead of the assumed vanilla ones.

**THIS WILL WORK ON ANY ELYTRA MODEL, OR ANY NON-PLAYER ENTITY MODEL**  (Allays are kind of broken for now though)

## Trail Model Overrides

To have your new custom wingtips use their own trail settings, create a json in your resource pack's `assets\elytratrails\trail_configs` folder.

Make sure to name this json the name of your JEM model, **INCLUDING THE NUMBER**

These jsons follow this format:

```json
{
  "defaults": {
    <default settings for the model>
  },
  "bones": {
    "<BONE NAME>": {
      <emitter/bone-specific settings>
    }
  }
}
```

the settings in "Defaults" will be what the trail emitters in your model will default to if the bone doesn't have defined settings in the "bones" category.

Note that you are not required to put anything in the "defaults" section of the json, and if nothing is there then it will fallback to the player's settings (whether it be "Your Trails" for the client's player or "Other's Trails" if it is someone else or any other entity).

These settings follow the exact format as the Trail Presets, where you are not required to list *every* possible option, just the ones you want to set.

Here is an example of a config json

```json5
{
  "defaults": {
    "prideTrail" : "hide", //This texture can be ANY texture in assets/elytratrails/textures/trails
    "maxWidth": 1.0
  },
  "bones": {
    "leftwingtip": {
      "prideTrail" : "rainbow",
      "enableRandomWidth": true
    }
  }
}
```

And here is what it looks like in game:



Notice that the "maxWidth" is applied to both sides, because leftWingTip doesn't have it defined for itself, while the rightWingTip is using the defaults, and doesn't have "enableRandomWidth" defined for itself, so it doesnt have random width.

## Using Presets

If you want to re-use trails or certain settings within trails, you can define presets for the trails to use. These will apply everything from that preset FIRST, and then you can add specifics if you wish to override anything from the preset. heres an example:

```json5
{
  "defaults": {
    "parentPreset" : "hide"
  },
  "bones": {
    "leftwingtip": {
      "parentPreset" : "rainbow",
      "prideTrail" : "" //despite there being a prideTrail defined in the "rainbow" preset, this takes priority!
    }
  }
}
```

If you want to create your own presets specifically for your pack creation, but do not want users to have access to these presets in their config for whatever reason, put the preset jsons in `assets\elytratrails\internal_presets`. Then to use them, put `internal:` before the name of the preset, like the following:

```json
{
  "defaults": {
    "parentPreset" : "internal:my_preset"
  }
}
```

That way you can have a bunch of presets without clogging the preset menu if you aren't intending for users to use them.