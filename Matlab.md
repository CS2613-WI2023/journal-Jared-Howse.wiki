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
% Factorial function program
function f = factorial(n)
    f = 1;
    for i = 1:n
        f = f * i;
    end
end

n = input('Enter a positive integer: ');

fact = factorial(n);
fprintf('%d! = %d\n', n, fact);
```
Above is an example of a Matlab program that uses a function and loop as well as user input.

- Loops are declared in a simple way similar to python
- for var = conditional (ex 1:5 loops program 5 times and the var can be used in the loop
- For anything like loops or conditionals we use the **end** keyword
- We organize our code with tabs just like python!

### Parameters
Just like many other programming languages, the functions we can create in Matlab take parameters. Matlab is a dynamically typed language so we do not need to express the type of the parameters. This allows for flexibility but we have to be sure we are not passing in a type that would conflict with the code in the function.


### Conditionals
```
if condition
    % code to execute
elseif condition
    % code to execute
end
```

If is a conditional just like any other programming language that utilizes the **end** keyword instead of {}.
- else if only executes if the first if above it does not happen.

Matlab does not have a lot of good online resources but there is a decent amount of threads and youtube videos to figure out your (programming) problems.

</details>
<details>
<summary>Data Structures and Libraries</summary>

# Libraries and packages 

Libraries in Matlab are called toolboxes. These toolboxes have functions, scripts and classes that we can use in our programs. Many of these are built in but a quick internet search could garner you results on other ones you could import into your program.

```
toolbox toolboxName
```

Think of these of anything you can import in a language like java or python.

## Data Structs

### Arrays

Arrays are the most common data structure. They are declared in a simple way.

In MATLAB, an array is a collection of data elements that are of the same data type. Arrays can have one or more dimensions, and they can be used to store numeric or character data. MATLAB provides several types of arrays, including matrices, vectors, and cell arrays.

Here are some examples of creating and manipulating arrays in MATLAB:

```
A = [1 2 3; 4 5 6; 7 8 9];
B = [];
B(end+1) = 1;

end + 1 lets us add data to the end of the array.
```
You can use these like a regular array or consider them a vector. With A we actually create a matrix where each ';' declares the end of a row.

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

## Reading in files

Throughout the Matlab block, the most common thing we would do for every assignment question would be to read in data. There is many ways to do this and they all have their use cases but a very common one is read matrix or csvread.
```
data = csvread('CurveData1.csv');

x = data(:,1);
y = data(:,2);

set1 = data(6:25,:);
set2 = [data(1:5,:); data(11:25,:)];
set3 = [data(1:10,:); data(16:25,:)];
set4 = [data(1:15,:); data(21:25,:)];
set5 = data(1:20,:);
```
In the code above we read the file with the file name using **csvread**. We use the **:** as an important way to select the values we want.  The first number within the data is a row, we want all the x data so we use **:** and we only want to do this for the first column of our csv.

## Libraries
As stated above the libraries/toolboxes we use in Matlab cover a wide range of things because it is a general-purpose programming language.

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