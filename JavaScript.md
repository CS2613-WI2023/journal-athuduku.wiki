# Introduction to JavaScript 
JavaScript is a lightweight, high-level, general-purpose programming language. Python is dynamically-typed and garbage-collected. It supports multiple programming paradigms, including structured, object-oriented, and first-class functional programming. It's most well-known as a scripting language for Web pages.

<p align="center">
  <img height="250px" width="auto" src="https://sujeitoprogramador.com/wp-content/uploads/2019/08/jsjsjs.png">
</p>



# Syntax and Semantics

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

# Variables and Types
Variables are containers for storing data (storing data values).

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
4. Boolean Type - **bool**
5. Undefine Type - **undefined**
6. NullType - **null**

```javascript
# 1. Text Type
>>> let x = 'h1'
>>> console.log(typeof(x))
string

# 2. Numeric Types
>>> x = 42
>>> console.log(typeof(x))
number
>>> y = 3.14
>>> console.log(typeof(y))
number

# 3. Object Types
>>> x = [1,2,3,4]
>>> print(type(x))
<class 'list'>
>>> x = (1,2,3,4)
>>> print(type(x))
<class 'tuple'>

# 4. Mapping Types
>>> x = {'name':'James','age':24}
>>> print(type(x))
<class 'dict'>

# 5. Sets Types
>>> x = set(('James','Opel','James','Troy'))
>>> print(type(x))
<class 'set'>

# 6. Boolean Types
>>> x = False
>>> print(type(x))
<class 'bool'>
```



