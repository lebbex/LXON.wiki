# Definition

A value is a piece of stored data, and can be stored under 1 of 10 different types. Do not get values mixed up with [typed keys](https://github.com/lebbex/LXON/wiki/Typed-Keys).



## **1. Full String**

### Type Definition: **`"`**

When you declare a full line string, everything until the end of the line is treated as part of the string. It supports \n, \r, \t and \s, as well as \ being a general escape character serving to return the character after it as literal. Therefore, typing \G or \\\\ would return G and \ respectively.

It is generally standardized to replace the last character with a \s if it's a space, or a \t if it's a tab. Otherwise, it's easy to miss the trailing whitespace and be unclear as to whether it was intentionally done or not.

As advertised, it is unnecessary to add a double quotation mark at the end of the full line string, and it actually shows up in the parsed value, so unless that's the desired result please refrain form doing so.

```
{
name: "Bobby Bob
city: "New York, USA
```



## **2. String**

### Type Definition: **`` ` ``**  *or*  **`^`**

When you declare a string, everything until the next backtick (**\`**) or caret (**^**) will be part of the string. It supports \n, \r, \t and \s, as well as \ being a general escape character serving to return the character after it as literal. Therefore, typing \G, \\\` or \\\\ would return G, \` and \ respectively.

### Chainable

You can chain strings together (used in arrays) in order to make a list of strings less verbose. Simply, instead of adding a backtick at the start and end of each string, use a caret to signal the end of a string and start of a new string immediately following the character. 
```
{
tiny array: [ `I^love^lxon`
med. array: [ `I` `love` `lxon`
long array: [
    "I
    "love
    "lxon
```

## 3. Char

### Type Definition: **`'`**

## 4. Boolean

### Type Definition: *`none`*

## 5. Number

### Type Definition: *`none`*

## 6. Date

### Type Definition: **`&`**

## 7. Keybind

### Type Definition: **`@`**

### Chainable

## 8. SRGB Color

### Type Definition: **`#`**

## 9. Linear Color

### Type Definition: **`=`**  *or*  **`/`**

## 10. Binary

### Type Definition: **`?`**