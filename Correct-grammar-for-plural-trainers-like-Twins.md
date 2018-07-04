Battles begin with the phrase "*&lt;ENEMY&gt;* wants to battle!" and end with "*&lt;ENEMY&gt;* was defeated!" This makes sense if "*&lt;ENEMY&gt;*" is something like "YOUNGSTER JOEY", but it's ungrammatical for plural trainers like "TWINS AMY & MAY".

Gen 3 addressed this issue by changing the phrases to "*&lt;ENEMY&gt;* would like to battle!" and "Player defeated *&lt;ENEMY&gt;*!" And then Gen 4 changed the starting phrase to "You are challenged by *&lt;ENEMY&gt;*!" But some people don't like the politeness of Gen 3, or the passive voice of Gen 4. (\*ahem\*) Plus they're both more verbose than the original Gen 2 phrases, which really matters when the textboxes are so small, and the "*&lt;ENEMY&gt;*" name can take up an entire line (like "MYSTICALMAN EUSINE").

The alternative is to use the correct grammar for plural trainers: "*&lt;ENEMY&gt;* **want** to battle!" and "*&lt;ENEMY&gt;* **were** defeated!" This is fairly simple to implement. If you've worked with event scripts before but not assembly code, this is a good feature to start with.


## Contents

1. [Define alternative plural phrases](#1-define-alternative-plural-phrases)
2. [Define plural trainers](#2-define-plural-trainers)
3. [Use "&lt;ENEMY&gt; want to battle!"](#3-use-enemy-want-to-battle)
4. [Use "&lt;ENEMY&gt; were defeated!"](#4-use-enemy-were-defeated)
5. [Use "&lt;ENEMY&gt; are about to use…"](#5-use-enemy-are-about-to-use)


## 1. Define alternative plural phrases

Edit [data/text/battle.asm](../blob/master/data/text/battle.asm):

```diff
 WantsToBattleText::
 	text "<ENEMY>"
 	line "wants to battle!"
 	prompt
+
+WantToBattlePluralText::
+	text "<ENEMY>"
+	line "want to battle!"
+	prompt

 ...

 BattleText_EnemyWasDefeated:
 	text "<ENEMY>"
 	line "was defeated!"
 	prompt
+
+BattleText_PluralEnemyWereDefeated:
+	text "<ENEMY>"
+	line "were defeated!"
+	prompt

 ...

 BattleText_EnemyIsAboutToUseWillPlayerChangeMon:
 	text "<ENEMY>"
 	line "is about to use"
 	cont "@"
 	text_from_ram wEnemyMonNick
 	text "."

 	para "Will <PLAYER>"
 	line "change #MON?"
 	done
+
+BattleText_PluralEnemyAreAboutToUseWillPlayerChangeMon:
+	text "<ENEMY>"
+	line "are about to use"
+	cont "@"
+	text_from_ram wEnemyMonNick
+	text "."
+
+	para "Will <PLAYER>"
+	line "change #MON?"
+	done
```

(Yes, while looking through the file I found a third phrase using "&lt;ENEMY&gt;" that needed a different plural form. All the rest are okay as-is.)


## 2. Define plural trainers

Edit [engine/battle/core.asm](../blob/master/engine/battle/core.asm):

```diff
 IsKantoGymLeader:
 	ld hl, KantoGymLeaders
 	jr IsGymLeaderCommon
 
 IsGymLeader:
 	ld hl, GymLeaders
 IsGymLeaderCommon:
 	push de
 	ld a, [wOtherTrainerClass]
 	ld de, 1
 	call IsInArray
 	pop de
 	ret
 
 INCLUDE "data/trainers/leaders.asm"
+
+IsPluralTrainer:
+; return z for plural trainers
+	ld a, [wOtherTrainerClass]
+	cp TWINS
+	ret
```

`IsPluralTrainer` sets the **z**ero flag if `[wOtherTrainerClass]` is `TWINS`. If you had more plural classes, like `ACE_DUO` or `SIS_AND_BRO`, you could check for them all like this:

```
IsPluralTrainer:
; return z for plural trainers
	ld a, [wOtherTrainerClass]
	cp TWINS
	ret z
	cp ACE_DUO
	ret z
	; ...etc
	cp SIS_AND_BRO
	ret
```

We're not using the more complicated `IsGymLeaderCommon` method, which calls `IsInArray`, because it's overkill without a long list of items to check.

Now we just have to find where those three original phrases are used, and call `IsPluralTrainer` to decide whether to use the new phrases instead.


## 3. Use "&lt;ENEMY&gt; want to battle!"

Edit [engine/battle/core.asm](../blob/master/engine/battle/core.asm) again:

```diff
 BattleStartMessage:
 	...

+	ld hl, WantToBattlePluralText
+	call IsPluralTrainer
+	jr z, .PlaceBattleStartText
 	ld hl, WantsToBattleText
 	jr .PlaceBattleStartText
```


## 4. Use "&lt;ENEMY&gt; were defeated!"

Edit [engine/battle/core.asm](../blob/master/engine/battle/core.asm) again:

```diff
 WinTrainerBattle:
 	...
+	ld hl, BattleText_PluralEnemyWereDefeated
+	call IsPluralTrainer
+	jr z, .got_defeat_phrase
 	ld hl, BattleText_EnemyWasDefeated
+.got_defeat_phrase:
 	call StdBattleTextBox
```


## 5. Use "&lt;ENEMY&gt; are about to use…"

Edit [engine/battle/core.asm](../blob/master/engine/battle/core.asm) again:

```diff
 OfferSwitch:
 	...
+	ld hl, BattleText_PluralEnemyAreAboutToUseWillPlayerChangeMon
+	call IsPluralTrainer
+	jr z, .got_switch_phrase
	ld hl, BattleText_EnemyIsAboutToUseWillPlayerChangeMon
+.got_switch_phrase:
 	call StdBattleTextBox
 	...
```

That's all!

![Screenshot](screenshots/plural-twins.png)
