Crucible packages use the [Yaml Specification](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html).  You can use [YAMLLint](http://www.yamllint.com/) to validate your yaml files.

This page lists all available package options provided by Crucible on a default installation.  Additional mods or plugins can add additional features.

# Mod Information

## `name`

The name of your mod.  This name can be displayed to the user, so choose something human-friendly.

## `version`

The version of your mod.
Version numbers are interpreted with the [Semver](https://semver.org/) spec.  A good version number should be 3 numbers separated by dots.  For example: `5.7.3`.

It is important to stick to this method of versioning, so that other mods can properly mark your mod as a dependency.

When updating your mod, choose a number to increment based on your changes.

### Patch Changes

For changes that are bug fixes only, do NOT add new features, and do NOT break backwards compatibility, increment the last number:
`5.7.3` => `5.7.4`

### Feature Changes

For changes that add new features, but do NOT break backwards compatibility, increment the second number, and zero out the patch:
`5.7.3` => `5.8.0`

### Breaking Changes

For changes that make the mod incompatible with previous versions (such as removing ingredients or maps), increment the first number and zero out the rest:
`5.7.3` => `6.0.0`

# Dependencies

The dependencies section can be used to indicate that your mod requires a BepInEx plugin to function.

The dependencies key takes an array of dependency objects, each specifying a dependency.
```yml
dependencies:
 - bepInExGUID: "RoboPhredDev.PotionCraft.Crucible.Ingredients"
```

Currently, taking a dependency on another Crucible Package, and specifying required versions, is not supported.  These features will be added in the future.

# Ingredients
__Supplied by plugin: `RoboPhredDev.PotionCraft.Crucible.Ingredients`__

The `ingredients` property takes an array of [Ingredient Items](#ingredient_items)

```yml
ingredients:
 - id: my_ingredient
   # ...ingredient properties
```

# Ingredient Items

An ingredient item defines a custom ingredient to add to the game.

All properties are supplied by the `net.RoboPhredDev.PotionCraft.Crucible.Ingredients` plugin unless otherwise noted.

## `id`
*required*

Specifies the internal name this ingredient will go by.  It can be used by other mods to reference your ingredient.

## `name`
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

## `description`
A description of your ingredient.  This is displayed in the tooltip when inspecting the ingredient.

This value can be translated similar to [name](#name).

## `inheritFrom`
The ingredient id of a base game ingredient to copy from.  The ingredient will be cloned from the base game ingredient, meaning any option you do not specify will be copied from this ingredient.
Note: Due to technical reasons, `ingredientListIcon` is unable to be copied.

Note that this is an ingredient id, not a name.  The internal name of the ingredient must be used, which is often not the same as the name the user sees during normal gameplay.

For base game ingredients, the following ids are available:
```
BloodRuby
BloodyRoot
CliffFungus
Crystal
DryadMushroom
EarthCrystal
Firebell
FireCitrine
FrostSapphire
GoblinMushroom
Goldthorn
GraveTruffle
GreenMushroom
GreyChanterelle
IceDragonfruit
LavaRoot
Leaf
LumpyBeet
Marshrooms
RedMushroom
Refruit
SulphurShelf
Tangleweeds
Thistle
Thornstick
Waterbloom
Wierdshroom
Windbloom
WitchMushroom
```

For Crucible-added ingredients, this the id will be `<mod_id>.<ingredient_id>`.

If left unspecified, "Waterbloom" will be used as the default.

## `inventoryImage`
The image to display in the inventory for your ingredient.  This should be the name of a png file inside your mod folder.
For best results, the image should be 120px square with a transparent background.  Larger or smaller images will not be scaled.

If unspecified, the inventory image of the ingredient specified by `inheritFrom` is used.

## `recipeStepImage`
The image to be displayed when this ingredient is used in a saved recipe.  The image appears on the right hand side of the recipe book when viewing a recipe that uses this ingredient.
For best results, this image should be around 70px square with a transparent background, the image should have a sepia filter, and the image content itself should be at most 35px square.

If unspecified, the recipe step image of the ingredient specified by `inheritFrom` is used.

## `ingredientListIcon`
The image to be used when this ingredient is being displayed in ingredient lists.  Such lists are the potion crafting panel in the cauldron room, the ingredients list in a saved recipe, and when viewing the tooltip of a brewed potion.
For best results, this image should be trimmed so that the image is exactly as large as the image content, but with a 10% buffer of empty space above and below the image.

If unspecified, the icon will be a red square.
Note: For technical reasons, the icons of existing ingredients cannot be copied to new ingredients, so the icon of the ingredient specified by `inheritFrom` cannot be copied over.

## `basePrice`
The base price of this ingredient.  Merchants will use this to calculate the sell and buy price of the ingredient.

If unspecified, the price of the ingredient specified by `inheritFrom` is used.

## `path`
This property controls the path that the ingredient will apply to the player's potion when used.
This property uses the [SVG Path](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths) format, and supports the `H/h` (horizontal line), `V/v` (vertical line), `L/l` (line), and `C/c` (cubic bezier curve) commands.
Paths can be easily created visually using vector art programs like Inkscape or Adobe Illustrator, or web tools like [SvgPathEditor](https://yqnn.github.io/svg-path-editor/).  Keep in mind the limited command set though, as these tools occasionally try to use other unsupported commands.

Note that paths cannot start from anywhere other than the current potion bottle location, and they cannot teleport without leaving a trail.  Because of these limitations, the `M/m` move commands act as `L/l` line commands.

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

## `grindStartPercent`
This value specifies how much of the path is available by default, and how much must be unlocked by grinding the ingredient with the morter.
The value must be larger than 0, and less than 1.  A value of 0.1 will make 10% of the path be available pre-ground, a value of 0.5 will make 50% of the path be available, and so on.

Note that you cannot use 1 to make an ingredient that does not ever need to be ground, due to the way PotionCraft interprets ingredient paths.  You can instead use a value very close to 1, like `0.999`.

## `groundColor`

Specifies the color of the ground substance that appears when grinding this ingredient.

This can be a color code in a `#rrggbb` hexadecimal format, or a map of `r`, `g` and `b` values between 0 and 1.

## `isTeleportationIngredient`
This specifies whether the ingredient makes the potion perform a "teleport" effect, as seen on the crystal ingredients in the base game.

Teleportation effect ingredients will follow the path automatically and without coming into contact with any bones along the path.

## `stackItems`

This property takes an array of objects describing the items that appear when the player drags this ingredient out into the world.

Each stack item has the following properties:

### `sprite`

A file path (relative to this mod's folder) of the sprite to render for this stack item.

### `collision`

SVG path data describing the shape of the hitbox for this item when the item collides against the world (shelves, tables, ground)

This property uses the [SVG Path](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths) format, and supports the `M/m` (move) `H/h` (horizontal line), `V/v` (vertical line), and `L/l` (line) commands.
Paths can be easily created visually using vector art programs like Inkscape or Adobe Illustrator, or web tools like [SvgPathEditor](https://yqnn.github.io/svg-path-editor/).  Keep in mind the limited command set though, as these tools occasionally try to use other unsupported commands.

Note that collision currently only supports making the figure out of straight lines, so the `C/c` bezier curve commands do not function here.

The value of this property can take two forms: A svg path string, or an object containing the path and scale data:

```yml
collision: "M 5,5 L2,3 L3,2"
```

or

```yml
collision:
  data: "M 5,5 L2,3 L3,2"
  scaleX: 0.5
  scaleY: 0.5
```

### `selfCollision`

SVG path data describing the collision of this item against other stack items, particularly when inside the mortar.

In general, this collision shape should be smaller than the sprite, to allow the stack items to compress up when placed into the mortar and ground.

Otherwise, this option has the same behavior characteristics as `collision` above.

### `positionInStack`

A vector describing the position of this item when the entire stack of items is being held by the player.  When making ingredients that contain multiple items, this is used to position each item relative to the mouse.

It can take the form of a comma seperated string, or an object with x and y values:
```yml
positionInStack: 2,3
```
or
```yml
positionInStack:
  x: 2
  y: 3
```

### `angleInStack`

The angle this item takes when the entire stack of items is being held by the player.

This takes a number that represents the value in degrees.

### `grindsInto`

This takes an array of more stack items.  These items will replace the current item when the ingredient is ground in the morter.

Note that you have the option of specifying one or more items.  Specifying one item is useful when setting up progressively ground sprites for a single item.  Specifying multiple items can be useful when making items that need to split or break into multiple fragments.

This property is recursive, and each object in the array supports all stackItem properties.

## `isStackItemSolid`

If set to true, the stack items will behave as solid objects when being ground in the mortar.  Solid items must be crushed with some force, while non solid items smoothly grind as the pestle comes in contact with them.

## `soldBy`

__Supplied by plugin: `RoboPhredDev.PotionCraft.Crucible.NPCs`__

Specifies one or more npc traders to sell this ingredient.

```yml
soldBy:
  - npcTemplateName: "HerbalistNpc 1"
    minCount: 2
    maxCount: 4
    chanceToAppear: 0.4
  - npcTag:
      - SellsOrganic
    minCount: 2
    maxCount: 4
    chanceToAppear: 0.4
```

The npc to sell the ingredient can be specified in one of two ways: The npc template can be specified directly, or a 'npc tag' can be specified.  

### NPC Tags

NPC Tags are the recommended way to set up ingredient sales, as they allow your ingredient to be sold by npcs added by other mods, or any future npcs the game may add during development.  Each tag corresponds to an attribute an npc may have.  Crucible comes with several tags automatically applied to the base game npcs, and mods may define their own custom tags.

The tags that Crucible configures by default are:
```
SellsHerbs
SellsMushrooms
SellsCrystals
SellsAlchemyMachine
SellsOrganic
SellsInorganic
SellsIngredients
IsHerbalist
IsMushroomer
IsDwarfMiner
IsAlchemist
IsTravelingMerchant
IsGroundhogDayNpc
```

For example, to make your ingredient be sold by the alchemist after the infinite repeating day has been reached, you can specify:
```yml
soldBy:
  npcTag: 
    - IsAlchemist
    - IsGroundhogDayNpc
```

Or, if you want your ingredient to be sold by anyone who sells crystals:
```yml
soldBy:
  npcTag: SellsCrystals
```

### NPC Templates

PotionCraft uses a complex template system to generate its npcs.  If you know the name of the specific template of the npc trader you want to sell your ingredient, you can specify it with `npcTemplateName`.

### `minCount`

The minimum number of items this npc will stock.
If the npc decides to stock the item (see `chanceToAppear`), then the number of items they will have will be between this and `maxCount`.

### `maxCount`

The maximum number of items this npc will stock.
If the npc decides to stock the item (see `chanceToAppear`), then the number of items they will have will be `minCount` and this.

### `chanceToAppear`

The percent chance of this item appearing when the npc trader visits.  This is in a decimal form; 0.5 is 50%, 1 is 100%.