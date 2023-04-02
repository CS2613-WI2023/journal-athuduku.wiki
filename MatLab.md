# [Introduction To MATLAB](https://cimss.ssec.wisc.edu/wxwise/class/aos340/spr00/whatismatlab.htm)
This wiki is a reference guide for MATLAB, a high-level programming language used in scientific computing, engineering, and data analysis. This guide is designed to help users understand the basics of MATLAB syntax and semantics, variables and types, lists, functions, structures and cell arrays, data types, data type conversion, repercussions of no strict typing, shaping, and indexing arrays, implicit vs explicit looping, matrix operations, functions and function handles, toolboxes, pre-allocation, and basic machine learning.
<br/>
<br/>
MATLAB is **Multi-paradigm**. So, it can work with multiple types of programming approaches, such as Functional, Object-Oriented, and Visual. As its name contains the word Matrix, MATLAB does it's' all computing based on mathematical matrices and arrays. MATLAB's all types of variables hold data in the form of the array only, let it be an integer type, character type, or String type variable.

<p align="center">
  <a href="https://www.google.com/url?sa=i&url=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FMATLAB&psig=AOvVaw2hw7L1BJ-oVQTsvXvi1dMp&ust=1680489865554000&source=images&cd=vfe&ved=0CBAQjRxqFwoTCMCUy92Wiv4CFQAAAAAdAAAAABAE" target="_blank" cursor="pointer"><img height="250px" width="auto" src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/21/Matlab_Logo.png/800px-Matlab_Logo.png"></a>
</p>

# [Syntax and Semantics](https://danielpuiatti.com/javascript-basics-syntax-semantics-and-best-practices/)

### Syntax
The syntax of a programming language refers to the order in which different elements are combined to form valid expressions. The rules also define how MatLab code will be written and interpreted.

An example of a syntax rule for programming is the assignment statement:
The **display()** is a reserved keyword; we must pass the variable inside it to print the value in a matrix format.
```matlab
display(expression) // it prints in the console saying the expression
 ```
### Semantics
Matlab uses the meaning of a program, which uses dynamic semantics means that its variable is a dynamic object. We don’t have to specify its data type while initializing the variable.

For example:
1. The general form of a **while** loop in Matlab. For the semantics, it keeps on running inside the statement until the Boolean expression is False.
```matlab
while expression
    statements
end
 ```
**Note:** It is mainly used if we don’t know how often we should run this or until it has not met the Boolean expression.
 
2. The general form of a **for** loop in Matlab. For the semantics, it keeps running inside the statement until the Boolean expression is False.

```matlab
for index = values
   statements
end
 ```
 **Note:** It is mainly used if we know how many times we should run this.

# [Variables and Types](https://eloquentjavascript.net/01_values.html)
Variables are containers for storing data (storing data values). It can be called anywhere inside the program to transfer or access the data. In MATLAB, variables are used to store values and can be assigned different types such as scalar, vector, or matrix.

### Declaring and Assigning Variable 
In order to define a variable, the variable name must always appear on the left of equality, and the right must have the data or value of the variable. MATLAB does not require any type of declaration or dimension statements. 
<br/>
<br/>
Whenever MATLAB encounters a new variable name, it creates the variable and allocates appropriate memory space. If the variable already exists, then MATLAB replaces the original content with new content and allocates new storage space, where necessary.
```matlab
>>> a = 1 % assign the value 1 to a

>>> display(a)
a =
     1

>>> class(a)
ans =

    'double'
```

### Variable naming convention in MATLAB
A MATLAB variable can only begin with a letter followed by underscore _ and numbers inside or at the end of the variable name. MATLAB is case-sensitive, so A and a are not the same variable. Other symbols are syntactically invalid anywhere in a variable name. 
<br/>
<br/>
Examples of valid names are:
- x6
- lastValue
- n_factorial

Examples of invalid names are,
- 6x
- n!
- end (its reserved keyword)

### Data Types
To be able to operate on variables, it is important to know something about the type. The computer easily understands the type of data by using its data type.
<br/>
<br/>
There are different data types available in JavaScript such as:
1. **Matrices** - Vectors and scalars are special cases.
2. **Strings** - These are really vectors of characters in Matlab.
3. **Numeric** Types - These are the Integer and floating-point data.
3. **Structures** - Arrays with named fields that can contain data of varying types and sizes
4. **Cell arrays** - Arrays that can contain data of varying types and sizes.

By default, MATLAB stores all numeric variables as double-precision floating-point values. Additional data types store text, integer or single-precision values, or a combination of related data in a single variable. For more information, see [Fundamental MATLAB Classes](https://www.mathworks.com/help/matlab/matlab_prog/fundamental-matlab-classes.html).

#### 1. Matrices
MATLAB matrices can be created using the **zeros**, **ones**, **rand**, **eye**, and **linspace** functions.
These are a number of functions in MATLAB that can help you build predefined matrices or vectors:
```matlab
% creating a 2 X 2 matrix with data of 1
>>> ones(2,2)
ans =

     1     1
     1     1

% creating a 2 X 2 matrix with random values
>> rand(1,2)
ans =

    0.1192    0.9398


% Create a 2x3 matrix using square bracket notation
>>> E = [1 2 3; 4 5 6];

% returns the size of the matrix
>>> size(E)
ans =

     2     3

% returns the transpose of the given matrix
>> transpose(E)
ans =

     1     4
     2     5
     3     6

```
MATLAB also provides a variety of operators for working with matrices, such as +, -, *, /, and ^. Some of them require two matrices of the same size in order to do the mathematical operations.


#### 2. Strings
A string array is a container for pieces of text. String arrays provide a set of functions for working with text as data. You can create strings using double quotes, such as str = "Work on Matlab". To convert data to [string](https://www.mathworks.com/help/matlab/ref/string.html) arrays, use the string function.





