```ttrpgsk-counters
layout: horizontal
WS BASE: 30
BS BASE: 30
S BASE: 30
T BASE: 30
I BASE: 30
```
```ttrpgsk-counters
layout: horizontal
WS ADV: 0
BS ADV: 0
S ADV: 0
T ADV: 0
I ADV: 0
```
```ttrpgsk-counters
layout: horizontal
WS: 30
BS: 30
S: 30
T: 30
I: 30
```
---
```ttrpgsk-counters
layout: horizontal
AGI Base: 30
Dex Base: 30
Int Base: 30
WP Base: 30
FEL Base: 30
```
```ttrpgsk-counters
layout: horizontal
AGI ADV: 0
Dex ADV: 0
Int ADV: 0
WP ADV: 0
FEL ADV: 0
```
```ttrpgsk-counters
layout: horizontal
AGI: 30
Dex: 30
Int: 30
WP: 30
FEL: 30
```
___
```ttrpgsk-counters
label: XP             # optional
Current: 0
Spent: 0
Total: 0            # value/maximum
```
___
```ttrpgsk-counters
hp:
  label: Wounds
  type: bar
  value: 12/12            # value/maximum: a bar needs a max
  colors: { 50%: yellow, 25%: red }   # at or below 50%: yellow, at or below 25%: red
  reset: { on: long, to: max }
```
___
```ttrpgsk-counters

Big Points:
  label: Big Points
  layout: vertical
  items:
    Fate: 0/1
    Resilience: 0/1
Small Points:
  label: Small Points
  layout: vertical
  items:
    Fortune: 0
    Resolve: 0
    stress: { type: track, max: 20, value: 0 }
```
___
