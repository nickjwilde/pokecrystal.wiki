In HGSS, XY and ORAS, it is possible to use Rock Smash and instead of encountering a Pokemon (or nothing...), you could also find an item from a small table of potential item drops.

This tutorial will go over how to achieve that functionality in pokecrystal. (This feature was adapted from [Polished Crystal](https://github.com/Rangi42/polishedcrystal), huge thanks to Rangi!)



## Contents
1. [Modify the overworld functionality](#1-modify-the-overworld-functionality)
2. [Adding the rock item code](#2-adding-the-rock-item-code)


## 1. Modify the overworld functionality

First, we must edit the `RockSmashScript` within [engine/events/overworld.asm](../blob/master/engine/events/overworld.asm):

```diff
	callasm RockMonEncounter
	readmem wTempWildMonSpecies
-	iffalse .done
+	iffalse .no_battle
	randomwildmon
	startbattle
	reloadmapafterbattle
-.done
	end

+.no_battle
+	callasm RockItemEncounter
+	iffalse .no_item
+	opentext
+	verbosegiveitem ITEM_FROM_MEM
+	closetext
+.no_item
+	end	
```

These changes stop the `RockSmashScript` from ending if it doesn't find a Pokemon, jumping to `.no_battle` if the game does not startle a Pokemon hiding within the rock, and then calling `RockItemEncounter` to determine whether or not an item will be rolled. If no item is rolled, the script will jump to `.no_item`, ending the script and giving the player nothing. 

But `RockItemEncounter` has yet to be defined, so these changes on their own will not work.


## 2. Adding the rock item code
We have to define `RockItemEncounter`, and a suitable place to put it would be in [engine/events/checkforhiddenitems.asm](../blob/master/engine/events/checkforhiddenitems.asm) at the bottom of the script:

```diff
.GetFarByte:
	ld a, [wBuffer1]
	call GetFarByte
	inc hl
	ret
+
+RockItemEncounter:
+	ld hl, .RockItems
+	call Random
+.loop
+	sub [hl]
+	jr c, .ok
+	inc hl
+	inc hl
+	jr .loop
+
+.ok
+	ld a, [hli]
+	inc a
+	jr z, .done
+	ld a, [hli]
+.done
+	ld [wScriptVar], a
+	ret
+	
+.RockItems:
+	db 2 percent, MAX_REVIVE
+	db 2 percent, THICK_CLUB
+	db 2 percent, NUGGET
+	db 2 percent, STAR_PIECE
+	db 4 percent, BIG_PEARL
+	db 8 percent, ETHER
+	db 10 percent, HARD_STONE
+	db 10 percent, SOFT_SAND
+	db 20 percent, PEARL
+	db 25 percent, BRICK_PIECE
+	db -1
```

For starters, `RockItemEncounter` will load the `.RockItems` table into `hl`, and then call `Random`, which will load a random byte (i.e., a value between 0 and 255) in `a`. With this random value generated, it performs comparisons against the probabilities encoded in the `.RockItems` table, picking an item with the listed odds (out of 256: in the example, there's a 2 percent [or 5 in 256] chance of getting a Max Revive, and a 25 percent [or 64 in 256] chance of getting a Brick Piece). For more info about how the `percent` symbol works, go to [macros/data.asm](https://github.com/pret/pokecrystal/blob/master/macros/data.asm).

Since the probabilities in the table add up to less than 100 percent, the `db -1` line at the end indicates the end of the table. If this line is reached, the function will load a 0 (which represents `NO_ITEM`), indicating that the rocks didn't contain an item. If this is the case, the `iffalse .no_item` line in the script will skip giving an item to the player. Otherwise, the selected item, which will have already been loaded into the script variable (`wScriptVar`) by the function, will be awarded to the player by the script.

And there you have it, the player can now find items within smashed rocks! You can add your own items and chances by editing the `.RockItems` table in `checkhiddenitems.asm`, or even add something more complex like the Fossils/Old Amber from RBY.

Note that the probabilities can only add up to 256 or less. (If they add up to 256 exactly, the final `db -1` is not needed, but it can be left in place just in case.) If they add up to more than 256, the last entries in the table will be inaccessible.

![Screenshot](https://i.imgur.com/E1CW3yK.png)