# JavaScript Assignment – 2
________________________________________
## Part A: Descriptive type
________________________________________
## 1. What is a variable in JavaScript?
```
A variable in JavaScript is a container used to store data values. It allows you to store, update, and manipulate data in a program.

```
## 2. What are the variable naming conventions in JavaScript?
```
Must start with a letter, underscore (_) or dollar sign ($).

Cannot start with a number.

Cannot use reserved keywords (e.g., let, const, if).

Case-sensitive (myVar and myvar are different).

Use camelCase convention (e.g., firstName, totalMarks).
```
## 3. What is the difference between declaration, initialization, and re-assignment?
```
Declaration → Creating a variable.
Initialization → Assigning a value for the first time.
Re-assignment → Changing the value of an existing variable.
```
## 4. What are the different types of scope in JavaScript?
```
1. Global Scope – Accessible anywhere in the program.

2. Function Scope – Accessible only inside a function.

3. Block Scope – Accessible only inside a block { } (used with let and const).

```
## 5. What does scope mean in the context of JavaScript variables?
```
Scope refers to the area of a program where a variable is accessible or can be used.
```
## 6. What are let, var, and const? What is the difference between them?
```
1. Let
"LET" is a keyword used to declare variables
- variable declare using let keyword can be reassigned but cannot be redeclare

2. Var
"var"-variable declare using var keyword can be reassigned as well as redeclare

3. Const
 - variable declare using const keyword  neither be reassigned not be redeclare
 - value should be assigned immediately after creating variable
```
## 7. How do you determine the typeof() of a variable in JavaScript?
```
The typeof operator in JavaScript is used to determine the data type of a variable. It returns the type as a string such as "number", "string", or "boolean". However, typeof null incorrectly returns "object" due to a known JavaScript bug.
```
## 8. What is hoisting?
Explain with a code example.
```
Hoeisting :Declaration of variable will be taken to the top of the scope before execution of code
- Eg. 
sayName()
function sayName(){
    console.log("Hello Jack");
}
- not work in let and const
- only declaration is possible not assignment
```
## 9. What is a Temporal Dead Zone (TDZ)?
```
Temporal Dead Zone is the area where the variables are unreachable or unaccessible
```
## 10. Create a greeting alert.
```
Hint: use prompt, variable message, and alert.

let name = prompt("What is your name?");
let message = "Hello " + name + "! Welcome!";
alert(message);
```
## 11. Write some code so that the values of the below variables switch around.
```
let a = 5;
let b = 8;
// Switch the value so that a holds 8 and b holds 5.

let a = 5;
let b = 8;

let temp = a;
a = b;
b = temp;

console.log(a); 
console.log(b);
```
## Part B: (MCQs)
________________________________________
1. Variables defined with let cannot be redeclared.
 
    True
________________________________________
2. Select whether the below JS code is valid or not:
let x = "Hello Peter Doe";
let x = 0;
```
    Invalid
```
_______________________________________
3. Select whether the below JS code is valid or not:
var x = "John Doe";
var x = 0;
```
    Valid
```
4. Variables defined with const cannot be reassigned.

```
   True
```

5. Variables defined with const can be redeclared.
```
   False
```

6. Select whether the below JS code is valid or not:
const PI = 3.141592653589793;
PI = 3.14;
```
    Invalid
```

7. Select whether the below JS code is valid or not:
const PI = 3.141592653589793;
PI = PI + 10;
```
   Invalid
```

8. A value must be assigned to a const variable when it is declared.
```
    True
```

9. Select whether the below JS code is valid or not:
const PI;
PI = 3.14159265359;
```
   Invalid
```

10. Select whether the below JS code is valid or not:
const cars = ["Ford", "Honda", "BMW"];
cars[0] = "Nissan";
```
     Valid
```

11. Select whether the below JS code is valid or not:
const cars = ["Ford", "Honda", "BMW"];
cars = ["Toyota", "Skoda", "Audi"];
```
    Invalid
```

12. Select whether the below JS code is valid or not:
var x = 2;
var x = 3;
``` 
   Valid
```

13. Select whether the below JS code is valid or not:
const x = 2;

{
  const x = 3;
}

{
  const x = 4;
}
``` 
    Valid
```

14. What will be the console output of the below JavaScript code?
const a = 34;
let b = 56;
console.log(a = b);
```
    Uncaught TypeError: Assignment to constant variable
```
