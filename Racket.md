<details>
  <summary>Syntax and Semantics</summary>
  
  # Syntax and Semantics
  Racket is a programming language that focuses on simplicity. It used circle and square brackets to parse through text top to bottom but also uses functions similar to c where we can define functions and call upon them anywhere in our program.

  ### How we declare things
  ```
#lang racket
;this is required at the top of every racket file we make (more about this below
(define x 1)
;define is a general word we can use to "make something" from a simple variable to an entire function
(define b 2)
  ```
We do not need to specify any data types similar to JS and python.

### Using define simple and complex
  ```
(define x 1)
(define lst (list 1 2 3 4 5 6))
(define (functionName x y)
   ;function code
)
  ```

In the code snippet, you can see that we use our _define_ keyword to declare everything from variables to entire functions. Note that we comment lines with ';'.

## Structure of a program in racket

```
#lang racket
(require 2htdp/image)
(define x 1)
(define colors (list "Red" "Orange" "Yellow" "Green" "Blue" "Purple"))

(define (RainbowShapes lst x)
  (cond
   [(empty? lst) (void)]
   [(odd? x)(print (square 20 "solid" (first lst)))  
         (RainbowShapes (rest lst) (+ x 1))]
   [(even? x)(print (circle 10 "solid" (first lst)))  
         (RainbowShapes (rest lst ) (+ x 1))]))

(RainbowShapes colors x)
```
Above is an example of a racket program that uses conditions, defines, and recursive calls.

### Parameters
Just like many other programming languages, the functions we can create in racket take parameters. Racket is a dynamically typed language so we do not need to express the type of the parameters. This allows for flexibility but we have to be sure we are not passing in a type that would conflict with the code in the function.
```
(RainbowShapes lst x)
;lst is simply a name but we intend to pass in a list
;x is simply a name and IS NOT tied to the definition of x
;We use the same name to add clarity when we pass it into the function call
```

### Cond
```
(cond
 [(positive? -5) (error "doesn't get here")]
 [(zero? -5) (error "doesn't get here, either")]
 [(positive? 5) 'here]
 [else #f])
```

Cond lets us create multiple expressions to be evaluated. Cond basically works out to be multiple if statements. Cond ends whenever one of the expressions is evaluated to be true. It is also necessary (most of the time, best practice) to provide an 'else' block which will be used if non of the other expressions are evaluated to be true before we reach it. 

### if

IF allows us to evaluate and return values 

```
(define x 5)
> (if (positive? x) #t)
--
#t
```
We defined x as 5 and then evaluated it with positive? to check if x is positive 

### f and t (false and true)

'#f and #t' are used within racket to denote a value or return value to be true or false.

### what? and predicates

The '?' in racket is used to check the information of a value for logic.

The racket documentation contains a huge list of these that you can use but there are a few common ones.
* zero?
* positive?
* negagive?
* even?
* odd?

The structure of these predicates go beyond '?' and even allow us to perform entire operations on a value.
* string-length
* string-set!
* reverse

The [racket documentation](https://docs.racket-lang.org/) contains an entire list of these. Using the search bar you can find anything you need, even offline, within the racket docs which can be directly accessed from dr racket itself.


## [LET](https://www.w3schools.com/js/js_let.asp)

Cond lets us declare variables but not re assign them. Cond ends whenever one of the expressions is evaluated to be true.

```
let x = 1;
// x = 2 is allowed
let x = 2;

Results in...

SyntaxError: Identifier 'x' has already been declared
```
If we do not use the keyword **let** again we can re assign the value. We consider using let to have scope restrictions within statements

## [Var](https://www.w3schools.com/jsref/jsref_var.asp)

Var lets us declare a variable just like const and let but it can start with an unassigned value.

```
var x;

function hi(){
    x = 1;
}

hi()
console.log(x);

Result...

1
```
We can declare vars globally and change them anywhere in the program. We use curly braces just like java.

# Classes, data structs, and methods

## [CLASS](https://www.w3schools.com/jsref/jsref_var.asp)

Classes are declared the same as java. We can add methods into classes (getters, setters, and others).
```
class Car {
  constructor(name, year) {
    this.name = name;
    this.year = year;
  }
  getYear(){
    return year;
  }
}

Car car1 = new Car("Honda Civic", 2010);
console.log(car1.getYear());
```
Objects can be created anywhere and use global and function scope.

## Methods 

Methods can be called on objects if they belong to one or on their own similar to C and other function-based programming languages. Functions are usually declared at the top of your program and can be called anywhere and even imported into different classes to be used.

```
function method1(param1, param2){
   //stuff here
}
```

Parameters do not need to have a data type when being passed into a method.


</details>
<details>
<summary>Data Structures and Libraries</summary>

# Data Structures and Libraries

Javascript features all different kinds of libraries and imports we can use to create many different things.

## Data Types

### [Numerical](https://www.w3schools.com/js/js_numbers.asp)
1. int: integer, whole numbers no decimals
2. float: floating point, decimal numbers
3. exponent: scientific notation to represent small and big numbers

### [Strings](https://www.w3schools.com/js/js_strings.asp)

1. string: characters, single or double quote

### [Booleans](https://www.w3schools.com/js/js_booleans.asp)

* boolean: Same as any other language -> true, false

### [Data Structs](https://www.w3schools.com/js/js_booleans.asp)

* stacks, queues, PQ, linked lists, arrays, etc..

```
let arr = [];
arr[0] = 1;

let line = "Hey this is cool"
let arr2 = line.split(" ")
console.log(arr2[0])

Result...

Hey
```

We can use methods like split to turn something into an indexable structure.

### Libraries

Libraries let us use things and code from a library to complete tasks faster. We can use pre-written code to get things done easily.
</details>
<details>
<summary>Supported Paradigms</summary>

# Supported Paradigms

Javascript as a programming language has lots of different purposes and functions.

### Imperative 
* Javascript uses loops, conditionals, and other things to modify the program and its values.
* JavaScript recognizes and can use user input within a program.

### Object Oriented Programming
* Javascript is object-oriented. We can define objects and use methods on them. We can use inheritance to make objects even more flexible.

### Functional
* JavaScript is a functional programming language. We can make functions and call them anywhere and can be called on their own.

### Asynchronous 
* We can execute code independently of each other. We can use this for network requests to make things run seamlessly and not from top to bottom.  
</details>

<details>
<summary> Under the Hood </summary>

# Under the Hood
Javascript is a programming language that has lots of flexibility to work more like a regular terminal-based language or for extremely complex front-end web development.

JavaScript can function just like java but has a lot more apparent flexibility than we see in python.

Javascript is high-level with garbage collection so we do not have to worry about memory management which can be wanted or unwanted depending on your specific needs.
</details>

# References

[https://www.w3schools.com/js/default.asp](https://www.w3schools.com/js/default.asp)

[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)

[https://nodejs.dev/en/learn/](https://nodejs.dev/en/learn/)