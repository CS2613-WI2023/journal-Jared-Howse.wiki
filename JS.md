<details>
  <summary>Syntax and Semantics</summary>
  
  ### Syntax and Semantics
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

</details>