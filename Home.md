# Containers

Containers are a way to organize or structure data. They contain a list of values, organized either as is, or by key. Here is a cheat sheet of all containers and their respective declaration characters:

* ### [Object](https://github.com/lebbex/LXON/wiki/Object): `{}`

* ### [Array](https://github.com/lebbex/LXON/wiki/Array): `[]`

* ### [Map](https://github.com/lebbex/LXON/wiki/Map): `()`

* ### [Doodad](https://github.com/lebbex/LXON/wiki/Doodad): _`self-declared`_

# Values

[View all values and their syntax](https://github.com/lebbex/LXON/wiki/Values)

## Static Values

Static value are values that don't actually take in data. All they do is define a certain set value based off the value type definition symbol. Here is a cheat sheet list of all static values and their respective characters:

* #### [True](https://github.com/lebbex/LXON/wiki/Values#4-boolean--or-): `$`

* #### [False](https://github.com/lebbex/LXON/wiki/Values#4-boolean--or-): `!`

* #### [Null](https://github.com/lebbex/LXON/wiki/Values#6-special-value-_-or-): `~`

* #### [Undefined](https://github.com/lebbex/LXON/wiki/Values#6-special-value-_-or-): `_`

* #### [NaN](https://github.com/lebbex/LXON/wiki/Values#static-numbers): `-` __or__ `+` __*with nothing after__

* #### [Pos. Infinity](https://github.com/lebbex/LXON/wiki/Values#static-numbers): `%` __or__ `+%`

* #### [Neg. Infinity](https://github.com/lebbex/LXON/wiki/Values#static-numbers): `-%`

## Dynamic Values

Dynamic values are values that take in data. They use a value type declaration symbol at the start, or are self defined in certain cases. Here is a cheat sheet list of all dynamic values and their respective declaration characters:

* #### [Full String](https://github.com/lebbex/LXON/wiki/Values#1-full-string-): `"`
* #### [String](https://github.com/lebbex/LXON/wiki/Values#2-string--or-): `` ` ``
* #### [Char](https://github.com/lebbex/LXON/wiki/Values#3-char-): `'`
* #### [Number](https://github.com/lebbex/LXON/wiki/Values#5-number): _`self-declared`_
* #### [Date](https://github.com/lebbex/LXON/wiki/Values#7-date-): `&`
* #### [Keybind](https://github.com/lebbex/LXON/wiki/Values#8-keybind-): `@`
* #### [SRGB Color](https://github.com/lebbex/LXON/wiki/Values#9-srgb-color-): `#`
* #### [Linear Color (8bit)](https://github.com/lebbex/LXON/wiki/Values#8-bit-): `=`
* #### [Linear Color (16bit)](https://github.com/lebbex/LXON/wiki/Values#16-bit-): `/`
* #### [Enum](https://github.com/lebbex/LXON/wiki/Values#11-enum-): `*`
* #### [Binary](https://github.com/lebbex/LXON/wiki/Values#12-binary-): `?`