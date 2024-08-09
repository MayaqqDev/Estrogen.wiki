<img alt="Visualization of an estrogen pill box" src="https://github.com/user-attachments/assets/ad7345c3-1386-4fc9-adc6-85f4248f8275" width="200" align="right">

The estrogen pill box is a decoration block that also can function as dense storage. It can be uncrafted back into nine [[estrogen pills|Estrogen Pill]]. The rotation upon placing the block is based on the player's facing direction. Currently, no variant exists for [[crystal estrogen pills|Crystal Estrogen Pill]].

There is no functional use outside of decoration and inventory management. It features [unique sounds for placing, breaking, and hitting](#Sounds) the block.

# Obtaining
### Crafting
| Ingredients | Recipe |
| ----------- | ------ |
| [[Estrogen Pill]] | ![Visualization of the estrogen pill box's crafting recipe](https://github.com/user-attachments/assets/a8b678ed-6e0d-4c4c-8ca5-382ab98bddde) |

# Texture
The texture used by the estrogen pill box was made by [Falkory](https://ko-fi.com/falkory). It is inspired by pill boxes seen in the real-world. Its individual faces can be found in the repository [here](https://github.com/MayaqqDev/Estrogen/tree/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/textures/block/estrogen_pill_block).

# Sounds
The place, break, step, and hit sound effects were recorded and edited by [erora](https://erora.live). They are heavily-edited composites of sounds produced by pill bottles and cotton swab boxes.

### Generic
| Sound | Subtitles | Source | Description | Resource location | Translation key | Volume | Pitch | Attenuation distance |
| ----- | --------- | ------ | ----------- | ----------------- | --------------- | ------ | ----- | -------------------- |
| [1](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/break/break1.ogg) [2](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/break/break2.ogg) [3](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/break/break3.ogg) | None | Blocks | Once the block has broken | `estrogen.pill_box_break` | None | 1.0  | 1.0 | 16 |
| [1](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/place/place1.ogg) [2](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/place/place2.ogg) [3](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/place/place3.ogg) | None | Blocks | When the block is placed | `estrogen.pill_box_place` | None | 1.0  | 1.0 | 16 |
| [1](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/step/step1.ogg) [2](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/step/step2.ogg) [3](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/step/step3.ogg) | None | Blocks | While the block is in the process of being broken | `estrogen.pill_box_step` | None | 1.0  | 1.0 | 16 |
| [1](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/step/step1.ogg) [2](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/step/step2.ogg) [3](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/step/step3.ogg) | None | [Entity-Dependent](https://minecraft.wiki/w/Sound#Entity-dependent_categories) | Falling on the block with fall damage | `estrogen.pill_box_step` | None | 0.5 | 1.0 | 16 |
| [1](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/step/step1.ogg) [2](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/step/step2.ogg) [3](https://github.com/MayaqqDev/Estrogen/blob/18f3c99196a0e049f4fb527b8b8633c28c1de544/common/src/main/resources/assets/estrogen/sounds/pill_box/step/step3.ogg) | None | [Entity-Dependent](https://minecraft.wiki/w/Sound#Entity-dependent_categories) | Walking on the block | `estrogen.pill_box_step` | None | 1.0  | 1.0 | 16 |

# History
| Version | Changes |
| ------- | ------- |
| 4.3.0 (unreleased) | New sound effects recorded by erora. |
| 4.2.1   | Can now be rotated in all directions.<br/>Fixed incorrect texture order. |
| 4.2.0   | Added to the mod. |