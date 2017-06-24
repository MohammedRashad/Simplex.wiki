This tutorial Explains the basic functionalities of Simplex.<br/>
The language supports I/O in stdin , lists, functions, basic arithmetic,<br/>
comments, lambda expressions, if statements, case statements, select statements<br/>

**- Printing :**

`(print "Hello World")`

**- Input :**

`(scan "x")`

**- Arithmetic :**

`(+ 3 4 5 6 7) == 25` <br/>
`(- 3 2) == 1`<br/>
`(* 3 4) == 12` <br/>
`(/ 12 6) == 2`<br/>

**- Variables :**

`(define [a] 100)` 

**- Lists :**

`(define [w] [1 2 3 4 5 6])`

**- Functions :**

`(fun [add x y] [+ x y])`

**- Comments:**

`# This is a comment`

**- Conditonal Statements :**

`# If Statement`  <br/>
`if (<condition>) ` <br/>
`    [<condition true>]`  <br/>
`    [<condition true>]`  <br/>

`# Select Statement`  <br/>
`select`<br/>
`    [ (<case>) <do stuff> ] `<br/>
`    [ (<other case>) <do other stuff> ] `<br/>
`    [ otherwise (<do other other stuff>) ]` <br/>

`# Case Statement `<br/>
` case x` <br/>
`    [0 "Monday"] ` <br/>
`    [1 "Tuesday"]  `<br/>
`    [2 "Wednesday"] `<br/>
`    [3 "Thursday"] `<br/>
`    [4 "Friday"]` <br/>
`    [5 "Saturday"]` <br/>
`    [6 "Sunday"]"]` <br/>