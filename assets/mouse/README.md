# Minimum Viable Mouse (MVM) — v0.1

The official mascot expression library for DIY from Zero.

24 mice, 23 numbered categories. Make it easy, funny & useful.

## Design rules

- Four lines, with a round, compact, approximately square silhouette.
- Line 1: ears; normally fixed.
- Lines 2 and 3: expression modules. Eyes and mouth may occupy separate lines or share line 2; in the latter case retain empty parentheses on line 3.
- Line 4: paws and belly, NOT the mouth. Usually fixed, with occasional intentional pose changes.
- Keep the face centered and the side parentheses aligned. Adjust padding for actual rendered glyph widths, not merely character counts.
- Preserve approved variants, including the slight asymmetry of Smug and the special belly of Wealthy.
- External symbols such as zZ, #, ?, and $0 do not alter the body.
- Use fenced plain-text code blocks for display. Proportional fonts and Unicode fallback fonts can distort the mice; inspect actual rendering before changing approved spacing.
- Unicode is permitted; this is character art, not strictly ASCII.

## Expression library

### 01 — Normal / 标准鼠
```text
  (o   o)
 (  • •  )
 (   ^   )
  \ --- /
```

### 02 — Happy / 快乐鼠
```text
  (o   o)
 (  •▿•  )
 (       )
  \ --- /
```

### 03 — Relaxed / 惬意鼠
```text
  (o   o)
 (  -ᴗ-  )
 (       )
  \ --- /
```

### 04 — Judging / 审视鼠
```text
  (o   o)
 (  ㅎㅎ  )
 (   ^   )
  \ --- /
```

### 05 — Disgusted / 嫌弃鼠
```text
  (o   o)
 (  ¬ ¬  )
 (   ^   )
  \ --- /
```

### 06 — Smug / 得意鼠
```text
  (o   o)
 (  乛◡乛 )
 (       )
  \ --- /
```

### 07 — Sneaky / 窃喜鼠
```text
  (o   o)
 (  ¬ᴗ¬  )
 (       )
  \ --- /
```

### 08 — Crying / 委屈鼠
```text
  (o   o)
 (  ╥ ╥  )
 (   ω   )
  \ --- /
```

### 09 — Shocked / 震惊鼠
```text
  (o   o)
 (  O O  )
 (   o   )
  \ --- /
```

### 10 — Speechless / 失语鼠
```text
  (o   o)
 (  °⌓°  )
 (       )
  \ --- /
```

### 11 — Alarmed / 惊恐鼠
```text
  (o   o)
 (  ⊙ ⊙  )
 (   o   )
  \ --- /
```

### 12 — Frozen / 宕机鼠
```text
  (o   o)
 (  ⊙_⊙  )
 (       )
  \ --- /
```

### 13A — Sleepy / 困困鼠
```text
  (o   o)
 (  = =  ) zZ
 (   ω   )
  \ --- /
```

### 13B — Exhausted / 极困鼠
```text
  (o   o)
 (  ≡ ≡  ) zZ
 (   ω   )
  \ --- /
```

### 14 — Angry / 生气鼠
```text
  (o   o)
 (  > <  ) #
 (   ^   )
  \ --- /
```

### 15 — Guilty / 心虚鼠
```text
  (o   o)
 (  - -  ) ...
 (   3   )
  \ --- /
```

### 16 — Confused / 困惑鼠
```text
  (o   o)
 (  • •  ) ??
 (   ~   )
  \ --- /
```

### 17 — Pondering / 托腮鼠
```text
  (o   o)
 (  • •  )
 (   ^ / )
  \ --- /
```

### 18 — Wealthy / 富贵鼠
```text
  (o   o)
 (  $ $  )
 (   ^   )
  \ \_/ /
```

### 19 — Broke / 破产鼠
```text
  (o   o)
 (  ╥ ╥  )
 (   ^   )
  \ --- / $0
```

### 20 — Overworked / 打工鼠
```text
  (o   o)
 (  = =  )
 (   ^   )
  \ --- /
```

### 21 — Payday / 奖金鼠
```text
  (o   o)
 (  $▿$  )
 (       )
  \ --- /
```

### 22 — Client / 甲方鼠
```text
  (o   o)
 (  ㅎㅎ  )
 (   ω   )
  \ --- /
```

### 23 — Financially Free / 富贵闲鼠
```text
  (o   o)
 (  -ω-  )
 (       )
  \ --- / ♪
```

## Engineering lessons from the mouse factory

The original mouse was interpreted by its designer as a face and by its user as a complete lounging mouse. The supposed mouth was actually the belly. Several rounds of accidental abdominal surgery followed.

Unicode glyph widths and font fallback subsequently caused facial asymmetry and the infamous elongated mouse (鼠条). Some asymmetry was retained as an expressive feature, rather than a defect.

Before modifying a component, make sure you know what it is.

The library is approved in the original chat presentation; GitHub rendering has not yet been visually checked. Expand it only when a new emotional state is actually needed.

Research expenditure: 0 CAD. Mechanical mouse hardware: not yet manufactured.
