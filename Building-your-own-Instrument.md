It is very easy to build your own instrument. 

## The Simple Case

If you want to use your new class just in your AudioTools, just create a new class that provides the following methods:

- noteOn
- noteOff
- tick

The tick() can be created from a [Generator](https://pschatzmann.github.io/Arduino-STK/html/classstk_1_1Generator.html) combined with some [Effects](https://pschatzmann.github.io/Arduino-STK/html/classstk_1_1Effect.html) and/or [Filters](https://pschatzmann.github.io/Arduino-STK/html/classstk_1_1Filter.html). 