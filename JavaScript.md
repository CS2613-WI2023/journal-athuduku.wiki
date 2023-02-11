# [Introduction To JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) 
JavaScript is a lightweight, high-level, general-purpose programming language. Python is dynamically-typed and garbage-collected. It supports multiple programming paradigms, including structured, object-oriented, and first-class functional programming. It's most well-known as a scripting language for Web pages.

<p align="center">
  <img height="250px" width="auto" src="https://sujeitoprogramador.com/wp-content/uploads/2019/08/jsjsjs.png">
</p>



# [Syntax and Semantics](https://danielpuiatti.com/javascript-basics-syntax-semantics-and-best-practices/)

### Syntax
The syntax of a programming language refers to the order in which different elements are combined to form valid expressions. The rules also define how JavaScript code will be written and interpreted.

An example of a syntax rule for programming is the assignment statement:
* The **console.log()** is a reserved keyword; we must pass the variable inside it to print the value.
```javascript
console.log(expression) // it prints in the console saying the expression
 ```
### Semantics
JavaScript uses emphasizes the meaning of a program, which uses dynamic semantics means that its variable is a dynamic object and we don’t have to specify its data type while initializing the variable.

For example:
1. The general form of a **WHILE** loop in python. For the semantics, it keeps on running inside the statement until the Boolean expression is False.
```javascript
while(<boolean expression>){
  <statement>
}
 ```
**Note:** It is mainly used if we don’t know how many times we should run this or until it has not met the Boolean expression.
 
2. The general form of a For loop in python. For the semantics, it keeps on running inside the statement until the Boolean expression is False.

```javascript
for(int i=0;i<10;i++){
  <statement>
}
 ```
 **Note:** It is mainly used if we know how many times we should run this.

# [Variables and Types](https://eloquentjavascript.net/01_values.html)
Variables are containers for storing data (storing data values). It can be called anywhere inside the program to make transfer the data or access it.

### Declaring and Assigning Variable
There are numerous ways to declare the variable in JavaScript, they are:
1. **var**  - global scope and values can be reassigned
2. **let**  - local scope and values can be reassigned
3. **const**- local scope, but the value cannot be reassigned

Variables hold values. In JavaScript, variables do not require forward declaration; you only need to provide a variable name and assign it some value.

```javascript
const firstName = 'Jenny'
let lastName;
lastName = 'James';
var middleName = 'Keith';
let p = 1.1
const q = 2
let r = 1/2
var z = 'James'
```

### Data Types

There are different data types available in JavaScript such as:
1. Text Type - **string**
2. Numeric Types - **number**
3. Object Types - **list, dictionary**
4. Boolean Type - **boolean**
5. Undefine Type - **undefined**
6. Null Type - **null**

```javascript
# 1. Text Type
>>> let x = 'h1';
>>> console.log(typeof(x));
string

# 2. Numeric Types
>>> var x = 42;
>>> console.log(typeof(x));
number
>>> let y = 3.14;
>>> console.log(typeof(y));
number

# 3. Object Types
>>> let x = [1,2,3,4];
>>> console.log(typeof(x))
object
>>> let x = {'name':'James','age':24};
>>> console.log(typeof(x));
object

# 4. Boolean Types
>>> let x = False;
>>> console.log(typeof(x));
boolean

# 5. Undefined Type
>>> let x;
>>> console.log(typeof(x));
undefined

# 6. Undefined Type
>>> let x = null;
>>> console.log(x);
null
>>> console.log(typeof(x));
object
```

# [Functions](https://eloquentjavascript.net/03_functions.html)
A function is a block of code which only runs when it is called.
You can pass data, known as parameters, into a function.
A function can return data as a result.

### Creating a Function
In JavaScript a function is defined by the keyword **function**.
It's also similar to the method in other programming languages.

There are three ways to define a function:

1. Using the function keyword:
```javascript
function first_function(){
  console.log('Hello this function is called');
}
first_function() # calling function
```

2. Using the variable and function keyword:
```javascript
const first_function = function(){
  console.log('Hello this function is called');
}
first_function() # calling function
```

3. Using the variable with arrow function:
```javascript
const first_function = () => {
  console.log('Hello this function is called');
}
first_function() # calling function
```
# [Classes and Objects](https://eloquentjavascript.net/06_object.html)
JavaScript is an object-oriented programming language.
Almost everything in JavaScript is an object, with its properties and methods.
A Class is like an object constructor or a "blueprint" for creating objects.

### Creating a Class
In python, the class is defined by the keyword **class** and have always a method name **constructor()** in it for assigning the data values to the class.
<br/>Example:
```javascript
class Animal{
  constructor(name,age){
    this.name = name;
    this.age = age;
  }
}


