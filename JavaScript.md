# [Introduction To JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) 
JavaScript is a lightweight, high-level, general-purpose programming language. JavaScript is dynamically typed and garbage-collected. It supports multiple programming paradigms, including structured, object-oriented, and first-class functional programming. It's most well-known as a scripting language for Web pages.

<p align="center">
  <a href="https://www.geekboots.com/story/importance-of-javascript-in-web-development" target="_blank" cursor="pointer"><img height="250px" width="auto" src="https://sujeitoprogramador.com/wp-content/uploads/2019/08/jsjsjs.png"></a>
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
JavaScript uses the meaning of a program, which uses dynamic semantics means that its variable is a dynamic object. We don’t have to specify its data type while initializing the variable.

For example:
1. The general form of a **WHILE** loop in JavaScript. For the semantics, it keeps on running inside the statement until the Boolean expression is False.
```javascript
while(<boolean expression>){
  <statement>
}
 ```
**Note:** It is mainly used if we don’t know how often we should run this or until it has not met the Boolean expression.
 
2. The general form of a **FOR** loop in JavaScript. For the semantics, it keeps running inside the statement until the Boolean expression is False.

```javascript
for(let i=0;i<10;i++){
  <statement>
}
 ```
 **Note:** It is mainly used if we know how many times we should run this.

# [Variables and Types](https://eloquentjavascript.net/01_values.html)
Variables are containers for storing data (storing data values). It can be called anywhere inside the program to transfer the data or access it.

### Declaring and Assigning Variable
Like many other programming languages, JavaScript has variables. Variables can be thought of as named containers. You can place data into these containers and then refer to the data simply by naming the container. For more details about variables refer [[source](https://www.javatpoint.com/javascript-variable)].
<br/>
<br/>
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
To be able to operate on variables, it is important to know something about the type. The computer easily understands the type of data by using its data type. For more details about data types refer [[source](https://www.programiz.com/javascript/data-types)].
<br/>
<br/>
There are different data types available in JavaScript such as:
1. Text Type - **string**
2. Numeric Types - **number**
3. Object Types - **array, dictionary**
4. Boolean Type - **boolean**
5. Undefine Type - **undefined**
6. Null Type - **null**

```javascript
// 1. Text Type
>>> let x = 'h1';
>>> console.log(typeof(x));
string

// 2. Numeric Types
>>> var x = 42;
>>> console.log(typeof(x));
number
>>> let y = 3.14;
>>> console.log(typeof(y));
number

// 3. Object Types
>>> let x = [1,2,3,4];
>>> console.log(typeof(x))
object
>>> let x = {'name':'James','age':24};
>>> console.log(typeof(x));
object

// 4. Boolean Types
>>> let x = False;
>>> console.log(typeof(x));
boolean

# 5. Undefined Type
>>> let x;
>>> console.log(typeof(x));
undefined

// 6. Undefined Type
>>> let x = null;
>>> console.log(x);
null
>>> console.log(typeof(x));
object
```

# [Functions](https://eloquentjavascript.net/03_functions.html)
A function is a block of code that only runs when it is called.
You can pass data, known as parameters, into a function.
A function can return data as a result.

### Creating a Function
In JavaScript, a function is defined by the keyword **function**.
It's also similar to the method in other programming languages.
<br/>
<br/>
There are two types of functions:
- Asynchronous function
- Synchronous function

#### Asynchronous function
It's the function it returns **promises** once the task is completed. The promises must be captured to access the promise data. The keyword **async** is used to make the function asynchronous, and it says that the function will return a promise. For more details about the working process of Async programming refer [[source](https://trailhead.salesforce.com/content/learn/modules/asynchronous_apex/async_apex_introduction#:~:text=An%20asynchronous%20process%20is%20a,for%20the%20task%20to%20finish.)]. 

```javascript
async function func(){
  return 1;
}

// to access it
func().then((data)=>}{
  console.log(data); // gets the data 1 from the function.
})

```


#### Synchronous Function
The synchronous function is that it runs in sequence order and more reliable in that it gets the data from the function for transferring a large amount of data. For more details about sync programming refer [[source](https://eloquentjavascript.net/03_functions.html)].
<br/>
<br/>
There are three ways to define a function:

1. Using the **function** keyword:
```javascript
function first_function(){
  console.log('Hello this function is called);
}
first_function() // calling function
```

2. Using the **variable** and **function** keyword:
```javascript
const first_function = function(){
  console.log('Hello this function is called);
}
first_function() // calling function
```

3. Using the **variable** with **arrow** function:
```javascript
const first_function = () => {
  console.log('Hello this function is called);
}
first_function() // calling function
```

# [Asynchronous Programming](https://javascript.info/async-await)
The term **Asynchronous** is when two or more processes happening at the same time. The below image shows the working of Asynchronous programming. The main difference between Synchronous and Asynchronous programming is that
- In **synchronous** programming, the tasks happen in order, the current task must be completed before moving to the next task which means the next task has to wait until the previous task gets finished.
- In **asynchronous** programming tasks are executed in any order, and it will not wait for the current task to get completed, but goes to the next task. Every task starts its operations at the same time and completes the program with each task's promises.
<p align="center"><img width="400px" src="https://www.baeldung.com/wp-content/uploads/sites/4/2020/07/sync.png"/></p>
The async function declaration declares an async function where the await keyword is permitted within the function body. The async and await keywords enable asynchronous, promise-based behavior to be written in a cleaner style, avoiding the need to explicitly configure promise chains. For more details about the working process of Async programming read [<a href="https://trailhead.salesforce.com/content/learn/modules/asynchronous_apex/async_apex_introduction#:~:text=An%20asynchronous%20process%20is%20a,for%20the%20task%20to%20finish">source</a>].

#### Promises
The **Promise** object represents the eventual completion or not completions during the run time of the asynchronous process and its resulting value. For more information about promises read [[source](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)].
<br/>
<br/>
A Promise is in one of these states:
- Pending - The promise is not fulfilled nor rejected
- Fulfilled - The promise is completed without any error.
- Rejected - The promise is not completed and also it got an error.


The **Promise** is created using the two keywords **resolve** and **reject**. 
<br/>
- **resolve**- if the job is finished successfully, with result value.
- **reject(error)** — if an error has occurred, error is the error object. 
- **setTimeOut()** - its a dealing method which delays the process with specified time.

The syntax for creating a promise is the code given below.
```javascript
let promise = new Promise(function(resolve,reject)=>{
  setTimeout(()=>resolve("done"),1000); // one it get finishes it return "done"
})
```
To summarize, the executor should perform a job (usually something that takes time) and then call resolve or reject to change the state of the corresponding promise object.



# [Arrays](https://www.w3schools.com/jsref/jsref_obj_array.asp)
The array is used to store multiple items in a single variable.
The array is one of 3 built-in data types objects in JavaScript used to store collections of data types such as Object, Array (List), and Function. For more information about array read [[source](https://www.w3schools.com/js/js_array_methods.asp)].
<br/>
<br/>
Lists are created using square brackets:
```javascript
let nameList = ['James','Trish','Opel'];
console.log(nameList); // prints ['James','Trish','Opel']
```
### Methods in Array
Some methods in the array can be useful when accessing and manipulating the data easier than doing it manually. Some of them are length, push(), pop(), shift(), etc..

1. **length** - Length methods return the no of data in the list.
```javascript 
let nameList = ['James', 'Trish', 'Opel'];
console.log(nameList.length); // prints 3
```

2. **push()** - Add the data to the end of the list, and returns the new length.
```javascript 
let num = [1,2,3,4]
num.push(5)
console.log(num) // prints 5
```

3. **pop()** - Remove the data from the end of the list, and returns the removed data.
```javascript 
let list = ['front', 'middle', 'end'];
console.log(list.pop()); // prints 'end'
console.log(list); // prints ['front',' middle']
``` 

4. **shift()** - Removes the first element in the array, and returns the removed data.
```javascript 
let list = [5,4,3,2,1];
console.log(list.shift()); // prints 5
console.log(list); // prints [4,3,2,1]
``` 

5. **sort()** - Sorts the element of an array.
```javascript 
let list = [5,4,3,2,1];
list.sort();
console.log(list); // prints [1,2,3,4,5]
``` 

6. **slice()** - Selects a part of an array, and returns a sliced version of that array.
```javascript
let elements = [1,2,3];
console.log(elements.slice(0,2)); // prints [1,2]
```
# [Object Type](https://pietschsoft.com/post/2015/09/05/javascript-basics-how-to-create-a-dictionary-with-keyvalue-pairs)
This object can store collections of data with different data types using (key/value pair) objects. It's also called a Dictionary or HashMap in other programming languages. 

### Creating and accessing Dictionary
Its object is often called a dictionary in short it means that it can keep collections of data like a dictionary but in the form of key/value pairs. The following code is shown below for creating the dictionary.

#### Creating new Object
To create an object we can use **Object** class or by using the symbol **{ }**, by using this method creates an empty object with no data.
```javascript
var dict = new Object();
// or another way
var dict = {};
```
#### Add element to the Object
In objects, it must have the key to store data, and that key must be unique for each data otherwise it will be getting replaced with the new data. We can start adding items to the dictionary with its key. The following code is shown below for adding the element to the dictionary. For more information about Object read [[source](https://www.w3schools.com/js/js_objects.asp)].
```javascript
const car = {};
car['Company'] = 'Toyota';
car['Model'] = 'Highlander';
car['Year'] = 2020;

console.log(car);
// output: { Company: 1, Model: 'Highlander', Year: 2020 }
````
#### Accessing Object Properties
In order to access the data from the dictionary we can, we should use the key to get the data from that key location. There are two way to access it such as:
1. Using the **dot operator**.
```javascript
objectName.keyName
```
2. Using the **array conventions**.
```javascript
objectName['key']
```

These objects are so helpful when the data has a list of items with different data types. And, this is used to render the websites, and also its data is easily changeable by locating its key name.


# [Classes and Objects](https://eloquentjavascript.net/06_object.html)
JavaScript is an object-oriented programming language.
Almost everything in JavaScript is an object, with its properties and methods.
A Class is like an object constructor or a "blueprint" for creating objects.

### Creating a Class
In JavaScript, the class is defined by the keyword **class** and have always a method name **constructor()** in it for assigning the data values to the class.
<br/>
#### Syntax
```javascript
class ClassName{
  constructor(){
    <body>
  }
}
```
For example, we can create a class called **Animal** which can have variables name and age, and has some getter and setter methods.
```javascript
class Animal{
  constructor(name,age){
    this.name = name;
    this.age = age;
  }

  // getter
  get getName(){
    return this.name;
  }
  get getAge(){
    return this.age;
  }

  // setter
  set setName(nameIn){
    this.name = nameIn;
  }
  set setAge(ageIn){
    this.age = ageIn;
  }
}

// creating object for the class
let animalDog = new Animal("Dog",6);
let animalCat = new Animal("Cat",4);

console.log(animalDog.getName()); // prints Dog
console.log(animalCat.getAge()); // prints 4
```
**Note:** Getter and Setter are the methods that can help to access and manipulate the data inside the class after creating an object of that class.

The **constructor()** is a built-in function it is always called whenever we create an object instance for the class. So this class has a constructor which can set values inside the class and can be accessed easily by the functions. 
<br/>
The **this** keyword is used to represent an instance of the given class which means that only the attributes and methods present inside the class can be accessible.

### Inheriting a Class
Inheritance allows us to define a class that inherits all the methods and properties from another class. For more information about inheritance read [[source](https://www.w3schools.com/js/js_class_inheritance.asp)]
<br/>
<br/>
**Parent class** is the class being inherited from, also called a base class.
<br/>
**Child class** is the class that inherits from another class, also called derived class.

#### Syntax
```javascript
class childClass extends ParentClass{
  <body>
}
```

#### Parent Class
Any class can be a parent class, so the syntax is the same as creating any other class:
```javascript
class Animal{
 constructor(name,age){
   this.name = name;
   this.age = age;
  }
}
```

#### Child Class
To create a class that inherits the functionality from another class, just write the **extends** keyword for the child class.

```javascript
// Dog Class
class Dog extends Animal{
  constructor(self,name,age){
   super(name,age);
   this.speak = "Bow Bow!";
  }
}

// Cat Class
class Dog extends Animal:
  constructor(self,name,age){
   super(name);
   this.speak = "Meow Meow!";
  }
}
```
**Note:** By using the **super()** function, it can be used to call parent constructor, variables, methods, and also functions. We do not have to use the name of the parent element to call the methods, constructor, and variables, it will be automatically inherited from the parent class.

# [Jest Testing](https://zetcode.com/javascript/jest/)

### About
Unit testing is a method for testing software that looks at the smallest testable pieces of code, called units, which are tested for correct operation. By doing testing, we can verify that each part of the code, including helper functions that may not be exposed to the user, works correctly and as intended. For more information about Jest refer [[source](https://zetcode.com/javascript/jest/)]
<br/>
<br/>
The **expect** function gives us to validate whether the function works properly or not. There are different things to evaluate the result and expected, such as **toBe**, **toBeFalsy**, or **toEqual**. 

### Setting Up
Before we test the program, we have to start downloading the module Jest using the Node application.
<br/><br/>
First, we need to install Jest.
```javascript
>>> $ npm init -y
```
Then, we need to initiate a new Node application.
```javascript
>>> $ npm i --dev jest
```
Then, we have to install the Jest module.
```javascript
>>> $ npm i -g jsonserver
>>> $ npm i axios
```

### Syntax
The syntax for testing the program by Jest module. is that:
```javascript
test("adding",()=>{
  expect((1+2).toBe(5));
})

// console test passed
```

# [Handling Files](https://www.tutorialspoint.com/how-to-read-and-write-a-file-using-javascript)
### About
To handle different types of files, it has different sets of rules and syntax. This file handling helps to create, read, write, update, and delete.
<br/>
<br/>
**Note:** we have to access the files from the system through a NodeJS module called **fs (file system)** for file handling.

### Opening a file
The method **fs.open()** will take two arguments file path and file mode.
<br/> 
The file **path** is where the file is located. 
<br/>
The argument **mode** is used to open the file in different modes like reading, writing, and appending.

There are different modes to open a file in JavaScript<br/>
1. **r** - Open a file for reading. (default if not specified)
2. **w** - Open a file for writing. Creates a new file if it does not exist or overrides if the file exists 
3. **a**	- Open a file for appending at the end of the file without truncating it. Creates a new file if it does not exist.
4. **+**	- Open a file for updating (reading and writing)

The syntax for opening the file is that we must import fs from the NodeJS module.
```javascript
const fs = require("fs");
fs.openFile("file.txt","w",(err,file)=>{
  if(err) throw err;
  console.log(file);
})
```

### Writing into the File
The method **fs.writeFile()** for asynchronous and **fs.writeFileSync()** for synchronous, and are used to write the content to the file. If the file doesn't exist in the given path, then it will create a new one. 
<br/>
<br/>
The syntax for writing the content to a file is that:

#### Asynchronous File Writer
```javascript
const fs = require("fs");
const data = "This data will be written into the file".

fs.writeFile("file.txt",data,(err)=>{
  if(err) throw err;
  console.log("The data has been written!");
})
```
#### Synchronous File Writer
```javascript
const fs = require("fs");
const data = "This data will be written into the file".

fs.writeFileSync("file.txt",data);
```

### Reading from the File
The method **fs.readFile()** for asynchronous and **fs.readFileSync()** is for synchronous, and both are used to read the content from a file. It will throw an error if the file doesn’t exist in the given path. 
<br/>
<br/>
The syntax for reading the contents from a file is that:

#### Asynchronous File Reader
```javascript
const fs = require("fs");

fs.readFile("file.txt",(err,data)=>{
  if(err) throw err;
  console.log(data.toString());
})
```

#### Synchronous File Writer
```javascript
const fs = require("fs");

const data = fs.readFileSync("file.txt","utf8");
```

### Closing File
When we are done performing operations on the file, we need to close the file properly.
<br/>
Closing a file will free up the resources by exiting away from the file. It is done using the **fs.close()** method in JavaScript. For example,
```javascript
# open a file
const fs = require("fs");

let opened = fs.openSync("file.txt");

fs.close(opened,(err)=>{
  if(err){ console.log(err); }
  else { console.log("file has been closed"); }
})
```

# [Applications of JavaScript programming](https://www.bairesdev.com/javascript/common-uses/)
JavaScript is mainly used for web and application development, as a tool for making web pages interactive for the user. Some of the applications of using this language are that
1. Web development
2. Mobile Applications
3. Game development
4. Web servers
And, for more information reading the application of Vanilla JS refer [[source](https://www.bairesdev.com/javascript/common-uses/)]
<br/>
Some of the most popular websites made using JavaScript are [<a href="https://www.lighthouselabs.ca/en/blog/10-popular-websites-built-using-javascript">source</a>]:

<div align="center">
<br/>
<img width="100px" height="100px" color="white" src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Google_%22G%22_Logo.svg/768px-Google_%22G%22_Logo.svg.png"/>
<img width="100px" height="100px" color="white" src="https://cdn-icons-png.flaticon.com/512/124/124010.png">
<img width="110px" height="100px" color="white" src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4f/Twitter-logo.svg/2491px-Twitter-logo.svg.png">
<img width="100px" height="100px" color="white" src="https://cdn-icons-png.flaticon.com/512/174/174857.png">
</div>

# [Frameworks in JavaScript](https://hackr.io/blog/best-javascript-frameworks)
The JS frameworks are collections of JavaScript code libraries that are pre-written JS code to use for routine programming tasks and frameworks for building up software products.
<br/>
<br/>
Some JavaScript frameworks are:
1. Angular JS
2. React JS
3. Vue JS
4. Next JS
5. JQuery

# [Pros and Cons of Using JavaScript](https://www.tutorialspoint.com/advantages-and-disadvantages-of-javascript)
JavaScript has both advantages and disadvantages when building software applications. But it has greater advantages and also has many frameworks to make web development easier as compared to the regular process.
<br/>
<br/>
Some of the pros and cons are:
| Advantages | Disadvantages |
| ------------- | ------------- |
|  **Simple:** The structuring is easy for understanding. Additionally, it is very doable to implement and produce web applications using JS. | **Debug:** Although some HTML editors allow for debugging, it is never shown in the browser while rendering, and is quite complex to identify some errors.  |
| **Fast speed:** JavaScript is executed on the client side that’s why it is very fast.  | **Stop Render:** One error in JavaScript code can stop the whole website to render.  |
| **Popularity:** JavaScript is a very popular web language because it is used everywhere on the web.  | **No Multiple Inheritance:** JavaScript only supports single inheritance and does not support multiple inheritances.|
<br/>
<br/>
For more information regarding the advantages and disadvantages of JS refer to <a href="https://www.tutorialspoint.com/advantages-and-disadvantages-of-javascript">[source].</a>

# Conclusion
Therefore JavaScript is widely used by many developers as its easier in terms of writing code and has shorter syntax as compared to other object-oriented languages.
<br/>
<br/>
There are too many advantages such as:
- Large developer community - JavaScript is the most used language in the world for web designing.
- Extensive libraries - JavaScript offers a wide variety of libraries that can make programming easier.
