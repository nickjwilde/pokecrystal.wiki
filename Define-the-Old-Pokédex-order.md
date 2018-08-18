This tutorial allows you to give the Old Pokédex mode a different order than the index order of the Pokémon themselves.


## Contents

1. [Define the Old Mode order](#1-define-old-pokédex-order)
2. [Edit how Old Mode is implemented](#2-edit-how-old-mode-is-implemented)


## 1. Define the Old Mode order

Create **data/pokemon/dex_order_old.asm**:

```diff
+OldPokedexOrder:
+	db BULBASAUR
+	db IVYSAUR
+	db VENUSAUR
+	...
+	db LUGIA
+	db HO_OH
+	db CELEBI
```

This defines the order in which the Pokémon will appear in the Old Mode Pokédex, in the same way as [data/pokemon/dex_order_new.asm](blob/master/data/pokemon/dex_order_new.asm) does for the New Mode.

And include this file in the ROM, such that it gets built.

Edit [engine/pokedex/pokedex.asm](../blob/master/engine/pokedex/pokedex.asm)

```diff
 INCLUDE "data/pokemon/dex_order_alpha.asm"

 INCLUDE "data/pokemon/dex_order_new.asm"
+
+INCLUDE "data/pokemon/dex_order_old.asm"

 Pokedex_DisplayModeDescription:
```

You can leave the order as is, or change it up to your liking.


## 2. Edit how Old Mode is implemented

We're going to reuse the same code that's used for the New Mode Pokédex, but instead of using `NewPokedexOrder`, we're goint to tell it to use `OldPokedexOrder`. This ensures that the Pokémon are displayed in the order we want them to in the Old Mode Pokédex.

Edit [engine/pokedex/pokedex.asm](../blob/master/engine/pokedex/pokedex.asm):

```diff
 Pokedex_OrderMonsByMode:
 	...
 .NewMode:
 	ld de, NewPokedexOrder
+.do_dex
 	ld hl, wPokedexOrder
 	ld c, NUM_POKEMON
 .loopnew
 	ld a, [de]
 	inc de
 	ld [hli], a
 	dec c
 	jr nz, .loopnew
 	call .FindLastSeen
 	ret

 .OldMode:
-	ld hl, wPokedexOrder
-	ld a, $1
-	ld c, NUM_POKEMON
-.loopold
-	ld [hli], a
-	inc a
-	dec c
-	jr nz, .loopold
-	call .FindLastSeen
-	ret
+	ld de, OldPokedexOrder
+	jr .do_dex
```

That's it! Now we have two Pokédex modes, Old and New, each with their own custom order that doesn't depend on the internal index order.
