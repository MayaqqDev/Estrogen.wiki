# Custom Armor Data for chest feature
To make your custom armor model work with Estrogen's chest feature, you just simply need to add a singular per-armor compat asset file (This means it can be provided with a simple resourcepack).
the file should be named and located as this:
`/resources/assets/<modid of the armor>/estrogen_armor_data/<armor item name>.json`

### Json Contents
As for the contents of this json, you simply specify the texture, main uv, left uv, right uv and the size of the texture:

```{
  "texture": "<armor texture>.png",
  "uv": [0, 0],
  "left_uv": [0, 0],
  "right_uv": [0, 0],
  "size": [0, 0]
}
```

![image](https://github.com/user-attachments/assets/896a8391-98dc-4783-9adf-d8c615257e05)


### Example
You can find example here of Ad Astra jetsuit: [texture](https://github.com/terrarium-earth/Ad-Astra/blob/1.20.x/common/src/main/resources/assets/ad_astra/textures/entity/armor/jet_suit.png) and [json](https://github.com/MayaqqDev/Estrogen/blob/83246c259f2e2dfa8face98cc0970c071c2e143b/common/src/main/resources/assets/ad_astra/estrogen_armor_data/jet_suit.json#L4)