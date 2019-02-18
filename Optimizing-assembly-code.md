Sometimes the simplest way to write something in assembly code isn't the best. There are optimization techniques to make code smaller and/or faster.

Most of these tricks come from either [Jeff's GB Assembly Code Tips v1.0](http://www.devrs.com/gb/files/asmtips.txt), or [WikiTI's Z80 Optimization page](http://wikiti.brandonw.net/index.php?title=Z80_Optimization). (Note that Z80 assembly is *not* the same as GBZ80; it has more registers and some different instructions.)


## Contents

- [Registers](#registers)
  - [Set `a` to zero](#set-a-to-zero)
  - [Set `a` to some constant minus `a`](#set-a-to-some-constant-minus-a)
  - [Add `a` to a 16-bit register](#add-a-to-a-16-bit-register)
  - [Loading from an offset to `hl`](#loading-from-an-offset-to-hl)
  - [Exchanging two 16-bit registers](#exchanging-two-16-bit-registers)
- [Branching](#branching)
  - [Compare `a` to zero](#compare-a-to-zero)
  - [Compare `a` to 1](#compare-a-to-1)
  - [Compare `a` to 255](#compare-a-to-255)
  - [Chaining comparisons](#chaining-comparisons)
- [Functions](#functions)
  - [Tail call optimization](#tail-call-optimization)
  - [Calling `hl`](#calling-hl)
  - [Inlining](#inlining)


## Registers


### Set `a` to zero

Don't do:

```asm
	ld a, 0 ; 2 bytes, 2 cycles, no changes to flags
```

But do:

```asm
	xor a ; 1 byte, 1 cycle, sets flags C to 0 and Z to 1
```

or do:

```asm
	sub a ; 1 byte, 1 cycle, sets flags C to 0 and Z to 1
```

Don't use the optimized versions if you need to preserve flags. As such, `ld a, 0` must be left intact in the code below:

```asm
	ld a, [wIsTrainerBattle]
	and a ; NZ if in trainer battle
	ld a, 0
	jr nz, .trainer
```


### Set `a` to some constant minus `a`

Don't do:

```asm
	; 4 bytes, 4 cycles
	ld b, a
	ld a, CONST
	sub b
```

But do:

```asm
	; 3 bytes, 3 cycles
	cpl
	add CONST + 1
```


### Add `a` to a 16-bit register

(The example uses `hl`, but `bc` or `de` would also work.)

Don't do:

```asm
	; 6 bytes, 6 cycles
	add l
	ld l, a
	ld a, 0
	adc h
	ld h, a
```

and don't do:

```asm
	; 6 bytes, 6 cycles
	add l
	ld l, a
	ld a, h
	adc 0
	ld h, a
```

But do:

```asm
	; 5 bytes, 5 cycles
	add l
	ld l, a
	jr nc, .no_carry
	inc h

.no_carry:
```

or better (doesn't require a label):

```asm
	; 5 bytes, 5 cycles
	add l ; = a + l
	ld l, a ; cache a + l
	adc h ; = a + l + carry + h
	sub l ; = carry + h
	ld h, a
```


### Loading from an offset to `hl`

Don't do:

```asm
	; 8 bytes, 10 cycles
	ld a, [offset]
	ld l, a
	ld a, [offset+1]
	ld h, a
```

But do:

```asm
	; 6 bytes, 8 cycles
	ld hl, offset
	ld a, [hli]
	ld h, [hl]
	ld l, a
```


### Exchanging two 16-bit registers

(The example uses `hl` and `de`, but any pair of `bc`, `de`, or `hl` would also work.)

If you care about speed:

```asm
	; 6 bytes, 6 cycles
	ld a, d
	ld d, h
	ld h, a
	ld a, e
	ld e, l
	ld l, a
```

If you care about size:

```asm
	; 4 bytes, 9 cycles
	push de
	ld d, h
	ld e, l
	pop hl
```


## Branching

### Compare `a` to zero

Don't do:

```asm
	cp 0 ; 2 bytes, 2 cycles
```

But do:

```asm
	or a ; 1 byte, 1 cycle
```

or do:

```asm
	and a ; 1 byte, 1 cycle
```


### Compare `a` to 1

```asm
	cp 1 ; 2 bytes, 2 cycles
```

If you don't care about the value in `a`:


```asm
	dec a ; 1 byte, 1 cycle, decrements a
```

Note that you can still do `inc a` afterwards, which is 1 cycle faster if the jump is taken. Compare:

```asm
	cp 1
	jr z, .equals1
```

with:

```asm
	dec a
	jr z, .equals1
	inc a
```


### Compare `a` to 255

(255, or $FF in hexadecimal, is the same as −1 due to [two's complement](https://en.wikipedia.org/wiki/Two%27s_complement).)

```asm
	cp $ff ; 2 bytes, 2 cycles
```

If you don't care about the value in `a`:

```asm
	dec a ; 1 byte, 1 cycle, decrements a
```

Note that you can still do `inc a` afterwards, which is 1 cycle faster if the jump is taken. Compare:

```asm
	cp $ff
	jr z, .equals255
```

with:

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
	; 4 bytes, 10 cycles
	call Function
	ret
```

But do:

```asm
	; 3 bytes, 4 cycles
	jp Function
```


### Calling `hl`

```asm
	; 5 bytes, 8 cycles
	ld de, .return
	push de
	jp hl

.return
	...
```

But do:

```asm
	; 4 bytes, 7 cycles
	call _hl_
; return
	...
```

`_hl_` is a routine already defined in [home.asm](../blob/master/home.asm):

```asm
_hl_::
	jp hl
```


### Inlining

Don't do:

```asm
	; 4 additional bytes, 10 additional cycles
	call GetOffset
	...

GetOffset:
	(some code)
	ret
```

if `GetOffset` is only called a handful of times. Instead, do:

```asm
; GetOffset
	(some code)
```

You can set `(some code)` apart with blank lines and put a comment on top to make its self-contained nature clear without the extra `call` and `ret`.
