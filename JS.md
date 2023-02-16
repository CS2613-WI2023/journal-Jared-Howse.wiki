<details>
  <summary>Syntax and Semantics</summary>
  
  # Syntax and Semantics
  Javascript is a scripting language mainly used for the development of web content. Outside of its popularity for the use of dynamic and unique web content, there are various branches of javascript that allow for different use cases. Node JS is useful for its ability to let us create applications outside of the web dev sphere and run them inside a command line.

  ### Some Code
  ```
const var1 = 3
let var2 = 1
var hello = "Hello"
  ```

As you can see above one of the first things you can see about Javascript is its syntax which seems to combine java and python. We have the **OPTION** to use **Semicolons** and **DO NOT** have to declare variable types.

  ```
const var1 = 3
let var2 = 1
var hello = "Hello"
  ```

In the code snippet, you can see that variables can be declared in 3 different ways in Javascript; **let**, **const**, and **var**

## [CONST](w3schools.com/js/js_const.asp)

A const **MUST** be assigned when it is declared.
```
const theWordHi = "HI";
hi = "Bye";

Results in....

TypeError: Assignment to constant variable.
```

This seems kind of not useful at first because dynamically changing things is good so that is why CONST is used for variables we never want to change the value of formula numbers such as PI.

## [LET](https://www.w3schools.com/js/js_let.asp)

Let lets us declare variables but not re assign them.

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