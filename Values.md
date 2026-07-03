# Definition

A value is a piece of stored data, and can be stored under 1 of 11 different types. Values use a completely different algorithm in most cases then compared to [typed keys](https://github.com/lebbex/LXON/wiki/Typed-Keys). You should usually double check before making assumptions as to how typed keys are typed as opposed to values.



## 1. [Full String](https://github.com/lebbex/LXON/wiki/Values#1-full-string-): **`"`**

When you declare a full line string, everything until the end of the line is treated as part of the string. It supports \n, \r, \t and \s, as well as \ being a general escape character serving to return the character after it as literal. Therefore, typing \G or \\\\ would return G and \ respectively.

It is generally standardized to replace the last character with a \s if it's a space, or a \t if it's a tab. Otherwise, it's easy to miss the trailing whitespace and be unclear as to whether it was intentionally done or not.

As advertised, it is unnecessary to add a double quotation mark at the end of the full line string, and it actually shows up in the parsed value, so unless that's the desired result please refrain form doing so.

```
{
name: "Bob
text: "First line with trailing quote"\nSecond line with trailing space\s
```



## 2. [String](https://github.com/lebbex/LXON/wiki/Values#2-string--or-): **`` ` ``** or **`^`**

When you declare a string, everything until the next backtick (**\`**), caret (**^**) or newline will be part of the string. It supports \n, \r, \t and \s, as well as \ being a general escape character serving to return the character after it as literal. Therefore, typing \G, \\\` or \\\\ would return G, \` and \ respectively.

```
{
name: `Joe
text: `First line with trailing quote"\nSecond line with trailing space `
```

### Chainable

You can chain strings together (used in arrays) in order to make a list of strings less verbose. Simply, instead of adding a backtick at the start and end of each string, use a caret to signal the end of a string and start of a new string immediately following the character. 

```
{
huge array:[ `I` `love` `lxon`
tiny array:[ `I^love^lxon
```



## 3. [Char](https://github.com/lebbex/LXON/wiki/Values#3-char-): **`'`**

When you declare a char (single character string), the first character after the apostrophe/single quote (**`'`**) is treated as a string or char, depending on the programming language or framework. In JavaScript, it's a simple string. 

It supports \n, \r, \t and \s, as well as \ being a general escape character serving to return the character after it as literal. Therefore, typing \G or \\\\ would return G and \ respectively.

```
{
favorite letter: 'N
```



## 4. [Boolean](https://github.com/lebbex/LXON/wiki/Values#4-boolean--or-): **`$`** or **`!`**

Booleans are self-declared and require no type definition. They're static values.

To remember which is which is simple. Dollar sign (true) is the most positive character on the keyboard, representing money and prosperity, and the exclamation point (false) is the most negative character on the keyboard, representing arguing, warnings, etc.

```
{
true: $
false: !
```



## 5. [Number](https://github.com/lebbex/LXON/wiki/Values#5-number)

Numbers are self-declared and require no type definition.

### Regular Numbers

To write a number, you just write the number as is, with a negative sign in the case of negative numbers. Decimal numbers are allowed as well.

Positive numbers must never have a plus at the beginning (reason given at the end of this section).

Numbers cannot contain anything other then the number, and they end at the first non-numerical character found, although it is recommended to terminate numbers using spaces or newlines in cases where the LXON might be manually edited later.

```
{
pos: 500
neg: -50
dec: -3.1416
```

### Decimal Numbers

If a decimal number begins with a zero (it's only decimals), you can skip writing the zero and write the number with a period before. Obviously, only one period is allowed in a number, and the second period terminates the value and returns it.

```
{
valid: .592
extra: -.5
wrong: .623.59
# This last value wouldn't parse correctly
```

### Scientific Notation

Scientific notation is also supported for numbers, and is simply written by appending **`e`** right after the number, as well as a optional sign and the exponent number.

```
{
num1: 1.3e5
num2: -2.6e-3
num3: .5e+10
```

### Static Numbers

There are three static values for numbers, each of which self-declared and requiring no type definition:
* NaN: **`-`** (dash, not an underscore)
* +Infinity: **`+`**
* -Infinity: **`~`**

```
{
not a number: -
pos infinity: +
neg infinity: ~
```



## 6. [Special Value](https://github.com/lebbex/LXON/wiki/Values#6-special-value-_-or-): **`_`** or **`%`**

Special values are self-declared and require no type definition. They're static values. There are two special values:
* Null: **`_`**
* Undefined: **`%`**

```
{
null: _
undefined: %
```



## 7. [Date](https://github.com/lebbex/LXON/wiki/Values#7-date-): **`&`**

Dates mimic variations of the ISO standard. 

If the first character after the declaration is a number, then it reads using the date parser code block. Otherwise, it tests if the first character is a T, at which point it skips to using the time parser code block.

### Year/Unix Timestamp

If the first number is over 11 digits long (12+), it assumes it's looking at a millisecond timestamp and returns the date as a Unix Timestamp.

If the first number is over 7 digits long (8+), it assumes it's looking at a seconds timestamp and returns the date as such.

Otherwise, it reads the first number as a year. However, if the year is less then 3 digits long (1 or 2), it assumes a 21st century abbreviation and adds 2000. So, in the rare case you may want to represent, for instance, the year 50, you would have to type it out as 050 otherwise it would read 50 as 2050.

If it had read the number as a year, it then moves onto looking for the week or month, and if that fails, it looks for the time instead.

```
{
# Same dates as both examples below
unix milsec: &1782864000000
unix second: &1782864000
simple year: &2026
21cent year: &26
```

### Week

If, following the year, is the character **`W`**, then it will read the number following as the week of the year. If after that number is a **`-`**, then it will read the number following that as the day of the week, starting from 1 being Monday.

It then moves onto looking for the time.

```
{
# Same date as example above and below
date: &2026-W27-3
```

### Month

If, following the year, is the character **`-`**, then it will read the number following as the month of the year, starting from 1 being December. If after that number is another **`-`**, then it reads the following number as the day of the month, where 1 is the first day of the month.

It then moves onto looking for the time.

```
{
# Same date as examples above
date: &2026-07-01
```

### Time

If the first character is a **`T`**, then it will read the number following as the hour of the day, where 0 is 12am, 1 is 1am and 16 is 4pm of the same day. 24 is 12am of the next day.

If, following this number, which can be either 1 or 2 digits long, is a **`:`**, then it will read the following number as the minutes of the hour.

If, following this number, which can also be either 1 or 2 digits long, is another **`:`**, then it will read the following number as the seconds of the minute.

If, following this number, which can also be either 1 or 2 digits long, is a **`.`**, then it will read the following number as the milliseconds of the second. It reads it as the decimals to the second, so `.5` doesn't mean 5 milliseconds, it means half a second.

```
{
date1: &2026-07-01T12:30:05
date2: &T12:30:05.025

# These all represent 1:05am and 3.5 seconds
time1: &T01:05:03.5
time2: &T1:05:03.5
time3: &T01:5:3.50
time4: &T01:05:03.500
```



## 8. [Keybind](https://github.com/lebbex/LXON/wiki/Values#8-keybind-): **`@`**

When you declare a keybind, everything until the next backtick (**\`**), caret (**^**), at (**`@`**), asterik (**`\*`**), question mark (**`?`**) or until the end of the line (until newline) will be part of the returned keybind. 

It supports \n, \r, \t and \s, as well as \ being a general escape character serving to return the character after it as literal. Therefor, typing \G, \\@, \\\` or \\\\ would return G, @, \` and \\ respectively.

```
{
jump: @spacebar` crouch: @left shift
```

### Chainable

You can chain keybinds together (used in arrays) in order to make a list of arrays less verbose. You can also chain a string directly after the keybind using the caret symbol, or a enum using the asterik.

```
{
movement:[ @up_arrow@down_arrow@left_arrow@right_arrow^string`
bind-enum:[ @keybind*enum:member
k-binary:[ @keybind?32e5 fa24
```



## 9. [SRGB Color](https://github.com/lebbex/LXON/wiki/Values#9-srgb-color-): **`#`**

When you declare a SRGB color, every subsequent hexadecimal character (0-9 or a-f) is read. The first non-hexadecimal character it finds, it ends reading and returns the SRGB color based off what it has read. 

If, for instance, all it read was #ff, then the green channel will be at 100%, while all other channels are 0% (excluding alpha which is also at 100% by default). Therefore, to store the color yellow as an example, you can simply type `#ffff` and the parser will understand how to read it fully.

SRGB color is limited to 4 bytes (1 per channel).

```
{
# Same example for all colors
color: #92c6f280
array:[ #00 #ffffff `string`
```



## 10. [Linear Color](https://github.com/lebbex/LXON/wiki/Values#10-linear-color--or-)

There are two ways of declaring a linear color. Both create the same base linear color value type, but with different precision and capability.

### [8 Bit](https://github.com/lebbex/LXON/wiki/Values#8-bit-): **`=`**

When you declare a linear color using the equals symbol (**`=`**), every subsequent hexadecimal character (0-9 or a-f) is read. The first non-hexadecimal character it finds, it ends reading and returns the linear color based off what it has read. 

If, for instance, all it read was #ff, then the green channel will be at 100%, while all other channels are 0% (excluding alpha which is also at 100% by default). Therefore, to store the color yellow as an example, you can simply type `#ffff` and the parser will understand how to read it fully.

8 bit linear color is limited to 4 bytes (1 per channel).

```
{
# Same example for all colors
color: =4a90e280
array:[ =00 =ffffff `string`
```

### [16 Bit](https://github.com/lebbex/LXON/wiki/Values#16-bit-): **`/`**

When you declare a linear color using the slash symbol (**`/`**), every subsequent number (0-9) is read. If following it is a comma, it will start reading the number for the next channel. Otherwise, it ends reading the linear color and returns what it has for now.

It repeats this until all 4 channels are read. 16 bit linear color is limited to 8 bytes (2 per channel) and stores the channel information under integers representing a fraction of 65535. Therefore, to have 100% of a channel, you need to type `65535` for that channel.

Every channel defaults at 0, except for the alpha channel which, identically to the other color types, defaults at 65535 (100% opaque).

To store the color yellow as an example, you can simply type `/65535,65535` and the parser will understand how to read it fully.

```
{
# Same example for all colors
color: /18944,36864,57856
array:[ /0 /65535,65535,65535 `string`
```




## 11. [Enum](https://github.com/lebbex/LXON/wiki/Values#11-enum-): **`*`**

When you declare a enum, everything until the first colon is considered the enum type. Afterwards, everything until the next backtick (**\`**), caret (**^**), at (**`@`**), asterik (**`\*`**), question mark (**`?`**) or until the end of the line (until newline) will be part of the returned enum member (also known as enum constant). 

It supports \n, \r, \t and \s, as well as \ being a general escape character serving to return the character after it as literal. Therefor, typing \G, \\\*, \\\` or \\\\ would return G, \*, \` and \\ respectively.

```
{
self: *state:online` friend: *state:offline
```

### Chainable

You can chain enums together (used in arrays) in order to it less verbose. You can also chain a string directly after the enum using the caret symbol, a keybind using the at symbol, or binary using the question mark.

```
{
categories:[ *weapon:sword*weapon:hammer^string`
enum-bind:[ *enum:member@keybind
e-binary:[ *state:online?32e5 fa24
```



## 12. [Binary](https://github.com/lebbex/LXON/wiki/Values#12-binary-): **`?`**

When you declare a binary field, every subsequent hexadecimal character (0-9 or a-f) or space character is treated as part of the value, spaces being skipped obviously. The first non-hexadecimal character marks the end of the binary field and start of the next field.

Each pair of 2 hexadecimal characters are then converted to a byte array during parsing.

```
{
binary: ?0000 ffff 01020304 0ab5e2d2
```

### Important Notice

Since spaces are skipped, you cannot delimit the end of the binary field using a space as you can with dates and such. Therefor, it is standardized to mark the end of the binary field with a backtick (**`` ` ``**) when writing new keys or values on the same line following the binary field.

```
{
bin: ?1234` str: "hello
arr:[ ?1234` "hello
```

### Chainable

Since binary fields end at the first non-hexadecimal character or space, you can chain binary fields together, or even other values or keys beginning with a non-hexadecimal character, although it is recommended to refrain from doing so and include the backtick anyways when the LXON might be submitted to manual editing.

```
{
array1:[ ?abab *enum:cat` ?1020 @keybind
array2:[ ?01 ^str1`
array3:[ ?02` `str2`
```