# game

**game** -> object

#### Definition

Sets up and starts the game, providing any defaults that are not specified. All functions, unless otherwise stated, take 'game' or another function that acts on 'game' as a parameter. As such, it should typically be at the end of the expression.

#### Examples

[`game`](http://www.graffiticode.com/item?id=50653)

---

# grid

**grid** number object -> object

#### Definition

Takes an integer and the 'game' object and sets the game's number of tile spaces. The size of the tile spaces will be altered to fit the dimensions of the board. If not specified, this defaults to 4, as the original game.

#### Examples

[`grid 8 game`](http://www.graffiticode.com/item?id=50756)

`grid -8 game`
> ERROR _Argument must be a positive number._

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

#### Tests

- [x] Test range of numbers
- [x] grid 0: ERROR
- [x] [`grid 20`](http://www.graffiticode.com/item?id=48457)
- [x] [`grid 8`](http://www.graffiticode.com/item?id=27962)
- [x] grid -8: ERROR

---

# size

**size** number object -> object

#### Definition

Takes an integer and the 'game' object and sets the game's dimensions in pixels. The size of the tile spaces will be altered to fit the dimensions of the board. If not specified, this defaults to 500 pixels, as the original game.

#### Examples

[`size 250 game`](http://www.graffiticode.com/item?id=50774)

[`size 750 game`](http://www.graffiticode.com/item?id=50784)

`size -250 game`
> ERROR _Argument must be a positive number._

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

#### Tests

- [x] Test range of numbers
- [x] size 0: ERROR
- [x] [`size 250`](http://www.graffiticode.com/item?id=27966)
- [x] [`size 750`](http://www.graffiticode.com/item?id=27967)
- [x] size -500: ERROR

---

# spacing

**spacing** number object -> object

#### Definition

Takes an integer and the 'game' object and sets the game's spacing between tiles. As with the previous functions, this alters the tile sizes to fit. If not specified, this defaults to 15 pixels, as the original game.

#### Examples

[`spacing 5 game`](http://www.graffiticode.com/item?id=50809)

[`spacing 20 game`](http://www.graffiticode.com/item?id=50827)

`spacing -15 game`
> ERROR _Argument must be a positive number._

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

#### Tests

- [x] Test range of numbers
- [x] spacing 0: ERROR
- [x] [`spacing 20`](http://www.graffiticode.com/item?id=27969)
- [x] [`spacing 50`](http://www.graffiticode.com/item?id=48535)
- [x] spacing -15: ERROR

---

# goal

**goal** number object -> object

#### Definition

Takes an integer and the 'game' object and sets the game's goal value. This determines when the victory screen is displayed, and the interpolation of the color range (discussed later). If not specified, this defaults to 2048, as the original game.

#### Examples

[`goal 8 game`](http://www.graffiticode.com/item?id=50870)

`goal -8 game`
> ERROR _Argument must be a positive number._

#### Errors

1. _Argument Data invalid._
2. _Argument must be a positive number._

#### Tests

- [x] Test range of numbers
- [x] goal 0: ERROR
- [x] [`goal 4096`](http://www.graffiticode.com/item?id=48539)
- [x] [`goal 8`](http://www.graffiticode.com/item?id=27972)
- [x] goal -8: ERROR

---

# seed

**seed** list[number] | number object -> object

#### Definition

Takes an integer or array thereof and the 'game' object and sets the game's seed value or values. This determines what tiles are randomly added whenever a tile move is made or the game is started. Each value in the array is given an equal probability; to adjust this, the same number can be added multiple times. As with goal, the minimum seed influences the color interpolation of the tiles. If not specified, this defaults to a 90% chance of a 2 and a 10% chance of a 4, as the original game.

#### Examples

[`seed 4 game`](http://www.graffiticode.com/item?id=50953)

#### Errors

1. _Argument Data invalid._
2. _All given values must be numbers._
3. _Please provide a number or array of numbers._

#### Tests

- [x] Test range of numbers
- [x] seed 0: ERROR
- [x] [`seed 4`](http://www.graffiticode.com/item?id=27973)
- [x] seed -4: ERROR
- [x] [`seed 1024`](http://www.graffiticode.com/item?id=27978)
- [x] seed 'er': ERROR
- [x] [`seed [2, 8]`](http://www.graffiticode.com/item?id=27979)
- [x] [`seed [2, 2, 4]`](http://www.graffiticode.com/item?id=27980)
- [x] seed [2, 2, 'er', 4]: ERROR

---

# mode

**mode** string object -> object

#### Definition

Takes in a string specifying the mode parameters and the 'game' object and sets the mode for tile combination.

#### Mode Options
* add: The default, which adds tiles of the same value together.
* mult: Multiplies tiles of the same value together.
* div: Divides tiles that are divisible together, always using the lower of the two as the denominator.
* any: Removes the check for same value and divisibility, allowing any two tiles to merge via the other specified rules.
* button: Adds a button that allows toggling between add, mult, and div within game. This can be combined with 'any'.
* fibb: Adds numbers together based on the fibonacci sequence, and overrides other mode options. This also sets the seed to 1, though this can be manually changed.
* threes: Adds numbers based on the rules for Threes (1s and 2s add together, 3s and multiples thereof add together), and overrides other mode options. This also sets the seed to [1, 2, 3], but this can be manually changed.

#### Examples

[`mode "mult" game`](http://www.graffiticode.com/item?id=51159)

[`mode "button" game`](http://www.graffiticode.com/item?id=51209)

#### Errors

1. _Argument Data invalid._

---

# tilecolor

**tilecolor** list[object] | list[string] object -> object

#### Definition

Takes in an array of hex or rgb colors and the 'game' object and sets the colors the tiles will interpolate between. The first number will be the color of the minimum seed value tile, while the second will be the color of the goal tile.

#### Examples

[`tilecolor ['#e4daee', '#c22eed'] game`](http://www.graffiticode.com/item?id=27984)

#### Errors

1. _Argument Data invalid._
2. _Please provide a valid array of colors._
3. _Index %i is not a valid hex string or rgb color._

#### Tests

- [x] [`fill with correct rgb colors`](http://www.graffiticode.com/item?id=27068)
- [x] [`fill with correct hex colors`](http://www.graffiticode.com/item?id=27984)
- [x] fill with one hex color and one invalid string: ERROR
- [x] fill with one rgb color and one invalid string: ERROR
- [x] [`fill with one rgb color and one hex color`](http://www.graffiticode.com/item?id=48549)

---

# rgb

**rgb** number number number -> object

#### Definition

Takes in three positive numbers below 255, and outputs a color to be used by the tilecolor function. This does not require a specified object, and is typically passed in as a parameter to the aforementioned function.

#### Examples

`rgb 255 0 0`
> `{ "r": 255, "g": 0, "b": 0 }`

#### Errors

1. _Argument must be between 0 and 255._

#### Tests

- [x] Test range of colors
- [x] [`rgb 0 0 0`](http://www.graffiticode.com/item?id=48562)
- [x] [`rgb 255 0 0`](http://www.graffiticode.com/item?id=48560)
- [x] [`rgb 0 255 0`](http://www.graffiticode.com/item?id=48565)
- [x] [`rgb 0 0 255`](http://www.graffiticode.com/item?id=48568)
- [x] rgb 300 0 0: ERROR
- [x] rgb 0 300 0: ERROR
- [x] rgb 0 0 300: ERROR
- [x] rgb -100 0 0: ERROR
- [x] rgb 0 -100 0: ERROR
- [x] rgb 0 0 -100: ERROR

---

# title

**title** string object -> object

#### Definition

Takes in a string specifying the title text and the 'game' object and displays the title.

#### Examples

[`title "2048" game`](http://www.graffiticode.com/item?id=50656)

#### Errors

1. _Argument Data invalid._

---

# description

**description** string object -> object

#### Definition

Takes in a string specifying the description text and the 'game' object and displays the description.

#### Examples

[`description "Join the numbers and get to the 2048 tile!" game`](http://www.graffiticode.com/item?id=50658)

#### Errors

1. _Argument Data invalid._

---

# score

**score** object -> object

#### Definition

Takes in the 'game' object and displays the score.

#### Examples

[`score game`](http://www.graffiticode.com/item?id=50697)

#### Errors

1. _Argument Data invalid._

---

# button

**button** object -> object

#### Definition

Takes in the 'game' object and displays the 'New Game' button.

#### Examples

[`button game`](http://www.graffiticode.com/item?id=50730)

#### Errors

1. _Argument Data invalid._

---

# style

**style** record object -> object

#### Definition

Takes in a record of style parameters and the 'game' object and changes the display style of the game accordingly. This modifies aesthetics such as rounding, color, and font parameters, and determines whether particular aspects of the game will be displayed, such as score or title.

#### Categories
* title: determines whether the title displays and modifies its font options.
* description: determines whether the description displays and modifies its font options.
* score: determines whether the score displays and modifies its font options and box color.
* button: modifies the font options and box colors of the button or buttons.
* grid: modifies the tile font options and grid box colors.
* message: modifies the win and loss messages (the buttons still use button styling by default).

#### Parameters
* font-size, font-color, font-family, font-weight, font-style, text-decoration: As the CSS style options of the same name.
* label: sets the text for the given category, for title and description.
* rounding: determines the rounding for boxes in the given category.
* background: determines the back color for boxes in the given category.
* foreground: determines the color of the grid boxes in the grid category.
* label-color: determines the color of the upper label in the score category.
* color-selected: determines the color of the currently selected radio button in the button category.

#### Examples

[`style {description: {font-style: 'italic', label: "Join the numbers and get to the 2048 tile!"}} game`](http://www.graffiticode.com/item?id=51398)

[`style {title: {font-weight: 'normal', font-size: 90, label: "2048"}} game`](http://www.graffiticode.com/item?id=51763)

[`style {score: {text-decoration: 'underline', label-color: 'red'}} game`](http://www.graffiticode.com/item?id=51977)

[`style {button: {font-family: 'Times New Roman', background: '#004400', rounding: 10}} game`](http://www.graffiticode.com/item?id=52075)

[`style {grid: {foreground: 'rgba(200, 200, 200, 0.5)'}} game`](http://www.graffiticode.com/item?id=52067)

[`style {grid: {foreground: 'rgba(200, 200, 200, 0.5)', background: '#222222'}, score: {background: '#004400'}} game`](http://www.graffiticode.com/item?id=52072)

[`goal 32 style {message: {background: 'rgba(255, 200, 200, 0.5)', font-family: 'Times New Roman', font-size: 120}, button: {font-family: 'Tahoma', font-size: 40}} game`](http://www.graffiticode.com/item?id=53490)

#### Errors

1. _Argument Data invalid._

---