Settings that the typical user shouldn't need to touch, but are here just in case.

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
