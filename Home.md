hello! im using fusion for 2 projects of mine. overlayed snow, and overlayed snow mod support. i ran into an issue with the mod support vers where everything breaks when 1 of the 2 supported mods are not present. this is how the pack is structured

```
assets/
└── minecraft/
    └── fusion/model_modifiers/bocks/snow.json
    └── models/models/blocks/snow_overlay_modded.json
    └── textures/block/snow/
                      └── snow_overlay_modded.png
                      └── snow_overlay_modded.png.mcmeta
└── mod_compat/
    └── fusion/model_modifiers/bocks/snow.json
    └── models/models/blocks/snow_overlay_modded.json
    └── textures/block/snow/
                      └── snow_overlay_modded.png
                      └── snow_overlay_modded.png.mcmeta
pack.png
pack.mcmeta
```

not really organized, and some things arent needed im sure. anyways, here is my snow_overlay_modded.json

snow_overlay_modded.json
```json
{
	"loader": "fusion:model",
	"type": "connecting",
	"textures": {
		"particle": "block/snow/snow_block",
		"snow_overlay_modded": "block/snow/snow_overlay_modded"
	},
	"connections": [
		{"type": "match_block", "block": "cold_sweat:sewing_table"},
		{"type": "match_block", "block": "cold_sweat:boiler"},
		{"type": "match_block", "block": "decorative_blocks:rocky_dirt"},
		{"type": "match_block", "block": "decorative_blocks:oak_beam"},
		{"type": "match_block", "block": "decorative_blocks:birch_beam"},
		{"type": "match_block", "block": "decorative_blocks:spruce_beam"},
		{"type": "match_block", "block": "decorative_blocks:acacia_beam"},
		{"type": "match_block", "block": "decorative_blocks:jungle_beam"},
		{"type": "match_block", "block": "decorative_blocks:dark_oak_beam"},
		{"type": "match_block", "block": "decorative_blocks:mangrove_beam"},
		{"type": "match_block", "block": "decorative_blocks:cherry_beam"},
		{"type": "match_block", "block": "decorative_blocks:warped_beam"},
		{"type": "match_block", "block": "decorative_blocks:crimson_beam"}

	],
	"elements": [
		{
			"from": [-0.01, -16, -0.01],
			"to": [16.02, 0, 16.02],
			"faces": {
				"north": {"uv": [0, 0, 16, 16], "texture": "#snow_overlay_modded", "cullface": "north"},
				"east": {"uv": [0, 0, 16, 16], "texture": "#snow_overlay_modded", "cullface": "east"},
				"south": {"uv": [0, 0, 16, 16], "texture": "#snow_overlay_modded", "cullface": "south"},
				"west": {"uv": [0, 0, 16, 16], "texture": "#snow_overlay_modded", "cullface": "west"}
			}
		},
		{
			"from": [0, -16, 0],
			"to": [16, 0, 16],
			"faces": {
				"north": {"uv": [0, 0, 16, 16], "texture": "#snow_overlay_modded", "cullface": "north"},
				"east": {"uv": [0, 0, 16, 16], "texture": "#snow_overlay_modded", "cullface": "east"},
				"south": {"uv": [0, 0, 16, 16], "texture": "#snow_overlay_modded", "cullface": "south"},
				"west": {"uv": [0, 0, 16, 16], "texture": "#snow_overlay_modded", "cullface": "west"}
			}
		}
	]
}
```

i know this current setup doesnt work as the block ids in the snow_overlay_modded.json will break the pack when 1 of the 2 mods arent present. what im trying to figure out is how to fix that and structure is so that it works when either or of the support mods are present.