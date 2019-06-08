This is a tutorial on how to use 32 more tiles on the Town Map! It's actually pretty simple. I recommend reading the [town map editing tutorial](https://github.com/pret/pokecrystal/wiki/Edit-the-Town-Map) first to get to know how the town map works. Please note that GSCTME doesn't support this improvement, so if you're planning on using that for editing the town map, sorry, you'll have to manually edit the [gfx/pokegear/johto.bin](https://github.com/pret/pokecrystal/blob/master/gfx/pokegear/johto.bin) file in a hex editor. 

## Move text out of the way

Follow steps 1 - 5 of [Expand-tilesets-from-192-to-255-tiles](https://github.com/pret/pokecrystal/wiki/Expand-tilesets-from-192-to-255-tiles) to move usable text from the bottom left part of VRAM.

## Replace tile IDs

Edit [engine/pokegear/pokegear.asm](https://github.com/pret/pokecrystal/blob/master/engine/pokegear/pokegear.asm):
```diff
 Pokegear_LoadGFX:
 	call ClearVBank1
 	ld hl, TownMapGFX
 	ld de, vTiles2
 	ld a, BANK(TownMapGFX)
 	call FarDecompress
 	ld hl, PokegearGFX
-	ld de, vTiles2 tile $30
+	ld de, vTiles2 tile $50
 	ld a, BANK(PokegearGFX)
 	call FarDecompress
```
```diff
 InitPokegearTilemap:
 	xor a
 	ldh [hBGMapMode], a
 	hlcoord 0, 0
 	ld bc, SCREEN_WIDTH * SCREEN_HEIGHT
-	ld a, $4f
+	ld a, $6f
```
```diff
 .PlacePhoneBars:
	hlcoord 17, 1
-	ld a, $3c
+	ld a, $5c
	ld [hli], a
	inc a
	ld [hl], a
	hlcoord 17, 2
	inc a
	ld [hli], a
	call GetMapPhoneService
	and a
	ret nz
	hlcoord 18, 2
-	ld [hl], $3f
+	ld [hl], $5f
	ret
```
```diff
 Pokegear_FinishTilemap:
	hlcoord 0, 0
	ld bc, $8
-	ld a, $4f
+	ld a, $6f
	call ByteFill
	hlcoord 0, 1
	ld bc, $8
-	ld a, $4f
+	ld a, $6f
	call ByteFill
	ld de, wPokegearFlags
	ld a, [de]
 ...
	call nz, .PlaceRadioIcon
	hlcoord 0, 0
-	ld a, $46
+	ld a, $66
	call .PlacePokegearCardIcon
	ret

 .PlaceMapIcon:
	hlcoord 2, 0
-	ld a, $40
+	ld a, $60
	jr .PlacePokegearCardIcon

 .PlacePhoneIcon:
	hlcoord 4, 0
-	ld a, $44
+	ld a, $64
	jr .PlacePokegearCardIcon

 .PlaceRadioIcon:
	hlcoord 6, 0
-	ld a, $42
+	ld a, $62
```
```diff
 PokegearMap_UpdateLandmarkName:
	push af
	hlcoord 8, 0
	lb bc, 2, 12
	call ClearBox
	pop af
	ld e, a
	push de
	farcall GetLandmarkName
	pop de
	farcall TownMap_ConvertLineBreakCharacters
	hlcoord 8, 0
-	ld [hl], $34
+	ld [hl], $54
	ret
```
```diff
 _FlyMap:
 ...
	ld de, FlyMapLabelBorderGFX
-	ld hl, vTiles2 tile $30
+	ld hl, vTiles2 tile $50
	lb bc, BANK(FlyMapLabelBorderGFX), 6
	call Request1bpp
```
```diff
 TownMapBubble:
 ; Draw the bubble containing the location text in the town map HUD

 ; Top-left corner
	hlcoord 1, 0
-	ld a, $30
+	ld a, $50
	ld [hli], a
 ...
 ; Top-right corner
-	ld a, $31
+	ld a, $51
	ld [hl], a
	hlcoord 1, 1
 ...
 ; Bottom-left corner
	hlcoord 1, 2
-	ld a, $32
+	ld a, $52
	ld [hli], a
 ...
 ; Bottom-right corner
-	ld a, $33
+	ld a, $53
	ld [hl], a
 ...
 ; Up/down arrows
	hlcoord 18, 1
-	ld [hl], $34
+	ld [hl], $54
	ret
```
```diff
 TownMapPals:
 ; Assign palettes based on tile ids
 	hlcoord 0, 0
 	decoord 0, 0, wAttrMap
 	ld bc, SCREEN_WIDTH * SCREEN_HEIGHT
 .loop
 ; Current tile
 	ld a, [hli]
 	push hl
-; The palette map covers tiles $00 to $5f; $60 and above use palette 0
+; The palette map covers tiles $00 to $77, $78 and above aren't available
-	cp $60
+	cp $78
	jr nc, .pal0
```
```diff
 LoadTownMapGFX:
	ld hl, TownMapGFX
	ld de, vTiles2
-	lb bc, BANK(TownMapGFX), $30
+	lb bc, BANK(TownMapGFX), $50
	call DecompressRequest2bpp
	ret
```

## Add two rows of palettes

Edit gfx/pokegear/town_map_palette_map.asm
```diff
 ; gfx/pokegear/town_map.png
	townmappals EARTH,    EARTH,    EARTH,    MOUNTAIN, MOUNTAIN, MOUNTAIN, BORDER,   BORDER
	townmappals EARTH,    EARTH,    CITY,     EARTH,    POI,      POI_MTN,  POI,      POI_MTN
	townmappals EARTH,    EARTH,    EARTH,    MOUNTAIN, MOUNTAIN, MOUNTAIN, BORDER,   BORDER
	townmappals EARTH,    EARTH,    BORDER,   EARTH,    EARTH,    BORDER,   BORDER,   BORDER
	townmappals EARTH,    EARTH,    EARTH,    MOUNTAIN, MOUNTAIN, MOUNTAIN, BORDER,   BORDER
	townmappals BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER
+	townmappals BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER
+	townmappals BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER
+	townmappals BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER
+	townmappals BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER
 ; gfx/pokegear/pokegear.png
	townmappals BORDER,   BORDER,   BORDER,   BORDER,   POI,      POI,      POI,      BORDER
	townmappals BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER
	townmappals CITY,     CITY,     CITY,     CITY,     CITY,     CITY,     CITY,     CITY
	townmappals CITY,     CITY,     CITY,     CITY,     CITY,     CITY,     CITY,     BORDER
	townmappals CITY,     CITY,     CITY,     CITY,     CITY,     CITY,     CITY,     CITY
	townmappals BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER,   BORDER
```

## Fix the Makefile

Edit the Makefile to get rid of the empty tiles in the pokegear.png file.
```diff
-gfx/pokegear/pokegear.2bpp: rgbgfx += -x2
+gfx/pokegear/pokegear.2bpp: rgbgfx += -x8
```

## Replace files

Open up gfx/pokegear/clock.tilemap.rle in a hex editor of your choosing and replace it with
`6F 08 6F 04 50 01 7F 06 51 01 6F 08 6F 04 7F 08 6F 0C 52 01 7F 06 53 01 6F 14 6F 02 06 01 07 0E 17 01 6F 02 6F 02 16 01 7F 0E 16 01 6F 02 6F 02 16 01 7F 0E 16 01 6F 02 6F 02 16 01 7F 0E 16 01 6F 02 6F 02 16 01 7F 0E 16 01 6F 02 6F 02 16 01 7F 0E 16 01 6F 02 6F 02 26 01 07 0E 27 01 6F 02 6F 14 FF`

Open up gfx/pokegear/radio.tilemap.rle in a hex editor and replace it with
`6F 08 06 01 07 0A 17 01 6F 08 16 01 6F 02 57 01 6F 01 58 01 59 01 6F 01 5A 01 6F 02 16 01 68 08 16 01 5B 0A 16 01 69 08 16 01 6F 0A 16 01 69 08 16 01 56 01 7F 01 6A 01 6B 01 6C 01 6D 01 6E 01 7F 02 55 01 16 01 69 08 26 01 07 0A 27 01 69 14 69 14 69 01 7F 12 69 01 69 01 7F 12 69 01 69 01 7F 12 69 01 69 14 FF`

Open up gfx/pokegear/phone.tilemap.rle in a hex editor and replace it with
`6F 08 06 01 07 0A 17 01 6F 08 16 01 6F 0A 16 01 06 01 07 07 27 01 6F 0A 16 01 16 01 7F 12 16 01 16 01 7F 12 16 01 16 01 7F 12 16 01 16 01 7F 12 16 01 16 01 7F 12 16 01 16 01 7F 12 16 01 16 01 7F 12 16 01 16 01 7F 12 16 01 16 01 7F 12 16 01 FF`

Replace gfx/pokegear/town_map.png with the file below, or a new image with new tiles. Keep it 128x40 with border tiles in the same place as the ones below.

![](https://cdn.discordapp.com/attachments/400679873539997697/586185380676763648/town_map.png)

Replace gfx/pokegear/pokegear.png with

![](https://cdn.discordapp.com/attachments/400679873539997697/586184974865006592/pokegear.png)

## Fix Pokedex

engine/pokedex/pokedex.asm
```diff
 DexEntryScreen_MenuActionJumptable:
 ...
 .Area:
 ...
 	predef Pokedex_GetArea
	call Pokedex_BlackOutBG
+	call Pokedex_LoadGFX
+	call Pokedex_LoadAnyFootprint

```
That will fix the tiles not being fixed when exiting the map.

## Create your own map

Then, edit [gfx/pokegear/johto.bin](https://github.com/pret/pokecrystal/blob/master/gfx/pokegear/johto.bin) and [gfx/pokegear/kanto.bin](https://github.com/pret/pokecrystal/blob/master/gfx/pokegear/kanto.bin) following the [Edit-the-Town-Map](https://github.com/pret/pokecrystal/wiki/Edit-the-Town-Map) tutorial.

