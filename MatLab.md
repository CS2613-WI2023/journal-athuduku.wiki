# [Introduction To MATLAB](https://cimss.ssec.wisc.edu/wxwise/class/aos340/spr00/whatismatlab.htm)
This wiki is a reference guide for MATLAB, a high-level programming language used in scientific computing, engineering, and data analysis. This guide is designed to help users understand the basics of MATLAB syntax and semantics, variables and types, lists, functions, structures and cell arrays, data types, data type conversion, repercussions of no strict typing, shaping, and indexing arrays, implicit vs explicit looping, matrix operations, functions and function handles, toolboxes, pre-allocation, and basic machine learning.
<br/>
<br/>
MATLAB is **Multi-paradigm**. So, it can work with multiple types of programming approaches, such as Functional, Object-Oriented, and Visual. As its name contains the word Matrix, MATLAB does it's' all computing based on mathematical matrices and arrays. MATLAB's all types of variables hold data in the form of the array only, let it be an integer type, character type, or String type variable.

<p align="center">
  <a href="https://www.google.com/url?sa=i&url=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FMATLAB&psig=AOvVaw2hw7L1BJ-oVQTsvXvi1dMp&ust=1680489865554000&source=images&cd=vfe&ved=0CBAQjRxqFwoTCMCUy92Wiv4CFQAAAAAdAAAAABAE" target="_blank" cursor="pointer"><img height="250px" width="auto" src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/21/Matlab_Logo.png/800px-Matlab_Logo.png"></a>
</p>

# [Syntax and Semantics](https://www.coursera.org/lecture/matlab/syntax-and-semantics-Cu11o)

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
<br/>
<br/>
To get knowledge more about Matlab syntax and semantics, please refer to the following introductory video below.
<p align="center" border="1px solid black">
  <a href="https://www.coursera.org/lecture/matlab/syntax-and-semantics-Cu11o" target="_blank" cursor="pointer">
  <kbd><img src="https://user-images.githubusercontent.com/122243218/230217907-a9b5a763-b761-46f1-9a74-cc7a86f60de8.png" width="500px" height="300px"/></kbd>
</a>
</p>


# [Variables and Types](https://www.mathworks.com/help/simulink/ug/supported-variable-types.html)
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
There are different data types available in Matlab such as:
1. **Matrices** - Vectors and scalars are special cases.
2. **Strings** - These are really vectors of characters in Matlab.
3. **Numeric** Types - These are the Integer and floating-point data.
4. **Cell arrays** - Arrays that can contain data of varying types and sizes.
5. **Dictionaries** - Map data with keys that index values.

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
A string array is a container for pieces of text. String arrays provide a set of functions for working with text as data. You can create strings using double quotes, such as str = "Work on Matlab". Use the string function to convert data to [string](https://www.mathworks.com/help/matlab/ref/string.html) arrays.

```matlab
>>> str = Welcome to Matlab!";
>>> display(str)
str = 

    "Welcome to Matlab!"

% it returns 1 1 because in matrix it has only
% one element so its 1 X 1
>> size(str)
ans =

     1     1

>> strlength(str)
ans =

     18

```

#### 3. Numeric
**Numeric **classes in MATLAB include signed and unsigned integers, and single-precision and double-precision floating-point numbers. By default, MATLAB stores all numeric values as double-precision floating points. (You cannot change the default type and precision.)

```matlab
>>> x = 100;
>>> class(x)
ans =

    'double'
```

#### 4. Cell Arrays
A **cell array** is a data type with indexed data containers called cells, where each cell can contain any type of data. For instance,
```matlab
>>> arr = {100, "matlab", int8(20)};
>> display(arr)

arr =

  1×3 cell array

    {[100]}    {["matlab"]}    {[20]}
```
To access the contents of a cell, enclose indices in curly braces, such as c{1} to return 100 and c{3} to return 20. For more information, see [Access Data in Cell Array](https://www.mathworks.com/help/matlab/matlab_prog/access-data-in-a-cell-array.html).

#### 5. Dictionary
A **dictionary **is useful for the fast lookup of values in a larger set. A dictionary is a map that stores data as values, which can be accessed using corresponding unique keys. Each pair of keys and values is an entry.

```matlab
>>> wheels = [2 3 4];
>>> names = ["Bicycle" "Tricycle" "Car"];
>>> d = dictionary(names,wheels);
>>> d
d = 

  dictionary (string ⟼ double) with 3 entries:

    "Bicycle"  ⟼ 2
    "Tricycle" ⟼ 3
    "Car"      ⟼ 4
```
Access dictionary values by using the key as an index like a dictionary(key) which can return the value of that particular key.

# [List](https://www.mathworks.com/matlabcentral/answers/443995-how-to-create-a-list)
**Lists **in MATLAB are represented as vectors and can be created using the colon operator (:). They can be used to perform various operations such as indexing, slicing, and concatenation.
```matlab
% Example code to create and manipulate a list in MATLAB
a = 1:10;        % Creates a list from 1 to 10
b = a(3);        % Accesses the third element of the list
c = a(2:5);      % Slices the list from the second to fifth element
d = [a c];       % Concatenates two lists
disp(d);

% output
1 2 3 4 5 6 7 8 9 10 2 3 4 5
```
For more information regarding the list in Matlab, please refer to the following <a href="https://www.mathworks.com/matlabcentral/answers/443995-how-to-create-a-list">[source].</a>

# [Functions](https://www.mathworks.com/help/matlab/ref/function.html)
Functions in MATLAB are blocks of code that perform a specific task and can be called by other code. They can be either built-in functions or user-defined functions.

```matlab

display(add(4, 2));

function z = add(x,y)
       z = x + y;
end

% output
6
```
For more information regarding the functions in Matlab, please refer to the following <a href="https://www.mathworks.com/help/matlab/ref/function.html">[source].</a>

# Implicit vs Explicit Looping
In MATLAB, looping can be performed either implicitly or explicitly. Implicit looping uses built-in functions to perform operations on arrays, while explicit looping uses for or while loops to iterate over arrays.
<br/>
<br/>
Example Code:
```matlab
% Example code to demonstrate implicit and explicit looping in MATLAB
a = [1 2 3; 4 5 6; 7 8 9];
b = sum(a);             % Implicit looping using the sum function
c = zeros(3, 3);
for i = 1:3
    for j = 1:3
        c(i, j) = a(i, j) * 2;      % Explicit looping using for loops
    end
end

disp(b);
disp(c);

% Output:

12 15 18
2 4 6
8 10 12
14 16 18
```

# [Loading and Plotting the Data](https://www.tutorialspoint.com/matlab/matlab_plotting.htm)

### Loading Data
MATLAB provides several functions for loading data into the workspace, such as **load**, **importdata**, **csvread**, and **readtable**. Here are some examples:

```matlab
Copy code
% Load data from a .mat file
load('data.mat');

% Import data from a .txt file
data = importdata('data.txt');

% Read data from a .csv file
data_table = readtable('data.csv');

% Read data from a .csv file
data_table = readtable('data.csv');
data_csv = csvread('data.csv')
```

### Plotting
MATLAB provides a variety of functions for creating different types of plots, such as **plot**, **scatter**, **bar**, and more. Here are some examples:

```matlab
% Create a line plot
xPlot = [1 2 3 4 5 6]
yPlot = [4 2 1 6 3 5]
plot(xPlot, yPlot);

% Create a scatter plot
xScatter = rand(100, 1);
yScatter = rand(100, 1);
scatter(xScatter , yScatter );

% Create a bar chart
xBar = [1 2 3 4 5];
yBar = [10 7 4 6 8];
bar(xBar , yBar );

```

Here is the output for the three graphs in order:
<p>
<img src = "https://user-images.githubusercontent.com/122243218/229336480-f4561219-3586-4668-bc6d-ec0e8a3fc5f2.png" width="400px" height="400px" margin="0 auto"/>
<img src = "https://user-images.githubusercontent.com/122243218/229336569-34d9437b-d477-4491-92f6-acda324cfd39.png" width="400px" height="400px" margin="0 auto"/>
<img src = "https://user-images.githubusercontent.com/122243218/229336629-7d964202-b1cb-4e1b-ad02-fb322fc1a07d.png" width="400px" height="400px" margin="0 auto"/>
</p>

Some tips to make the graph look more professional is by adding some given below:
- title
- legend
- xlabel
- ylabel
- color

Here's the sample code which has these features to implement on a line graph and also two graphs in one figure.
```matlab
xQ = [1 2 3 4 5 6];
yQ = power(xQ,2);

xP = [1 2 3 4 5 6];
yP = power(xP,3);

title('Graph for quadratic and ploynomial function');

% graph for quadratic
% '-bs' represents that solid, blue, and squared
plot(xQ,yQ,'-bs');
hold on;

%graph for polynomial
% '-ks' represents that solid, black, and squared
plot(xP,yP,'-ks');

xlabel('x axis');
ylabel('y axis');
legend('Quadratic','Polynomial','Location','northeast');
```

<p align="center">
<img src = "https://user-images.githubusercontent.com/122243218/230212734-d7389fcd-7ffd-48a6-b6ea-30ae93d574d1.png" width="400px" height="400px" margin="0 auto"/>
</p>

For more information regarding plotting the graph please refer the following [[souce]](https://www.mathworks.com/help/matlab/creating_plots/add-title-axis-labels-and-legend-to-graph.html).

# [Pros and Cons of Using Matlab](https://www.rfwireless-world.com/Terminology/Advantages-and-Disadvantages-of-MATLAB.html)
Matlab has both advantages and disadvantages when building software applications. But it has greater advantages and many frameworks to make data analysis easier compared to the regular process.
<br/>
<br/>
Some of the pros and cons are:
| Advantages | Disadvantages |
| ------------- | ------------- |
|  It is easy to use due to its command line interface and file-oriented structure. | MATLAB is interpreted language and hence it takes more time to execute than other compiled languages such as C, C++.  |
| Errors are easier to fix as it is interpreted language.  | It requires fast computer with sufficient amount of memory. This adds to the cost for individuals willing to use it for programming. |
| Matrix operations are easier and quick to perform. MATLAB can handle and manipulate large data sets. Hence it is used to develop and code many of algorithms quickly.  | It is not free and hence users need to obtain licensed version from MathWorks, Inc. |
<br/>
<br/>
For more information regarding the advantages and disadvantages of Matlab refer to <a href="https://www.rfwireless-world.com/Terminology/Advantages-and-Disadvantages-of-MATLAB.html">[source].</a>

# Conclusion
MATLAB is a powerful tool for numerical computing, data analysis, and visualization. It provides a wide range of functions and tools for various tasks, from basic matrix operations to advanced machine learning. Understanding the concepts of syntax, semantics, variables, types, functions, structures, cell arrays, data types, data type conversion, and other related topics is essential for the effective use of MATLAB. With practice and experimentation, MATLAB can be a valuable tool for researchers, engineers, and scientists.