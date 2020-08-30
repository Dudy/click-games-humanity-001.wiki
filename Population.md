On the "population" tab you can find all the informations and actions to handle your current population.

Every human goes through three phases of life: kid, adult, senior. After birth, kids learn a lot, but they need care. Kids cannot reproduce or work. After some time, they turn into adults. Only adults can reproduce. They work and do research full force. They can care for children. After a long life, they turn into seniors that cannot reproduce anymore and only work 30% and do research 50%. They can still care for children.

You start out with 100 people that just turned into adults. The initial reproduction rate is 6, that means every adult will have 6 children in his lifetime.

When an adult reproduces, you'll get a newborn kid. A random adult or senior is assigned to the child to take care.

Calculation values at game start
- kids lifetime: 100 ticks
- adult lifetime: 1000 ticks
- senior lifetime: 200 ticks
- reproduction rate: 6

# Calculation formulas at each tick:

Numbers in [brackets] show situation at game start.

## birth
probability of birth = reproduction rate / adult lifetime [0.006 = 6 / 1000]

number of newborns = number of adults * probability of birth [0.6 = 100 * 0.006]

## example (at game start)
- tick (n)
  - kids: 0 (0 since tick n = next in 2 ticks)
  - adults: 100
    - working: 100
    - caretaking: 0
  - seniors: 0 (next in 1000 ticks)
    - working: 0
    - caretaking: 0
- tick (n+1)
  - kids: 0 (0.6 since tick n = next in 1 tick)
  - adults: 100
    - working: 100
    - caretaking: 0
  - seniors: 0 (next in 999 ticks)
    - working: 0
    - caretaking: 0
- tick (n+2)
  - kids: 1 (1.2 since tick n = next in 2 ticks)
    - adult in 100 ticks
  - adults: 100
    - working: 99
    - caretaking: 1
  - seniors: 0 (next in 998 ticks)
    - working: 0
    - caretaking: 0
- tick (n+3)
  - kids: 1 (1.8 since tick n = next in 1 tick)
    - adult in 99 ticks
  - adults: 100
    - working: 99
    - caretaking: 1
  - seniors: 0 (next in 997 ticks)
    - working: 0
    - caretaking: 0
- tick (n+4)
  - kids: 2 (2.4 since tick n = next in 1 tick)
    - adult in [98,100] ticks
  - adults: 100
    - working: 98
    - caretaking: 2
  - seniors: 0 (next in 996 ticks)
    - working: 0
    - caretaking: 0
- tick (n+5)
  - kids: 3 (3 since tick n = next in 2 ticks)
    - adult in [97,99,100] ticks
  - adults: 100
    - working: 97
    - caretaking: 3
  - seniors: 0 (next in 995 ticks)
    - working: 0
    - caretaking: 0


