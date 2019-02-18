Most tricks come from either [Jeff's GB Assembly Code Tips v1.0](http://www.devrs.com/gb/files/asmtips.txt), or [the page on Z80 Optimization on WikiTI](http://wikiti.brandonw.net/index.php?title=Z80_Optimization)

## Registers

### Set A to zero
Don't do:
```asm
	ld a, 0 ; 2 bytes, 2 cycles, no changes to flags
```
But do:
```asm
	xor a ; 1 byte, 1 cycle, sets flags C to 0 and Z to 1
```
or
```asm
	sub a ; 1 byte, 1 cycle, sets flags C to 0 and Z to 1
```

Be careful that the optimized versions alter flags. As such, `ld a, 0` must be left intact in the code below:
```asm
	ld a, [wIsTrainerBattle]
	and a ; NZ if in trainer battle
	ld a, 0
	jr nz, .trainer
```

### Set A to some constant subtracted by A
Don't do:
```asm
	ld b, a ; 4 bytes, 4 cycles
	ld a, CONST
	sub b
```
But do:
```asm
	cpl ; 3 bytes, 3 cycles
	add CONST+1
```

### Add A to a 16-bit register
(`hl` taken as an example, but any 16-bit register would work as well)

Don't do:
```asm
	add l ; 6 bytes, 6 cycles
	ld l, a
	ld a, 0
	adc h
	ld h,a
```
or
```asm
	add l ; 6 bytes, 6 cycles
	ld l, a
	ld a, h
	adc 0
	ld h, a
```
But do:
```asm
	add l ; 5 bytes, 5 cycles
	ld l, a
	jr nc, .NoCarry
	inc h

.NoCarry:
```
or better (doesn't require a label):
```asm
	add l ; 5 bytes, 5 cycles
	ld l, a ; = a + l
	adc a, h ; = a + l + carry + h
	sub l ; = carry + h
	ld h, a
```

### Loading from an offset to HL
Don't do:
```asm
	ld a, [offset] ; 8 bytes, 10 cycles
	ld l, a
	ld a, [offset+1]
	ld h, a
```
But do:
```asm
	ld hl, offset ; 6 bytes, 8 cycles
	ld a, [hli]
	ld h, [hl]
	ld l, a
```

### Exchanging two 16-bit registers
(`hl` and `de` taken as examples, but any 16-bit registers are fine)

If you care about speed:
```asm
	ld a, d ; 6 bytes, 6 cycles
	ld d, h
	ld h, a
	ld a, e
	ld e, l
	ld l, a
```
If you care about size:
```asm
	push de ; 4 bytes, 9 cycles
	ld d, h
	ld e, l
	pop hl
```

## Branching

### Compare A to zero
Don't do:
```asm
	cp 0 ; 2 bytes, 2 cycles
```
But do:
```asm
	or a ; 1 byte, 1 cycle
```
or
```asm
	and a ; 1 byte, 1 cycle
```

### Compare A to 1
```asm
	cp 1 ; 2 bytes, 2 cycles
```
If you don't care about the value in `a`:
```asm
	dec a ; 1 byte, 1 cycle, decrements a
```

Note that you can still do `inc a` afterwards, which is 1 cycle faster if the jump is taken; compare:
```asm
	cp 1
	jr z, .equals1
```
```asm
	dec a
	jr z, .equals1
	inc a
```

### Compare A to $FF
```asm
	cp $FF ; 2 bytes, 2 cycles
```
If you don't care about the value in `a`:
```asm
	dec a ; 1 byte, 1 cycle, decrements a
```

Note that you can still do `inc a` afterwards, which is 1 cycle faster if the jump is taken; compare:
```asm
	cp $FF
	jr z, .equals255
```
```asm
	inc a
	jr z, .equals255
	dec a
```

### Chaining comparisons
Don't do:
```asm
	cp 1
	jr z, .equals1
	cp 2
	jr z, .equals2
	cp 3
	jr z, .equals3
	; ...
```
But do:
```asm
	dec a
	jr z, .equals1
	dec a
	jr z, .equals2
	dec a
	jr z, .equals3
	; ...
```


## Functions

### Tail call optimization
Don't do:
```asm
	call Function ; 4 bytes, 10 cycles
	ret
```
But do:
```asm
	jp Function ; 3 bytes, 4 cycles
```

### Calling HL
```asm
	ld de, .return ; 5 bytes, 8 cycles
	push de
	jp hl
.return
	...
```
But do:
```asm
	call DoJump ; 4 bytes, 7 cycles
	...

DoJump: ; TODO: such a function already exists in the code; but where is it?
	jp hl
```

### Inlining
Don't do:
```asm
	call GetOffset ; 4 additional bytes, 10 additional cycles
	...

GetOffset:
	add hl, bc
	ld a, [hli]
	ld h, [hl]
	ld l, a
```
if `GetOffset` is only called a handful of times. Instead, do:
```asm
	add hl, bc
	ld a, [hli]
	ld h, [hl]
	ld l, a
```