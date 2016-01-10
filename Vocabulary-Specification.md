# play

**play** -> object

#### Definition

Sets up and starts the game, providing any defaults that are not specified. All functions, unless otherwise stated, take 'play' or another function that acts on 'play' as a parameter. As such, it should typically be at the end of the expression.

#### Examples

[`play`](http://www.graffiticode.com/item?id=27961)

---

# grid

**grid** number object -> object

#### Definition

Takes an integer and the 'play' object and sets the game's number of tile spaces. The size of the tile spaces will be altered to fit the dimensions of the board. If not specified, this defaults to 4, as the original game.

#### Examples

[`grid 8 play`](http://www.graffiticode.com/item?id=27962)

`grid -8 play`
> ERROR _Argument must be a positive number._

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

#### Tests

- [x] Test range of numbers
- [x] grid 0
- [x] grid 100
- [x] grid 8
- [x] grid -8

---

# size

**size** number object -> object

#### Definition

Takes an integer and the 'play' object and sets the game's dimensions in pixels. The size of the tile spaces will be altered to fit the dimensions of the board. If not specified, this defaults to 500 pixels, as the original game.

#### Examples

[`size 250 play`](http://www.graffiticode.com/item?id=27966)

[`size 750 play`](http://www.graffiticode.com/item?id=27967)

`size -250 play`
> ERROR _Argument must be a positive number._

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

#### Tests

- [ ] Test range of numbers
- [x] size 0
- [ ] size 250
- [x] size 750
- [x] size -500

---

# spacing

**spacing** number object -> object

#### Definition

Takes an integer and the 'play' object and sets the game's spacing between tiles. As with the previous functions, this alters the tile sizes to fit. If not specified, this defaults to 15 pixels, as the original game.

#### Examples

[`spacing 5 play`](http://www.graffiticode.com/item?id=27968)

[`spacing 20 play`](http://www.graffiticode.com/item?id=27969)

`spacing -15 play`
> ERROR _Argument must be a positive number._

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

#### Tests

- [x] Test range of numbers
- [x] spacing 0
- [x] spacing 20
- [x] spacing 100
- [x] spacing -15

---

# goal

**goal** number object -> object

#### Definition

Takes an integer and the 'play' object and sets the game's goal value. This determines when the victory screen is displayed, and the interpolation of the color range (discussed later). If not specified, this defaults to 2048, as the original game.

#### Examples

[`goal 8 play`](http://www.graffiticode.com/item?id=27972)

`goal -8 play`
> ERROR _Argument must be a positive number._

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

#### Tests

- [x] Test range of numbers
- [x] goal 0
- [x] goal 4096
- [x] goal 8
- [x] goal -8

---

# seed

**seed** list[number] | number object -> object

#### Definition

Takes an integer or array thereof and the 'play' object and sets the game's seed value or values. This determines what tiles are randomly added whenever a tile move is made or the game is started. Each value in the array is given an equal probability; to adjust this, the same number can be added multiple times. As with goal, the minimum seed influences the color interpolation of the tiles. If not specified, this defaults to a 90% chance of a 2 and a 10% chance of a 4, as the original game.

#### Examples

[`seed 4 play`](http://www.graffiticode.com/item?id=27973)

#### Errors

1. _Argument Data invalid._
2. _All given values must be numbers._
3. _Please provide a number or array of numbers._

#### Tests

- [ ] Test range of numbers
- [ ] seed 0
- [x] seed 4
- [x] seed -4
- [x] seed 1024
- [x] seed 'er'
- [x] seed [2, 8]
- [x] seed [2, 2, 4]
- [x] seed [2, 2, 'er', 4]

---