# [Introduction To Racket](https://en.wikipedia.org/wiki/Racket_(programming_language)) 
Racket is a modern functional programming language, which emphasizes the definition of function to use. It supports multiple programming paradigms, including structured, object-oriented, logic, and first-class functional programming. Its family is **Lisp** or **Scheme**, an acronym for list processing, is a function language for manipulating data strings. 

<p align="center">
  <img height="250px" width="auto" src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c1/Racket-logo.svg/1200px-Racket-logo.svg.png"></a>
</p>

# [Syntax and Semantics](https://learnxinyminutes.com/docs/racket/)

### Syntax
The syntax of a programming language refers to the order in which different elements are combined to form valid expressions. The rules also define how Racket code will be written and interpreted.

An example of a syntax rule for programming is the assignment statement:
* The **(print expression)** or **(display expression)** is a reserved keyword; we must pass the variable inside it to print the expression.
```racket
(print expression) ;; it prints in the console saying the expression

(define (myFunc x y z)
  (printf "The formatted ~a for values ~s: ~v" x y z)
)
 ```
### Semantics
Racket uses the meaning of a program, which uses dynamic semantics means that its variable is a dynamic object. We don’t have to specify its data type while initializing the variable.

For example:
1. The general form of a **WHILE** loop in Racket. For the semantics, it keeps on running inside the statement until the Boolean expression is False.
```racket
(let ([i 0])
  (while (< i  10)
    (displayln i)
    (set! i (add1 i))))
 ```
**Note:** It is mainly used if we don’t know how often we should run this or until it has not met the Boolean expression.
 
2. The general form of a **FOR** loop in Racket. For the semantics, it keeps running inside the statement until the Boolean expression is False.

```racket
(for ([i 10])
  (printf "i=~a\n" i))
 ```
 **Note:** It is mainly used if we know how many times we should run this.

# [Variables and Types](https://learnxinyminutes.com/docs/racket/)
Variables are containers for storing data (storing data values). It can be called anywhere inside the program to transfer the data or access it.

### Declaring and Assigning Variable
Like many other programming languages, Racket has variables. Variables can be thought of as named containers. You can place data into these containers and then refer to the data simply by naming the container, but a variable name can use any character except: ()[]{}",'`;#|\. <br/>For more details about variables refer [[source](https://learnxinyminutes.com/docs/racket/)].
<br/>
<br/>
The ways to declare the variable in Racket is using a keyword called **define**.

Variables hold values. In JavaScript, variables do not require forward declaration; you only need to provide a variable name and assign it some value.

```racket
;; the var variable assigned with a value 5
(define var 10) 
```

### Data Types
To be able to operate on variables, it is important to know something about the type. The computer easily understands the type of data by using its data type. For more details about data types refer [[source](https://docs.racket-lang.org/guide/datatypes.html)].
<br/>
<br/>
There are some built-in data types available in Racket such as:
1. **String**
2. **Numbers**
3. **Boolean**
4. **Lists**
5. **Symbol**

The syntax of each built-in data types is shown below:
```racket
;; 1. Strings
>>> (define str "This is a string")
>>> (display str)
this is a string

;; 2. Numbers
>>> (define x 42)
>>> (define y 5)
>>> (display (+ x y))
47

;; 3. Boolean
>>> (integer? 42)
#t
>>> (and (integer? 1) (string? 42))
#f

;; 4. Pairs and Lists

;; Pair - The ' and . is represents the pair it 
;; has only two element on each cons.
>>> (cons 1 2)
'(1 . 2)
>>> (cons (cons 1 2) 3)
'((1 . 2) . 3)

;; List - For the Lists we simply create cons till null 
;; and it has only this ' followed by pair of parenthesis.
>>> (cons 1 (cons 2 (cons 3 (cons 4 null))))
'(1 2 3 4)

;; 5. Symbols
;; represents using quote '
>>> (symbol? 'sym)
#t
```

# [Variable Definitions](https://docs.racket-lang.org/guide/syntax-overview.html)
One form of definition binds a name (or identifier) to a value (perhaps specified by an expression); the name can then be used in subsequent expressions.

Another form of definition creates user-defined functions. The name of the function is put in parentheses with the names of its parameters, and this is followed by a single body expression representing the computation. We apply a user-defined function the same way we apply a pre-defined function

### Creating a Function
In Racket, a function is defined by the keyword **define**.
<br/>
<br/>
There are two types of functions:
- Anonymous function
- Normal function

#### Normal function
If a function is created with **define**, it uses an identifier for its name which ic called user defined normal function. For more details about the working process of functions in racket programming refer [[source](https://docs.racket-lang.org/guide/syntax-overview.html)]. 

```racket
(define (add x y)
  (+ x y))
(add 1 3)
;; returns 4
```


#### Anonymous Function
A func­tion can also be created without a name (that is, as an [anony­mous func­tion](https://beautifulracket.com/appendix/glossary.html#anonymous-function)) using [lambda](http://docs.racket-lang.org/reference/lambda.html#(form._((lib._racket/private/base..rkt)._lambda))), which can be spelled [λ](http://docs.racket-lang.org/reference/lambda.html#(form._((lib._racket/private/base..rkt)._~ce~bb))). A lambda expres­sion can appear anywhere that a func­tion name is allowed: For more details about anonymous programming refer [[source](https://docs.racket-lang.org/guide/syntax-overview.html)].

```racket
((lambda (x y)
  (+ x y)) 1 3)
;; returns 4
```
A lambda expres­sion can also be bound (assigned) to an iden­ti­fier. The two defi­n­i­tions below are equiv­a­lent (in fact, under the hood, Racket rewrites the first style of define in the lambda style):

```racket
(define lambda-plus (lambda (x y) (+ x y)))
(lambda-plus 1 3)
;; returns 4
```

# [Conditionals and Logical Operators]
The and form calculates the logical “and” of 0 or more boolean expressions: (and <test1> <test2> ...) returns #t just when all of the tests evaluate to true, and #f otherwise. The or form is similar to and, except it evaluates logical “or”: (or <test1> <test2> ...) returns #t if 1, or more, of the tests evaluate to true, and #f otherwise.

For example:
```racket
;; both are true
>>> (and (< 2 3) (> 4 3 ))
#t

;; it has at least one is true
>>> (or (< 2 3) (< 4 3))
#t
```
### If-Then Form
Conditionals are used to make decisions in programs. The **if** form is like an if-then-else statement in other languages, and it always has this format:

```racket
(if <cond> <true-result>
  <false-result>)
```
<cond> is an expression that evaluates to #t (true) or #f (false). If <cond> is #t, then <true-result> is evaluated; otherwise, <false-result> is evaluated.

### Conditional Form (cond)
The most general conditional form we will look at is cond. A cond form is similar to if-else-if structures in other languages. The only thing is difference it that each conditions result is placed inside list form and overall it has the keyword **cond** to evaluate specific list conditions. For example:

```racket
(define (sign n)
  (cond [(not (number? n)) "not a number"]
        [(< n 0) "negative"]
        [(> n 0) "positive"]
        [else "zero"]

(sign 10) ;; results positive
```

# [Pairs and Lists](https://learnxinyminutes.com/docs/racket/)
In Racket the lists are linked list data structure where at the end of the list it has to be null or '() to know its the end. For more information about list and pair read [[source](https://learnxinyminutes.com/docs/racket/)].
<br/>

### Pairs
A pairs is the combination of exactly two values. The first element is accessed using **car** and the second element is accessed by **cdr**. Pairs are not mutable.

```racket
;; Pair - The ' and . is represents the pair it 
;; has only two element on each cons.
>>> (cons 1 2)
'(1 . 2)
>>> (cons (cons 1 2) 3)
'((1 . 2) . 3)
```

### List
Racket has good built-in support for singly-linked lists and a list is recursively defined: it is either the constant [null](https://download.racket-lang.org/releases/5.92/doc/reference/pairs.html#%28def._%28%28quote._~23~25kernel%29._null%29%29), or it is a pair whose second value is a list. It can be created manually by adding cons on each element, but also using the function called **list**. Since list is a function, it can be useful in cases where you want to evaluate expressions before putting them into a list.

```racket
;; List - For the Lists we simply create cons till null 
;; and it has only this ' followed by pair of parenthesis.
>>> (cons 1 (cons 2 (cons 3 (cons 4 null))))
'(1 2 3 4)

;; Using the list function
>>> (list 1 2 3 4)
'(1 2 3 4)

;; for evaluating expression using list
>>> (list (+ 1 2) (* 3 4) (- 5 6))
'(3 12 -1)
```

# Recursion
Recusrion is a term which refers to calling by itself. The Racket the function work based on the concept of recusrion whenever it has a list or collection of items to process, also with loops for traversing the items.

For example finding a list length can be implemented using recursion like this:
```racket
(define (len list)
  (cond
    [(null? list) 0]
    [else (+ 1 (len (rest list))]))
(len '(1 2 3 4 5)) ;; returns 5
```

# [Handling Files](https://www-old.cs.utah.edu/plt/popl16/doc/reference/file-ports.html)
### About
To handle different types of files, it has different sets of rules and syntax. This file handling helps to read, write and ports.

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