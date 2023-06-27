Chrysalis has variety of built-in utilities to help assist with mod development, registries, and general technical things!

## Templates

Particle Types:

- FadingTrailParticle
- GlowingSporeParticle
- GlowingSuspendedTownParticle
- RotatingFallingParticle

Items:

- EnchantmentGlintItem
- ModSmithingTemplateItem
- MobInEmptyBucketItem

Registry Helpers: (Located in RegistryHelpers class.)

- registerBasePotionRecipe
- registerLongPotionRecipe
- registerStrongPotionRecipe
- registerInvertedPotionRecipe

- registerStoneButton
- registerWoodenButton
- registerLeaves
- registerLog
- registerFireProofLog

- registerCustomLootTable

Misc:

- addInstrumentItem (Located in the CreativeTabHelper class, this assists with adding a new instrument and its variants to any Creative Mode tabs.)

## Accessors

**- ActivityAccessor**

_(Accesses Activity.class for mob activities.)_

**- BrewingRecipeRegistryMixin**

_(Allows for easier registering of Potion brewing recipes.)_

**- MemoryModuleAccessor**

_(Accesses MemoryModuleType.class for mob memory modules.)_

**- RenderSystemAccessor**

_(Accesses RenderSystem.class for rendering related things.)_

**- SensorTypeAccessor**

_(Accesses SensorType.class for mob AI sensors.)_

**- SimpleParticleTypeAccessor**

_(Accesses SimpleParticleType.class to assist with registering custom particles.)_

## Technical

**- Custom Emissive Textures**

_(With the help of a core shader in a built-in resource pack, any textures with a transparency of 252 will render as emissive textures in-game.)_

**- Uncapped Main Menu Framerate Limit**

_(The main menu's framerate is now tied to the player's set framerate limit in the settings rather than a hardcoded 60 FPS limit.)_

**- Screenshot to Clipboard**

_(Screenshots taken in-game are now automatically copied to the clipboard for easy sharing.)_

**- Fixed Rain Rendering in the Nether and the End**

_(Rain will no longer render in the Nether and End for a split second when teleporting.)_

**- Mobs Affected by Blindness**

_(Mobs are now properly affected by the Blindness status effect, which reduces their visibility percentage depending on the level of the effect.)_

**- More Mob Griefing Gamerules**

_(The mobGriefing gamerule has been split into four different gamerules for more control over the actions of mobs in your world. These gamerules consist of mobGriefing, passiveGriefing, dragonGriefing, and witherGriefing.)_

**- Vanilla Dimension Translation Strings**

_(In Chrysalis's language file, there are now translation strings for all three of vanilla Minecraft's dimensions.)_

## Custom Damage Types

**- mob_attack_bypasses_armor**

_(If a mob deals damage using this damage source, the damage will be able to bypass any armor the target is wearing.)_

**- mob_attack_bypasses_enchantments**

_(If a mob deals damage using this damage source, the damage will be able to bypass any protection-based enchantments.)_

**- mob_attack_bypasses_shield**

_(If a mob deals damage using this damage source, the damage will be able to bypass shields.)_

## Developer Utility Items

**- Heal Item**

_(When right-clicked with the item, the player's health will be set to the max value if not already on the max value.)_

**- Fill Hunger Item**

_(When right-clicked with the item, the player's hunger bar will be filled up to the max value if not already on the max value.)_

**- Teleport to Spawnpoint Item**

_(When right-clicked with the item, the player will be teleported to their spawnpoint if they have an existing spawnpoint.)_

- Kill Wand Item

_(Any mob that is hit with the Kill Wand will be instantly killed.)_