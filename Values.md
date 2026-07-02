# Definition

A value is a piece of stored data, and can be stored under 1 of 10 different types. Values use a completely different algorithm in most cases then compared to [typed keys](https://github.com/lebbex/LXON/wiki/Typed-Keys). You should usually double check before making assumptions as to how typed keys are typed as opposed to values.



## 1. Full String: **`"`**

When you declare a full line string, everything until the end of the line is treated as part of the string. It supports \n, \r, \t and \s, as well as \ being a general escape character serving to return the character after it as literal. Therefore, typing \G or \\\\ would return G and \ respectively.

It is generally standardized to replace the last character with a \s if it's a space, or a \t if it's a tab. Otherwise, it's easy to miss the trailing whitespace and be unclear as to whether it was intentionally done or not.

As advertised, it is unnecessary to add a double quotation mark at the end of the full line string, and it actually shows up in the parsed value, so unless that's the desired result please refrain form doing so.

```
{
name: "Bob
quote: ""I'm just bobbing"
```



## 2. String: **`` ` ``** or **`^`**

When you declare a string, everything until the next backtick (**\`**) or caret (**^**) will be part of the string. It supports \n, \r, \t and \s, as well as \ being a general escape character serving to return the character after it as literal. Therefore, typing \G, \\\` or \\\\ would return G, \` and \ respectively.

```
{
name: `Joe`
quote: `"I'm just joe'ing"`
```

### Chainable

You can chain strings together (used in arrays) in order to make a list of strings less verbose. Simply, instead of adding a backtick at the start and end of each string, use a caret to signal the end of a string and start of a new string immediately following the character. 
```
{
huge array: [ `I` `love` `lxon`
tiny array: [ `I^love^lxon`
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



## 6. Special Value: **`_`** or **`%`**

Special values are self-declared and require no type definition.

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

### Chainable