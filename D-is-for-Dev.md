# Or ... Things to make and do with ZXpand

Because BASIC doesn't support IN and OUT instructions you will need a bit of POKEing but nothing an adult human can't handle.

### Disco
The LEDs on the Zxpands are controllable from software. With a simple OUT instruction you can turn them on and off again.

```
    ld   a,$b7                    ; green led off
    ld   bc,$e007
    out (c),a

    ld   a,$b9                    ; red led off
    ld   bc,$e007
    out (c),a

    ld   a,$b6                    ; green led on
    ld   bc,$e007
    out (c),a

    ld   a,$b8                    ; red led on
    ld   bc,$e007
    out (c),a
```

Here's some BASIC to try:

```
  10 REM ........
  30 POKE 16514,62
  30 POKE 16516,1
  40 POKE 16517,7
  50 POKE 16518,224
  60 POKE 16519,237
  70 POKE 16520,121
  80 POKE 16521,201
 100 POKE 16515,182
 110 RAND USR 16514
 120 POKE 16515,183
 130 RAND USR 16514
 140 POKE 16515,184
 150 RAND USR 16514
 160 POKE 16515,185
 170 RAND USR 16514
 180 GOTO 100
```
