<img alt="Visualization of a cookie jar with various states of cookies" src="https://github.com/user-attachments/assets/1510b638-8937-4ea5-a94f-a7b16d7e95de" width="200" align="right">

The cookie jar is used to store up to 512 [cookies](https://minecraft.wiki/w/Cookie) or [[estrogen chip cookies|Estrogen Chip Cookie]]. Cookie types cannot be mixed within a single cookie jar. It can be accessed by using (right-clicking) with a cookie or empty hand, or through conventional inventory interaction methods such as [funnels](https://create.fandom.com/wiki/Andesite_Funnel) and [chutes](https://create.fandom.com/wiki/Chute). When broken, all stored cookies will be dropped.

It features [unique sounds for placing, inserting cookies, breaking, and hitting](#Sounds). This block was primarily programmed and contributed by [Naomi](https://naomieow.xyz), with major bug fixes and contributions by [TheRobbie73](https://github.com/TheRobbie73).

# Obtaining
### Crafting
| Ingredients | Recipe |
| ----------- | ------ |
| [Glass Pane](https://minecraft.wiki/w/Glass_Pane) +<br/>[Zinc Nugget](https://create.fandom.com/wiki/Zinc_Nugget) | ![Visualization of the cookie jar's crafting recipe](https://github.com/user-attachments/assets/2ec36f0b-dcf7-4684-8c7a-a455b894a8ed) |

# Usage
When used, one cookie or [[estrogen chip cookie|Estrogen Chip Cookie]] will be taken from the player's held item stack and inserted into the cookie jar. As long as one cookie of either type is in the cookie jar, only other cookies of that same type can be inserted. To access the stored cookies, use (right-click) the cookie jar with an empty hand, which will extract one of the stored cookies into the player's inventory. By default, up to 512 cookies can be inserted into the cookie jar before it is full. This is visually displayed through the cookie jar's block model. The cookie jar will refuse the insertion of new items if full.

<img src="https://github.com/user-attachments/assets/4302f146-9d0e-4197-a750-e3f2d9eb80c3" width="33%" align="right">

Alternatively, all conventional inventory interaction methods work to insert and extract items from the cookie jar. This includes [hoppers](https://minecraft.wiki/w/Hopper), [droppers](https://minecraft.wiki/w/Dropper), [funnels](https://create.fandom.com/wiki/Andesite_Funnel), [chutes](https://create.fandom.com/wiki/Chute), [ME systems](https://guide.appliedenergistics.org/1.20.1/ae2-mechanics/import-export-storage), [RS systems](https://refinedmods.com/refined-storage/input-and-output/getting-items-in-and-out.html#nav-getting-items-in-and-out), and more. This may be useful when compactly mass producing estrogen chip cookies without using other mods with mass single-item storage.

When broken, all items within the cookie jar will be dropped as individual items, along with the cookie jar itself.

# Texture
The amount of stored cookies are displayed through nine states which use the stored cookie item model. Its [blockstate](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/blockstates/cookie_jar.json), [block model](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/models/block/cookie_jar/cookie_jar.json), [item model](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/models/item/cookie_jar.json), and [textures](https://github.com/MayaqqDev/Estrogen/tree/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/textures/block/cookie_jar) are linked respectively.

# Sounds
The place, cookie insertion, failed cookie insertion, break, step, and hit sound effects were recorded and edited by [erora](https://erora.live). They are heavily-edited composites of sounds produced by dropping cookies into a large glass jar and Minecraft's glass sounds.

The cookie insertion sound effect pitch varies depending on how full the cookie jar is. It ranges from 75% completely empty to 125%  completely full.

### Generic
| Sound | Subtitles | Source | Description | Resource location | Translation key | Volume | Pitch | Attenuation distance |
| ----- | --------- | ------ | ----------- | ----------------- | --------------- | ------ | ----- | -------------------- |
| [1](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/break/break1.ogg) [2](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/break/break2.ogg) [3](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/break/break3.ogg) | None | Blocks | Once the block has broken | `estrogen.jar_break` | None | 1.0 | 1.0 | 16 |
| [1](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/place/place1.ogg) [2](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/place/place2.ogg) [3](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/place/place3.ogg) | None | Blocks | When the block is placed | `estrogen.jar_place` | None | 1.0 | 1.0 | 16 |
| [1](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/step/step1.ogg) [2](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/step/step2.ogg) [3](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/step/step3.ogg) | None | Blocks | While the block is in the process of being broken | `estrogen.jar_step` | None | 0.25 | 1.0 | 16 |
| [1](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/step/step1.ogg) [2](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/step/step2.ogg) [3](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/step/step3.ogg) | None | [Entity-Dependent](https://minecraft.wiki/w/Sound#Entity-dependent_categories) | Falling on the block with fall damage | `estrogen.jar_step` | None | 0.5 | 1.0 | 16 |
| [1](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/step/step1.ogg) [2](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/step/step2.ogg) [3](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/step/step3.ogg) | None | [Entity-Dependent](https://minecraft.wiki/w/Sound#Entity-dependent_categories) | Walking on the block | `estrogen.jar_step` | None | 0.15 | 1.0 | 16 |

### Unique
| Sound | Subtitles | Source | Description | Resource location | Translation key | Volume | Pitch | Attenuation distance |
| ----- | --------- | ------ | ----------- | ----------------- | --------------- | ------ | ----- | -------------------- |
| [1](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/full/full1.ogg) [2](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/full/full2.ogg) [3](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/full/full3.ogg) | None | Blocks | Unsuccessfully inserting item | `estrogen.jar_full` | None | 1.0 | 1.0 | 16 |
| [1](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/insert/insert1.ogg) [2](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/insert/insert2.ogg) [3](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/cookie_jar/insert/insert3.ogg) | None | Blocks | Inserting cookies | `estrogen.jar_step` | None | 1.0 | 0.75 - 1.25 | 16 |

# Advancements
| Icon | Advancement | In-game description | Actual requirements |
| ---- | ----------- | ------------------- | ------------------- |
| ![Representation of the advancement in-game](https://github.com/user-attachments/assets/2057ff4e-02fd-48ae-b4a5-0361c884a628) | Accept & Continue | This mod requires cookies to work properly. Please inset the into the jar | Insert a cookie or [[estrogen chip cookie\|Estrogen Chip Cookie]] into the jar. |


# History
| Version | Changes |
| ------- | ------- |
| 4.3.0 (unreleased) | New sound effects recorded by erora.<br/>Fixed item inventory desync. |
| 4.2.7   | Created recipe to craft the cookie jar. |
| 4.2.0   | Added to the mod. |