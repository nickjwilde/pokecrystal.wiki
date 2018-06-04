This tutorial is for how to add a new type for Pokémon or moves. As an example, we'll add the Fairy type introduced in Gen 6.


## Contents

1. [Define a type constant](#1-define-a-type-constant)
2. [Give the type a name](#2-give-the-type-a-name)
3. [List the type matchups](#3-list-the-type-matchups)
4. [Make it searchable in the Pokédex](#4-make-it-searchable-in-the-pokédex)
5. [Update Pokémon types](#5-update-pokémon-types)
6. [Update move types](#6-update-move-types)
7. [Change `POLKADOT_BOW` to boost Fairy moves](#7-change-polkadot_bow-to-boost-fairy-moves)


## 1. Define a type constant

Gen 2 was before the physical/special split, so the types after `SPECIAL` count as special, and the rest count as physical. Fairy moves are mostly special, so we'll add it there.

Edit [constants/type_constants.asm](../blob/master/constants/type_constants.asm):

```diff
 SPECIAL EQU const_value
 	const FIRE
 	const WATER
 	const GRASS
 	const ELECTRIC
 	const PSYCHIC
 	const ICE
 	const DRAGON
 	const DARK
+	const FAIRY
 TYPES_END EQU const_value
```