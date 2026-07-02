# Definition

A value is a piece of stored data, and can be stored under 1 of 10 different types. Values use a completely different algorithm in most cases then compared to [typed keys](https://github.com/lebbex/LXON/wiki/Typed-Keys). You should usually double check before making assumptions as to how typed keys are typed as opposed to values.



## 1. Full String: **`"`**

When you declare a full line string, everything until the end of the line is treated as part of the string. It supports \n, \r, \t and \s, as well as \ being a general escape character serving to return the character after it as literal. Therefore, typing \G or \\\\ would return G and \ respectively.

It is generally standardized to replace the last character with a \s if it's a space, or a \t if it's a tab. Otherwise, it's easy to miss the trailing whitespace and be unclear as to whether it was intentionally done or not.

As advertised, it is unnecessary to add a double quotation mark at the end of the full line string, and it actually shows up in the parsed value, so unless that's the desired result please refrain form doing so.

```
{
name: "Bob
text: "First line with trailing quote"\nSecond line with trailing space\s
```



## 2. String: **`` ` ``** or **`^`**

When you declare a string, everything until the next backtick (**\`**) or caret (**^**) will be part of the string. It supports \n, \r, \t and \s, as well as \ being a general escape character serving to return the character after it as literal. Therefore, typing \G, \\\` or \\\\ would return G, \` and \ respectively.

```
{
name: `Joe`
text: `First line with trailing quote"\nSecond line with trailing space `
```

### Chainable

You can chain strings together (used in arrays) in order to make a list of strings less verbose. Simply, instead of adding a backtick at the start and end of each string, use a caret to signal the end of a string and start of a new string immediately following the character. 
```
{
huge array:[ `I` `love` `lxon`
tiny array:[ `I^love^lxon`
```



## 3. Char: **`'`**

When you declare a char (single character string), the first character after the apostrophe/single quote (**`'`**) is treated as a string or char, depending on the programming language or framework. In JavaScript, it's a simple string. 

It supports \n, \r, \t and \s, as well as \ being a general escape character serving to return the character after it as literal. Therefore, typing \G or \\\\ would return G and \ respectively.

```
{
favorite letter: 'N
```



## 4. Boolean: **`$`** or **`!`**

Booleans are self-declared and require no type definition. They're static values.

To remember which is which is simple. Dollar sign (true) is the most positive character on the keyboard, representing money and prosperity, and the exclamation point (false) is the most negative character on the keyboard, representing arguing, warnings, etc.

```
{
true: $
false: !
```



## 5. Number

Numbers are self-declared and require no type definition.

### Regular Numbers

To write a number, you just write the number as is, with a negative sign in the case of negative numbers. Decimal numbers are allowed as well.

Positive numbers must never have a plus at the beginning (reason given at the end of this section).

Numbers cannot contain anything other then the number, and they end at the first non-numerical character found, although it is recommended to terminate numbers using spaces or newlines in cases where the LXON might be manually edited later.

```
{
pos. num: 500
neg. num: -50
dec. num: -3.1416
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
* NaN: **`-`**
* +Infinity: **`+`**
* -Infinity: **`~`**

```
{
not a number: -
pos infinity: +
neg infinity: ~
```



## 6. Special Value: **`_`** or **`%`**

Special values are self-declared and require no type definition. They're static values.

```
{
null: _
undefined: %
```



## 7. Date: **`&`**

## 8. Keybind: **`@`**

### Chainable

## 9. SRGB Color: **`#`**

## 10. Linear Color: **`=`** or **`/`**

## 11. Binary: **`?`**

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
array:[ ?abab?1020@keybind
```
