<details>
  <summary>Syntax and Semantics</summary>
  
  # Syntax and Semantics
  Matlab is a high-level programming language developed by MathWorks. It is mainly used in scientific, engineering, and mathematical environments. MatLab has lots of visualization and graphing/ways to visualize data. A large amount of tools available makes it popular for people that have complex problems to solve that fall outside the scope of regular programming.


  ### How we declare things
Like Other programming languages in Matlab, we create variables by giving them a name and then assigning them a value. We do not have to worry about assigning data types. We use semicolons by default.
  ```
x = 1;
y = 2;
disp(x+y);

This outputs 3
  ```

### Surprisingly not using a semicolon can be very useful!

Removing the semicolon from the end of a line of code (values or really anything else) just prints the value out in the command window.

```
x = 5;
y = x + 2

This outputs 7!
```

To say this is useful would be an understatement. It is very easy to check large data sets or arrays and their contents or anything else without needing to add a print or something else.

### Basic Math Operations

Although Matlab is touted for its complex mathematical functions and operations we also have to remember that it can do the basics

```
x = 1+2;
y = 2*2;
y = 2/2;
```

The output of these is pretty self-explanatory.

### Matlab functions

Matlab has a ton of built-in functions that can perform a wide variety of things from data analysis, math operations, and data conversions.
  ```
x = 16;
y = sqrt(x);
  ```

```
x = linspace(0, 10, 100); 
y = cos(x);

% Create a plot
plot(x, y)

% This adds labels!
xlabel('x')
ylabel('y')

% and we can have a title
title('Sine Wave')

```

![](https://github.com/CS2613-WI2023/journal-Jared-Howse/blob/main/graph.png)


It is very useful to be able to make graphs of anything you want. This functionality can also be used with pie graphs to visualize data in a different way than a regular graph.

## Structure of a program in Matlab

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

</details>
<details>
<summary>Data Structures and Libraries</summary>

# Libraries and packages 

Racket contains a large number of libraries. All of these libraries have packages that can be defined.
```
#lang racket
or
#lang desiredpackage
```

For our assignments, we have largely just been using the racket package/library. #lang racket is the base package. Like C we can use the package for all its pre-defined and created functions just like c modules. You can achieve what ever you may want to program with the wide variety of modules available.

## Data Structs

### Lists and pairs

Lists and pairs work similarly except for the fact that a pair has exactly 2 values (or no values) but a list can have any number of values in it.

Lists and pairs are defined in a similar way.
```
(define x (list 1 2 3 4))
(define y (cons 2 4))
```
The important thing to note about pairs is their second value can actually be a list.

#### Common list operations
There is too much to cover for each operation or predicate you can use on a list but one of the most basic useful things we can do with a list is using **first** and **rest**

Racket also includes other common list operations such as
* append
* length
* reverse
* filter
* etc

```
(define (list 1 2 3 4))
(define (progess lst)
 (cond
   [(even? (first lst)) (print (first lst)) (progress (rest lst))]
   [(odd? (first lst)) (progress (rest lst))]
   ))
```
* The **first** keyword tells us the first element in the list. We use this within **even?** to check if the element is even, if so we print it. We then do a recursive call but pass the **rest** of the list into the call. This moves the first value to the next value. This allows us to iterate through the whole list and check all of the values for whatever information we may need.

It is important to analyze how brackets separate parts of a racket program.
```
;We can also reference different indexes of lists
> (list-ref (list 'a 'b 'c) 0)
--
'a
> (list-ref (list 'a 'b 'c) 1)
'b
> (list-ref (list 'a 'b 'c) 2)
'c
> (list-ref (cons 1 2) 0)
```

Lists and pairs have their own predicates allocated to them within #lang racket just like _list-ref_ and _first_.

## Libraries
As stated above the libraries we use in racket cover a wide range of things because it is a general-purpose programming language. Racket has libraries ranging from lists, vectors, and IO all the way to networking and GUI programming. Chances are any problem or topic you want to do with racket you can find it within the docs.

</details>
<details>
<summary>Supported Paradigms</summary>

# Supported Paradigms

![images](https://user-images.githubusercontent.com/97745940/225396879-f31b1c84-f9f9-4c12-a09b-bdbeac4ded1c.jpeg)


Racket as a programming language is general purpose so it covers a wide variety of purposes.

### Imperative 
* Racket uses loops, conditionals, and other things to modify the program and its values.

### Object Oriented Programming
* Racket is object-oriented. We can define objects and use functions for them. We can use inheritance to make objects even more flexible.

### Functional
* Racket is a functional programming language. We can make functions and call them anywhere and can be called on their own.

### Concurrency and Parallelism
* racket has multithread and parallelism support. Although not often necessary multithread support is useful for complicated development in which you need good resources and time management for things like requests.
</details>
<details>
<summary> Under the Hood </summary>

# Under the Hood
Racket is a programming language that has a lot of flexibility similar to languages like python and c but we have to determine wether or not this flexibility is worth taking advantage of.

Racket is flexible but also extremely complicated and requires you to go out of your way to complete tasks that would otherwise be a lot easier to accomplish in something like python. It is hard to compare where each language would have a bottleneck in terms of creative freedom but getting to that point is seemingly a lot harder in something like racket where there are less intuitive behaviours and a higher floor. Racket was honestly less intuitive and more complicated than C.

Taking longer to get to a bottleneck with a programming language is not always a good thing (to some). 

To combat this racket actually has an implementation that allows for more or less abstraction for programming depending on your experience and wants/needs.

There is an undeniable fact that racket is less popular, especially in larger production settings, but that does not mean it does not have its use cases. For most people racket will seem useless compared to python but that does not mean racket is useless. If your specific use case would work well in racket there is no doubt it can do the job well if you are willing to start from ground zero compared to modern and more popular languages.

You can get a programming job without racket, you can be happy without racket(?), or you can know racket and type lots of parentheses (and get a programming job anyway) :) 

</details>

# References

https://racket-lang.org/