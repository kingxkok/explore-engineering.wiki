# Welcome to PONG: Video Game Design Project
### Hi! I'm Kai, your mentor. Pleased to meet you.

### Quick Links
* [Online REPL](https://repl.it/languages/javascript) 
* [Prototype PONG](https://evening-bayou-26164.herokuapp.com/) 
* [Program Site](https://sites.google.com/site/2017exploreengineeringatucla/projects/computer-graphic-design-project) 

## Contents
1. [What is JavaScript](#what-is-javascript)
2. [Variables](#variables)
3. [Number details](#day-2-numbers)


## Lesson notes
## Day 1: Basics

## What is JavaScript

JavaScript is a cross-platform, object-oriented scripting language. JavaScript is pretty different from Java, C, C++, LUA, python, etc.

Is this gibberish to you? Don't worry. 

You will write JavaScript code on [codeshare.io](codeshare.io) (an online collaborative code editor), and/or [sublime text](https://www.sublimetext.com/), a text editor like notepad, for code.  
Run it on [jsbin.com](https://jsbin.com/?html,output) or make a .html file and run it with Chrome/Firefox/Edge/Safari.

It'll be an html file because JavaScript is usually embedded within a webpage (= an html file). We won't worry about the times when it's not in an html file for now.

**Key point:** You can make web pages interactive and responsive with JavaScript.

### Major Key
We'll be using JavaScript to make a simple game. You can then extend the game however you want.

If you want to learn more, I've linked to

External References:
[W3Schools](https://www.w3schools.com/js/default.asp),
[MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Introduction)
`//MDN stands for More Detailed Notes (lul)`, [theNewBoston](https://thenewboston.com/videos.php?cat=10)

### Why JavaScript?

**JavaScript makes it easy to display stuff on the screen with the HTML5 canvas element!**

## Variables 
As their name suggests, they are modifiable values. You can change them. 

External References:
[W3Schools](https://www.w3schools.com/js/js_datatypes.asp),
[MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures),
[theNewBoston](https://thenewboston.com/videos.php?cat=10&video=16949)

### Types of variables: 

The latest ECMAScript standard defines seven data types:

Six data types that are primitives: 
* [`Number`](#number)
* [`Boolean`](#boolean)
* [`String`](#string)
* [`Null`](#null)
* [`Undefined`](#undefined)
* `Symbol` (new in ECMAScript 6)

and `Object`

We will *not* talk about `Symbols` and we'll talk about `Object`s later.

### Note: [Variables in JavaScript are *dynamically-typed*](#variables-in-javascript-are-dynamically-typed-1)

### Number
Numbers are numbers!
```javascript
var x = 5;
var y = 10.1;
x*y // 50.5
var z = 3;
x/z //1.6666666666666667 
```
There is no Integer rounding (there are no Integers in JavaScript).

We'll learn more quirky stuff about Numbers W1D2.

### Boolean
Booleans are yesses or noes (`true` or `false`, strictly speaking)
```javascript
var bool1 = true;
bool1 || false //true
var bool2 = false;
var bool3 = bool1 && bool2; //false
var bool4 = 5 > 10; //false
```

### String
Strings are characters strung together (they can represent names, words, sentences, etc).
```javascript
var hello = "hello"; //use quotation marks
var world = 'world'; //single quotes work too
var hello_world = hello + " " + world + "!";
console.log(hello_world); //hello world!
```

### Null
To represent nothingness, because sometimes 0 is not enough.  
`null === 0 //false`

### Undefined
`undefined` is slightly different from `null`

Although `undefined == null` (double equals, meaning non-strict comparison), `undefined !== null`, that is, `(undefined === null) === false`.

Strictly speaking, they are different. To be undefined means to not have a value set to it. We have not *defined* a value for it. To be null just means the value isn't there; it doesn't exist; it could have been taken away.

```javascript
var x; //x is undefined
x===undefined //true
```


### Variables in JavaScript are *dynamically-typed*
You can change a variable from undefined to a Number to a String to a Null to an Object, even a function...
```javascript
var somevar = 5;
somevar = true;
somevar = "lol";
somevar = null; //No problem!
```

### [if-else and switch-case](https://www.w3schools.com/js/js_if_else.asp)

### [console.log and alert](https://www.w3schools.com/js/js_output.asp)

### Project: [**Approve vs. Not Approve**](https://codeshare.io/GLWyeb)


## Day 2: Numbers

### Non-associative Multiplication
Associativity means no matter where you put the brackets, the answer is the same. (A\*B)\*C equals A\*(B\*C).  
This is not necessarily true in JavaScript (or any other coding language).

```javascript
> 1.7*1.9*10761.32
34759.0636
> 1.7*(1.9*10761.32)
34759.063599999994
> var i = 989889898
> var j = 8762536687
> var k = 827365763
> i*j*k
7.176526403341059e+27
> i*(j*k)
7.17652640334106e+27
> i*j*k === i*(j*k)
false
```

**Why?**
### Numbers are in 64-bit [IEEE754 format](https://youtu.be/YCuoisoYbZU), [Wikipedia Page for IEEE754](https://en.wikipedia.org/wiki/Double-precision_floating-point_format)    

They have one sign bit, eleven exponent bits, fifty two explicitly stored mantissa bits (53 bits of significand precision).  

Experiment with some numbers: [Decimal to IEEE754 Convertor](http://www.exploringbinary.com/floating-point-converter/)   

But, bitwise operations convert Numbers to 32-bit, [2's complement signed integers](http://www.tfinley.net/notes/cps104/twoscomp.html) for bitwise operations. Floating-point numbers are rounded toward 0.  

` 56 => 0 10000000100 1100000000000000000000000000000000000000000000000000 in IEEE754 => 0b00...0111000 in two's complement, signed 32-bit Integer representation.`  
`-28 => 1 10000000011 1100000000000000000000000000000000000000000000000000 => 0b11...1100100`  
`56&-28 => 0b00...0111000&0b11...1100100 => 0b0...0011000`

[**Hexadecimal is a more compact way of representing binary**](http://www.mathsisfun.com/binary-decimal-hexadecimal.html)  
In hexadecimal (base-16) it goes 0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F!  
```javascript
0b1011 === 0xB  
0b11110100 === 0xF4 //a good band
0b101110101101 === 0xBAD //:c
```


### Bit-wise operations
You can manipulate the individual ones and zeroes of Integers (only of whole numbers)!  
[Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_Operators)
```javascript
5&3 === 1 //????????????
94&75 === 74 
//because binary 94 => 0b1011110
//because binary 75 => 0b1001011
//every bit ANDed   => 0b1001010 === 74

7|4 === 7
11|6 === 15
//bit-wise OR

7^6 === 1
//bit-wise XOR

7<<2 === 28
//left shift
```
[Why is this useful?](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_Operators#Examples)

### Exercises
* [Hex, Dec, Binary conversion](http://east82.com/howto/ip_addressing/docs/Conversion_Worksheet.pdf)
* [More](https://www.harding.edu/dsteil/170/class%20resources/homework/binaryhexdecimalworksheet.pdf)
* [Write a two random decimals in IEEE 64-bit format](https://www.random.org/decimal-fractions/)
* [Bit Manipulation Lab](https://codeshare.io/5NeN1m)

