Pokémon Sword and Shield merged friendship and affection, and as a result, merged the affection effects as well.
This tutorial implements the chance to endure an attack that would otherwise cause the Pokémon to faint. This effect does not occur for enemy trainers or during link battles.

## Contents
1. [Add the Friendship Endure text](#1-add-the-friendship-endure-text)
2. [Update the ApplyDamage battle command](#2-update-the-applydamage-battle-command)

## 1. Add the Friendship Endure text
In [data/text/battle.asm](../blob/master/data/text/battle.asm), we add in a new text string for when an attack is endured through friendship.
```diff
EnduredText:
 	text "<TARGET>"
 	line "ENDURED the hit!"
 	prompt

+EnduredFriendshipText:
+	text "<TARGET>"
+	line "held on for you!"
+	prompt
```

## 2. Update the ApplyDamage battle command
Next, in [engine/battle/effect_commands.asm](../blob/master/engine/battle/effect_commands.asm), we need to find `BattleCommand_ApplyDamage` label.
there are several changes to be made in this section
```diff
BattleCommand_ApplyDamage:
    ld a, BATTLE_VARS_SUBSTATUS1_OPP
    call GetBattleVar
    bit SUBSTATUS_ENDURE, a
-   jr z, .focus_band
+   jr z, .friendship_endure
    
    call BattleCommand_FalseSwipe
    ld b, 0
    jr nc, .damage
    ld b, 1
    jr .damage

+.friendship_endure
+    ld a, [wLinkMode]
+    cp LINK_COLOSSEUM
+    jr z, .focus_band
+
+    ld hl, wBattleMonHappiness
+    ldh a, [hBattleTurn]
+    and a
+    jr z, .focus_band
+
+    ld a, [hl]
+    cp 255
+    jr z, .endure_high
+    cp 220
+    jr nc, .endure_mid
+    cp 180
+    jr c, .focus_band
+; fallthrough
+    ld b, 12 percent
+    jp .friendship_endure_checks
+.endure_mid
+    ld b, 18 percent
+    jr .friendship_endure_checks
+.endure_high
+    ld b, 25 percent
+
+.friendship_endure_checks
+    call BattleRandom
+    cp b
+    jr c, .focus_band
+
+    call BattleCommand_FalseSwipe
+    ld b, 0
+    jr nc, .damage
+    ld b, 3
+    jr .damage
+
.focus_band
     ...
     
.done_damage
     pop bc
     ld a, b
     and a
     ret z

-    dec a
-    jr nz, .focus_band_text
-    ld hl, EnduredText
+    dec a
+    jr z,.endured_text
+    dec a
+    jr z, .focus_band_text
+    ld hl, EnduredFriendshipText
+    jp StdBattleTextbox
+
+.endured_text
+    ld hl, EnduredText
     jp StdBattleTextbox

 .focus_band_text
    ...
```