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

![](https://github.com/CS2613-WI2023/journal-Jared-Howse/blob/main/Do0PrlcX0AAtAvC.jpeg)

Matlab is a complex but general-purpose programming language. 

### Procedural Programming 
Matlab is procedural so we execute code top to bottom.

### Functional Programming
Matlab can use functions to perform computations. Functions have ultimate priority, which means that they can be passed as arguments to other functions or returned as values from functions.

### Object-Oriented Programming
Matlab has functions but can also be object oriented like python. Matlab supports object-oriented programming through its class and object system.

### Event-Driven Programming
Matlab can use call backs and event handlers to deal with event driven programming.

### Parallel Programming
Matlab supports parallel programming through the Parallel Computing Toolbox, which provides tools for distributing computations across multiple processors or computers. Woohoo multithreading.

</details>
<details>
<summary> Under the Hood </summary>

# Under the Hood
Matlab has a lot of functionality and flexibility but it comes down to determining if its worth it.

Racket is flexible but with the lack of solid resources and the temptation of easier solutions like python, it is sometimes hard to justify using it. That being said Matlab of course can do many things that no other programming language can do as easily but a lot of these use cases may not apply to your general programmer, most people I know that use Matlab are engineering or kin students doing biomechanics or engineering things.

There is an undeniable fact that Matlab is complex but at least knowing of its existence could prove useful if you encounter something you want to do that you know you could do in Matlab (like graphing or something).

I would not go out of my way to use Matlab but having had some exposure to it I will keep it in the mental toolbox if I need it.

</details>

# References

My brain and [Docs](https://www.mathworks.com/help/matlab/)