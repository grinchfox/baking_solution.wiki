> **Disclaimer:** I created this addon for my own needs and it is intended to be used for baking game-ready assets from blender, avoiding any additional texturing in pipeline. So it may lack some baking features like baking curvature or separate masks.

## Installation
Download zip and install using blender addons settings or clone it into your addon directory with git.

## Reference material setup (High-Poly)
* Navigate to **Render** settings panel and unfold **Baking Solution** properties.
* Click **Update Solution Node** to initially generate BakingSolution node.

![Update Solution Node UI](https://measurewall.com/nextcloud/s/MrCaBBWeA5BsCMa/download)
> **BUG:** Pressing this button results in an error, however changing baking solution mode will generate this node anyway.

From now you will have **BakingSolution** node group available in Shader Node Graph. Node will also be updated every time its settings or mode changed.

![BakingSolution Node Group](https://measurewall.com/nextcloud/s/pH8bEknjqWY34xy/download)

You may use multiple reference materials mix multiple BakingSolution nodes in a single material. Mixing may result in slower baking progress.

This node can be used to quickly switch between different baking modes in multiple objects by single click. It also allows to bake multiple data into a single texture like AORM packed textures.

> **Note:** Do not change node insides, as it will be regenerated every time settings are changed.

## Target material setup (Low-Poly)
Currently low poly material must be created by hand. They must contain all the Image Texture nodes for output textures.

![Example low-poly material](https://measurewall.com/nextcloud/s/PFYmHAzQS2dfkT6/download)

> **Note:** This example material setup uses AORM masks packing and +X -Y +Z tangent space normal map. Therefore it has normal map conversion with green channel flipped to display properly in blender.

## Baking group setup
Baking groups are created to remember selection and active object for "Selected to active" baking mode. Those also store some useful settings like Cage object, Cage extrusion and Image output.

![Baking Groups](https://measurewall.com/nextcloud/s/rRoacTXj6XsRedo/download)

You may quickly create new group from selected objects by pressing "Create from Selected and Active". Active object will be set as target object for baking, all other selected objects will be added as sources.

Pressing "Bake selected" will start baking of currently active group in currently active mode.

> **Note:** All objects of the group must be visible before baking as addon currently doesn't supports toggling visible for objects and collections.

> **Note:** For right textures to be selected these must be added as Texture Image node in target object's material and set in mode settings.

## BakingSolution Node modes

Each mode settings save per selected group. When no group selected, global settings are displayed. Pressing Reset button on the right of each property will reset this property to global settings.
You can also assign texture to bake for each mode of selected group.

### Combined
![BakingSolution Mode Combined](https://measurewall.com/nextcloud/s/6jS4dTLMHZgrcaz/download)
![Preview Combined Mode](https://measurewall.com/nextcloud/s/gb45Gs6DEoZZfxY/download)

This mode is intended to be used as hi-poly material preview in LookDev or Rendered viewport modes. It also can be baked but currently combined mode settings are unavailable in baking groups.

### Diffuse
![BakingSolution Mode Diffuse](https://measurewall.com/nextcloud/s/QaN7tX4fJB6KPaG/download)
![Preview Diffuse Mode](https://measurewall.com/nextcloud/s/itZjmDfGcob7JGs/download)

This mode outputs Diffuse through Emission. Unlike baking with blender's Diffuse mode, fully metallic surfaces will keep their diffuse color right instead of going black.

### Masks
![BakingSolution Mode Masks](https://measurewall.com/nextcloud/s/3ng9mmTSF2pYKHg/download)
![Preview Masks Mode](https://measurewall.com/nextcloud/s/wEa8xENEYwbrPyX/download)

This mode outputs Ambient Occlusion, Roughness and Metallic through Emission. Channels can be set according to yours texturing pipeline preferences.

### Normal
![BakingSolution Mode Normal](https://measurewall.com/nextcloud/s/tdssGiRxasrB2Xg/download)
![Preview Normal Mode](https://measurewall.com/nextcloud/s/2rgop6dyn6a5w72/download)

This mode outputs normals through Emission.

> **Note:** Actual normal map will be baked using Normal baking mode, everything displayed in viewport is only a preview and will not be used in normal map baking.

Tangent mode and directions can be changed here. Also it can preview normals in low range (0..1) instead of actual range (-1..1).