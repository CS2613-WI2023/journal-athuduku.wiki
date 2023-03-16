# [Introduction To Racket](https://en.wikipedia.org/wiki/Racket_(programming_language)) 
Racket is a modern functional programming language, which emphasizes the definition of the function to use. It supports multiple programming paradigms, including structured, object-oriented, logic, and first-class functional programming. Its family is **Lisp** or **Scheme**, an acronym for list processing, which is a functional language for manipulating data strings. 
<br/>
<br/>
<p align="center">
  <img height="250px" width="auto" src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c1/Racket-logo.svg/1200px-Racket-logo.svg.png"></a>
</p>

# [Getting Started](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/Basics.html#%28part._.Getting_started%29)
Racket is actually a family of languages, and we must specify DrRacket which one to use. Use the Choose Language menu item in the Languages menu to bring up the language-choice dialog, and click the first radio button, labeled "The Racket Language". This will put the following line at the top of the Definitions window:

```racket
#lang racket
```

DrRacket will remember your choice. The above line should remain the first line of the Racket programs you write while working with this document. I'm afraid I won't include it in subsequent examples.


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
 **Note:** It is mainly used if we know how often we should run this.

# [Variables and Types](https://learnxinyminutes.com/docs/racket/)
Variables are containers for storing data (storing data values). It can be called anywhere inside the program to transfer or access the data.

### Declaring and Assigning Variable
Like many other programming languages, Racket has variables. Variables can be thought of as named containers. You can place data into these containers and then refer to the data simply by naming the container, but a variable name can use any character except:
```racket
 ()[]{}",'`;#|\
```
For more details about variables refer [[source](https://learnxinyminutes.com/docs/racket/)].
<br/>
<br/>
The way to declare the variable in Racket is by using a keyword called **define** or **let**.

Variables hold values. In Racket, variables do not require forward declaration; you only need to provide a variable name and assign it some value.

```racket
;; the var variable assigned with a value of 5
(define var 10) 
(let num 94)
```

### Data Types
To be able to operate on variables, it is important to know something about the type. The computer easily understands the type of data by using its data type.
<br/>
<br/>
There are some built-in data types available in Racket such as:
1. **String**
2. **Numbers**
3. **Boolean**
4. **Lists**
5. **Symbol**

The syntax of each built-in data type is shown below:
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

;; Pair - The ' and . represent the pair it 
;; has only two elements on each cons.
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
For more details about data types refer [[source](https://docs.racket-lang.org/guide/datatypes.html)].

# [Variable Definitions](https://docs.racket-lang.org/guide/syntax-overview.html)
One form of definition binds a name (or identifier) to a value (perhaps specified by an expression); the name can then be used in subsequent expressions.

Another form of definition creates user-defined functions. The name of the function is put in parentheses with the names of its parameters, and this is followed by a single body expression representing the computation. We apply a user-defined function the same way we apply a pre-defined function.

### Creating a Function
In Racket, a function is defined by the keyword **define**.
<br/>
<br/>
There are two types of functions:
- Anonymous function
- Normal function

#### Normal function
If a function is created with **define**, it uses an identifier for its name which is called user-defined normal function. For more details about the working process of functions in racket programming refer [[source](https://docs.racket-lang.org/guide/syntax-overview.html)]. 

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

### Function Call
An expression that has a body and function call—also known as a procedure application—when we can call a function by using its name with some parameter is required. An example for a function is
```racket
(define (sum x y)
  (+ x y))

;; function call
(sum 9 1) ;; returns 10
```

For more information about the definitions and expression please refer to the following [source](https://docs.racket-lang.org/guide/syntax-overview.html)

# [Local Binding](https://docs.racket-lang.org/reference/let.html#:~:text=Local%20Binding%20in%20The%20Racket%20Guide%20introduces%20local%20binding.&text=The%20first%20form%20evaluates%20the,the%20ids%20are%20bound.)
Although internal [define](https://plt.cs.northwestern.edu/snapshots/current/doc/reference/define.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._define%29%29)s can be used for local binding, Racket provides three forms that give the programmer more control over bindings: [let](https://plt.cs.northwestern.edu/snapshots/current/doc/reference/let.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._let%29%29), [let*](https://plt.cs.northwestern.edu/snapshots/current/doc/reference/let.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._let%2A%29%29), and [letrec](https://plt.cs.northwestern.edu/snapshots/current/doc/reference/let.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._letrec%29%29).

### Parallel Binding: let
 A let form binds a set of identifiers, each to the result of some expression but each variable name must be unique, for use in the let body: 
```racket
;; returns "James" because we have called x at the end of the binding.
(let ([x "James"]
      [y "Trish"]
      [z 10])
x)
```

### Sequential Binding: let*
The difference is that each variable name is available for use in later exprs, as well as in the body. Furthermore, the variable name for [let*](https://plt.cs.northwestern.edu/snapshots/current/doc/reference/let.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._let%2A%29%29) need not be distinct as compared to the [let](https://plt.cs.northwestern.edu/snapshots/current/doc/reference/let.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._let%29%29) binding, and the most recent binding is the visible one.
```racket
;; so there's no problem with duplicate variables
(let* ([dup-var "James"]
      [dup-var "Trish"]
      [dup-var 10])
(list dup-var)) returns '("James" "Trish" 10)
```
### Recursive Binding: let*
While [let](https://plt.cs.northwestern.edu/snapshots/current/doc/reference/let.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._let%29%29) makes its bindings available only in the body, and [let*](https://plt.cs.northwestern.edu/snapshots/current/doc/reference/let.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._let%2A%29%29) makes its bindings available to any later binding expr, [letrec](https://plt.cs.northwestern.edu/snapshots/current/doc/reference/let.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._letrec%29%29) makes its bindings available to all other exprs—even earlier ones. In other words, [letrec](https://plt.cs.northwestern.edu/snapshots/current/doc/reference/let.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._letrec%29%29) bindings are recursive.
<br/>
<br/>
The exprs in a [letrec](https://plt.cs.northwestern.edu/snapshots/current/doc/reference/let.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._letrec%29%29) form are most often [lambda](https://plt.cs.northwestern.edu/snapshots/current/doc/reference/lambda.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._lambda%29%29) forms for recursive and mutually recursive functions:
```racket
;; finding the sum of list of number using letrec
;; its similar to the normal recurison function in the
;; racket but we don't have to pass any arguments other
;; than the list
letrec ([vars
          (lambda (var)
            (cond
              [(empty? var) 0]
              [else
               (+ (first var)
                  (vars (rest var)))]))])
  (vars '(1 2 3 4)))
```
For more information about the local binding please refer the following [source](https://plt.cs.northwestern.edu/snapshots/current/doc/guide/let.html).




# [Conditionals and Logical Operators](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/Basics.html#%28part._.Conditional_expressions%29)
The **and** form calculates the logical “and” of 0 or more Boolean expressions: (and <test1> <test2> ...) returns #t just when all of the tests evaluate to true, and #f otherwise. The **or** form is similar to and, except it considers logical “or”: (or <test1> <test2> ...) returns #t if 1, or more, of the tests, evaluate to true, and #f otherwise.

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
The most general conditional form we will look at is cond. A cond form is similar to if-else-if structures in other languages. The only thing that is different is that each condition result is placed inside the list form and overall it has the keyword **cond** to evaluate specific list conditions. For example:

```racket
(define (sign n)
  (cond [(not (number? n)) "not a number"]
        [(< n 0) "negative"]
        [(> n 0) "positive"]
        [else "zero"]

(sign 10) ;; results positive
```
For more information about the Conditionals please refer the following [source](https://plt.cs.northwestern.edu/snapshots/current/doc/guide/conditionals.html).

# [Pairs and Lists](https://learnxinyminutes.com/docs/racket/)
In Racket the lists are linked to list data structures where at the end of the list it has to be null or '() to know its the end. For more information about list and pair read [[source](https://learnxinyminutes.com/docs/racket/)].
<br/>

### Pairs
A pair is the combination of exactly two values. The first element is accessed using **car** and the second element is accessed by **cdr**. Pairs are not mutable.

```racket
;; Pair - The ' and . represent the pair it 
;; has only two elements on each cons.
>>> (cons 1 2)
'(1 . 2)
>>> (cons (cons 1 2) 3)
'((1 . 2) . 3)
```

### List
Racket has good built-in support for singly-linked lists and a list is recursively defined: it is either the constant [null](https://download.racket-lang.org/releases/5.92/doc/reference/pairs.html#%28def._%28%28quote._~23~25kernel%29._null%29%29), or it is a pair whose second value is a list. It can be created manually by adding cons on each element, but also using the function called **list**. Since a list is a function, it can be useful in cases where you want to evaluate expressions before putting them into a list.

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
### Methods in List
Some methods in the list in Racket can quite be useful when accessing and manipulating the data easier than doing it manually. Some of them are 

1. **length** - Length methods return the no of data in the list.
```racket
(define list-var '(1 2 3 4))
(length list-var) ;; returns 4 for the above list
```
2. **append** - Add the data to the end of the list, and returns the new list.
```racket
(define list-var '(1 2 3 4))

;; when we add list it just spread the values in existing list
(append list-var '(5)) ;; returns '(1 2 3 4 5)

;; but if we append the value in that case it appends as a pair
(append list-var 5) ;; returns '(1 2 3 4 . 5)
```
3. **reverse** - The methods returns the list in reverse order. 
```racket
(define list-var '(1 2 3 4))
(reverse list-var) ;; returns '(4 3 2 1)
```
4. **sort** - It returns the sorted order of the list. We can specify > for descending and **<**ascending for sorting.
```racket
(define list-var '(4 1 2 3))

;; descending order
(sort list-var >) ;; returns '(4 3 2 1)

;; ascending order
(sort list-var <) ;; returns '(1 2 3 4)
```
5. **member** - Locates the first element of list that is [equal?](http://web.mit.edu/racket_v612/amd64_ubuntu1404/racket/doc/reference/booleans.html#%28def._%28%28quote._~23~25kernel%29._equal~3f%29%29) to v. If such an element exists, starting with that element till the end of the list is returned. Otherwise, the result is #f.
```racket
(define list-var '(1 2 3 4))
(member 2 list-var) ;; returns '(2 3 4)
```

6. **remove** - It removes that specified value from the list and returns a new list without that specified value.
```racket
(define list-var '(1 2 3 4))
(remove2 list-var) ;; returns '(1 3 4)
```

7. **first** and **rest** - The first returns the first value and the rest returns the entire list excluding the start element.
```racket
(define list-var '(1 2 3 4))
(first list-var) ;; returns 1
(rest list-var) ;; returns '(2 3 4)
```
And to get more information about the Racket list methods, please refer to the following [source](http://web.mit.edu/racket_v612/amd64_ubuntu1404/racket/doc/reference/pairs.html#%28def._%28%28lib._racket%2Flist..rkt%29._take%29%29).




# [Recursive Functions](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/Basics.html#%28part._.Recursion%29)
Recursion is a term that refers to calling by itself. The Racket function work based on the concept of recursion whenever it has a list or collection of items to process, also with loops for traversing the items.

For example, finding a list length can be calculated using recursion like this:
```racket
(define (len list)
  (cond
    [(null? list) 0]
    [else (+ 1 (len (rest list))]))
(len '(1 2 3 4 5)) ;; returns 5
```

Normally to achieve recursion has two cases:
- Base case: It's the endpoint of the calling itself, always at the top of the function body.
- Recursive case: It's the general case used to call its function itself, it's always at the end of the function body.

# [Handling Files](https://www-old.cs.utah.edu/plt/popl16/doc/reference/file-ports.html)
To handle different types of files, it has different sets of rules and syntax. This file handling helps to open, read, write, and close files.

### Opening a file
The **open-input-file** will take one argument file path and its a function used for opening a file for **reading**:
```racket
(define open-read (open-input-file "fileName.txt"))
```
Similarly, the **open-output-file** function is used to open a file for **writing**:
```racket
(define open-write (open-output-file "fileName.txt"))
```
If the file does not exist, **open-output-file** creates a new file. If it does exist, the file is truncated to zero length.

### Writing into the File
After opening the file, we can write the data into the file using **write**, **display**, or **newline**.

1. **write** - The write function writes a Scheme object (symbol) to the file directory.
2. **display** - The display function writes a string to the file directory.
3. **newline** - The newline function writes a newline character to the file.

The syntax for all three functions is shown below:

```racket
;; the open-write is user defined function
;; its code for that shown in open file
;; section, open-write has the fileName in it

;; write function
(write obj open-write)

;; display function
(display "String Data" open-write)

;; newline function
(newline open-write)
``` 

### Reading from the File
After opening the file, we can read the data from the file using **read**, **read-line** or **read-char**.

1. **read**- The read function reads one Scheme object (symbol) from the file (convert symbol->string if the data is a string).
2. **read-line** - The read-line function reads one line of text from the file.
3. **read-char** - The read-char function reads one character at a time from the file.

The syntax for all three functions are shown below:

```racket
;; the open-read is user defined function
;; its code for that shown in open file
;; section, open-read has the fileName in it

;; read function
;; the obj store objects from file
(define obj (read open-read))

;; read-line function
(define line (read-line open-read))

;; newline function
(newline char (read-char open-read))
``` 

### Closing File
When you are finished reading from or writing to a file, you should close the file using the **close-input-port** or **close-output-port** function for free up system memory, respectively:
```racket
(close-input-port open-read)
(close-output-port open-write)
```

### Example
Here's the code for both read from a file and writing into another file:
```racket
(define open-read-file1 (open-input-file "fileName1.txt"))
(define open-write-file2 (open-output-file "fileName2.txt"))

(let loop()
  (let ((line (read-line open-read-file1)))
    (when line
      (displayln line open-write-file2)
      (loop))))

(close-input-port open-read-file1)
(close-output-port open-write-file2)
```

# [Applications of Racket programming](https://medium.com/sololearn/what-is-racket-8894c81dec08)
Racket is a general-purpose, multi-paradigm programming language that is widely used in industry, academia, and research. Here are some applications of Racket:
1. Web development
2. Game development
3. Education
To learn more about web development and its services in Racket please refer to this [source](https://docs.racket-lang.org/continue/).
<br/>
Some of the most popular software or websites made using Scheme language are:
- Hacker News Website
- Red-lang Programming language
- Greg Hendershott Website
- Rosettacode

# [Pros and Cons of Using Racket](https://syndicode.com/blog/pros-and-cons-of-functional-programming/)
Racket has both advantages and disadvantages when building software applications. But it has greater advantages and also has many frameworks to make web development in terms of backend development.
<br/>
<br/>
Some of the pros and cons are:
| Advantages | Disadvantages |
| ------------- | ------------- |
|  **Expressive**: Racket is a very expressive programming language that allows developers to write concise and readable code. Its syntax is flexible and can be customized to suit different programming styles and preferences. | **Limited adoption**: Racket is not as widely used as some other programming languages, which means that it can be harder to find resources, tutorials, and libraries for some applications.  |
| **Versatile**: Racket can be used for a wide variety of applications, including web development, game development, scientific computing, artificial intelligence, education, and more.  | **Learning curve**: Racket can have a steep learning curve for developers who are not familiar with Lisp or functional programming. Its syntax and programming paradigms may take some time to get used to. |
| **Educational**: Racket is a popular language for teaching computer science and programming concepts. It has several tools and libraries that make it easy to teach fundamental concepts such as recursion, lambda calculus, and syntax analysis. |**Not good for front-end development**: Racket is not typically used for building front-end web applications, which may limit its usefulness for some developers.|
<br/>
For more information regarding the advantages and disadvantages of Racket refer to <a href="https://syndicode.com/blog/pros-and-cons-of-functional-programming/">[source].</a>

# Conclusion
Therefore Racket is widely used by many developers to have a base knowledge of Functional programming and the working of Scheme language.
<br/>
<br/>
There are too many advantages such as:
- Lisp family- Racket is based on the Lisp programming language, which has a long history of being used for AI, ML, scientific computing, and other application.
- Extensive libraries - Racket offers a wide variety of libraries that can make programming easier.

