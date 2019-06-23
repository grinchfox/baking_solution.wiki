> **Disclaimer:** I created this addon for my own needs and it is intended to be used for baking game-ready assets from blender, avoiding any additional texturing in pipeline. So it may lack some baking features like baking curvature or separate masks.

## Installation
Download zip and install using blender addons settings or clone it into your addon directory with git.

## Reference material setup (High-Poly)
* Navigate to **Render** settings panel and unfold **Baking Solution** properties.
* Click **Update Solution Node** to initially generate BakingSolution node.

![Update Solution Node UI](https://measurewall.com/nextcloud/s/MrCaBBWeA5BsCMa/download)
> **BUG:** This button results in an error, however changing baking solution mode will generate this node anyway.

From now you will have **BakingSolution** node group available in Shader Node Graph. Node will also be updated every time its settings or mode changed.

![BakingSolution Node Group](https://measurewall.com/nextcloud/s/pH8bEknjqWY34xy/download)

You may use multiple reference materials mix multiple BakingSolution nodes in a single material. Mixing may result in slower baking progress.

This node can be used to quickly switch between different baking modes in multiple objects by single click. It also allows to bake multiple data into a single texture like AORM packed textures.

> **Note:** Do not change node insides, as it will be regenerated every time settings are changed.

## Target material setup (Low-Poly)
Currently low poly material must be created by hand. They must contain all the Image Texture nodes for output textures.

![Example low-poly material](https://measurewall.com/nextcloud/s/PFYmHAzQS2dfkT6/download)

> **Note:** This material setup uses AORM masks packing and +X -Y +Z tangent space normal map. Therefore it has normal map conversion with green channel flipped to display properly in blender.

## Baking group setup
Baking groups are created to remember selection and active object for "Selected to active" baking mode. Those also store some useful settings like Cage object, Cage extrusion and Image output.
