Crucible Package Mods allow you to customize PotionCraft using text based configuration files.  These mods can easily be edited and shared, and do not require any coding experience to make.

To make a Crucible Package Mod, create a folder with your mod's name inside `PotionCraft/crucible/mods`.  This folder will contain all your art assets, as well as the `package.yml` file describing your mod's features.

## Package.yml

In your mod folder, you should make a text file named `package.yml` file.  This file is a YAML-formatted text file that specifies what features your mod has.

To start with, specify the mod's name, the author name, and the version of the mod:
```yaml
name: My Mod
author: Me
version: 1.0.0
```

The features accessible from config mods depend on the modules installed to Crucible.  Currently, the following features are supported:

- [Custom Ingredients](#custom-ingredients)

## Custom Ingredients

To define custom ingredients, you can specify an `ingredients` list in your mod:
```yaml
name: My Mod
author: Me
version: 1.0.0
ingredients:
  - id: my_ingredient
    name: My Ingredient
    description: This is my custom ingredient
    ingredientBase: Witchshroom
    inventoryImage: my_ingredient_inventory.png
    recipeImage: my_ingredient_recipe.png
    ingredientListIcon: my_ingredient_icon.png
    price: 10
    path: "l 1,1"
    grindStartPercent: .5
    stackItems:
      - sprite: my_ingredient_item.png
        collision: M 2,0 L 2,1 L 1,3 z
        selfCollision:
          data: M 2,0 L 2,1 L 1,3 z
          scaleX: 0.5
          scaleY: 0.5
        grindsInto:
          - sprite: my_ingredient_item_ground_2.png
            collision:
              data: M 2,0 L 2,1 L 1,3 z
              scaleX: 0.75
              scaleY: 0.75
            selfCollision:
              data: M 2,0 L 2,1 L 1,3 z
              scaleX: 0.5
              scaleY: 0.5
          grindsInto:
            - sprite: my_ingredient_item_ground_3.png
              collision:
                data: M 2,0 L 2,1 L 1,3 z
                scaleX: 0.5
                scaleY: 0.5
              selfCollision:
                data: M 2,0 L 2,1 L 1,3 z
                scaleX: 0.25
                scaleY: 0.25
    isTeleportationIngredient: false
  - id: my_second_ingredient
    ...
```

Pay particular attention to the format this file takes.  Entries to the `ingredients` section need to be indented by two spaces.  Each object in the list is prefixed by a `-` dash, and each setting for the ingredient is intended a further two spaces.  This intentation is important, and YAML relies on it to know what data is inside which section.

### Ingredient Properties

#### `id`
*required*
Specifies the internal name this ingredient will go by.  It can be used by other mods to reference your ingredient.

#### `name`
*required*
The name of your ingredient.  This is the name that is displayed to the user when using your ingredient.

This can take two forms.

By setting it to a text value, you can specify the name in all languages:
```yaml
name: My Ingredient
```

Or, you can set it to a map of names in different languages:
```yaml
name:
  en: My Ingredient
  es: Mi ingrediente
```

#### `description`
A description of your ingredient.  This is displayed in the tooltip when inspecting the ingredient.

This value can be translated similar to [name](#name).

#### `inheritFrom`
The ingredient id of a base game ingredient to copy from.  The ingredient will be cloned from the base game ingredient, meaning any option you do not specify will be copied from this ingredient.
Note: Due to technical reasons, `ingredientListIcon` is unable to be copied.

If left unspecified, "Waterbloom" will be used as the default.

#### `inventoryImage`
The image to display in the inventory for your ingredient.  This should be the name of a png file inside your mod folder.
For best results, the image should be 120px square with a transparent background.  Larger or smaller images will not be scaled.

If unspecified, the inventory image of the ingredient specified by `inheritFrom` is used.

#### `recipeStepImage`
The image to be displayed when this ingredient is used in a saved recipe.  The image appears on the right hand side of the recipe book when viewing a recipe that uses this ingredient.
For best results, this image should be around 70px square with a transparent background, the image should have a sepia filter, and the image content itself should be at most 35px square.

If unspecified, the recipe step image of the ingredient specified by `inheritFrom` is used.

#### `ingredientListIcon`
The image to be used when this ingredient is being displayed in ingredient lists.  Such lists are the potion crafting panel in the cauldron room, the ingredients list in a saved recipe, and when viewing the tooltip of a brewed potion.
For best results, this image should be trimmed so that the image is exactly as large as the image content, but with a 10% buffer of empty space above and below the image.

If unspecified, the icon will be a red square.
Note: For technical reasons, the icons of existing ingredients cannot be copied to new ingredients, so the icon of the ingredient specified by `inheritFrom` cannot be copied over.

#### `price`
The base price of this ingredient.  Merchants will use this to calculate the sell and buy price of the ingredient.

If unspecified, the price of the ingredient specified by `inheritFrom` is used.

#### `path`
This property controls the path that the ingredient will apply to the player's potion when used.
This property uses the [SVG Path](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths) format, and supports the `H/h` (horizontal line), `V/v` (vertical line), `L/l` (line), and `C/c` (cubic bezier curve) commands.
Paths can be easily created visually using vector art programs like Inkscape or Adobe Illustrator, or web tools like [SvgPathEditor](https://yqnn.github.io/svg-path-editor/).  Keep in mind the limited command set though, as these tools occasionally try to use other unsupported commands.

The path command can take two forms:
```yaml
# Path specified as text
path: "L 1,3"
```
or
```yaml
# Path specifies with transforms
path:
  scaleX: 2
  scaleY: 3
  data: "L 1,3"
```
The second form allows you to apply scale transformations to your path.  This can be useful if you are porting a path previously created for the Pantry custom ingredients mod, which used an upside-down coordinate system.  Setting `scaleY` to -1 will let these paths be used without modification.

#### `grindStartPercent`
This value specifies how much of the path is available by default, and how much must be unlocked by grinding the ingredient with the morter.
The value must be larger than 0, and less than 1.  A value of 0.1 will make 10% of the path be available pre-ground, a value of 0.5 will make 50% of the path be available, and so on.

Note that you cannot use 1 to make an ingredient that does not ever need to be ground, due to the way PotionCraft interprets ingredient paths.  You can instead use a value very close to 1, like `0.999`.

#### `groundColor`

Specifies the color of the ground substance that appears when grinding this ingredient.

This can be a color code in a `#rrggbb` hexadecimal format, or a map of `r`, `g` and `b` values between 0 and 1.

#### `isTeleportationIngredient`
This specifies whether the ingredient makes the potion perform a "teleport" effect, as seen on the crystal ingredients in the base game.