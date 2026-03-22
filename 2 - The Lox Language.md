
Here we will demonstrate the language we will end up building.




```bash
// Your first Lox program! 
print "Hello, world!";

```

The syntax of the language shows that Lox ( or Rlox ) is member of C family. . (There are no parentheses around the string because print is a built-in statement, and not a library function.) One more thing to mention is that the language is a high-level one

**Dynamic Typing**
- Lox is dynamically typed. Variables can store values of any type, and a single variable can even store values of different types at different times.
- any type error is reported at runtime


**Memory Management**
- Since the language is a high-level one, there is no manual memory management in Lox
- We will implement our own garbage collector, which will clean unused memory for us.

## Data Types
- Booleans:  There are two Boolean values, obviously, and a literal for each one: true and false
- Numbers – Lox only has one kind of number: double-precision floating point, which will cover for us integers too.
- Nil: There’s one last built-in value which represents “no value”. It’s called “null” in many other languages. In Lox we spell it nil.

## Expressions
If built-in data types and their literals are atoms, then expressions must be the molecules.


```js

// arithmetic
add + me;
subtract - me;
multiply * me; 
divide / me;

// '-' serves as both infix(in the above example and as prefix as below) 
-negateMe;

//comparison
less < than; 
lessThan <= orEqual; 
greater > than; 
greaterThan >= orEqual;

// equality
1 == 2; // false. 
"cat" != "dog"; // true


// even different types 
314 == "pi"; // false

//logical operators
!true; // false. 
!false; // true.

true and false; // false. 
true and true; // true

false or false; // false. 
true or false; // true.


```


**Precedence  and grouping**
```js
var average = (min + max) / 2;

```

All of these operators have the same precedence and associativity that you’d expect coming from C.

> [!NOTE]
> There will be no implementation of bitwise, shift, modulo, or conditional operators. 

## Statements
- While an expression’s main job is to produce a value, a statement’s job is to produce an effect.
- But an expression followed by a semicolon (;) promotes the expression to statement-hood. This is called (imaginatively enough), an expression statement.
- Also, Blocks affect scoping.


## Variables
- You declare variables using var statements. If you omit the initializer, the variable’s value defaults to nil

```js
var imAVariable = "here is my value"; 
var iAmNil;

var breakfast = "bagels"; 
print breakfast; // "bagels". 
breakfast = "beignets"; 
print breakfast;

```

Scoping works like you expect coming from C or Java.



## Control Flow 
```js
// if statements 
if (condition){ 
	print "yes"; 
} else{ 
	print "no"; 
}
	

// while loop
var a = 1; 
while (a < 10) { 
	print a; 
	a = a 
}

// for loops

for (var a = 1; a < 10; a = a + 1) { 
	print a; 
}

```


## Functions
A function call expression looks the same as it does in C:
```js
makeBreakfast(bacon, eggs, toast);
```


Function definition works like 
```js
fun printSum(a, b) { 
	print a + b;
}
```


> [!ATTENTION]
> From here on out: An argument is an actual value you pass to a function when you call it. So a function call has an argument list. A parameter is a variable that holds the value of the argument inside the body of the function. Thus, a function declaration has a parameter list. 

## Closures
Functions are first class in Lox, which just means they are real values that you can get a reference to, store in variables, pass around, etc. We will also be implementing Closure ( more on them later when the time comes).

```js
fun addPair(a, b) { 
	return a + b; 
}
fun identity(a) { 
	return a; 
} 
print identity(addPair)(1, 2);
```




## Classes
Lox is object-oriented language and here is how we define classes and their methods.

```js
class Breakfast { 
	cook() { 
	print "Eggs a-fryin'!"; 
	} 
	serve(who) { 
		print "Enjoy your breakfast, " + who + "."; 
	} 
}

// just like functions, class too are first-class 

var someVariable = Breakfast;
someFunction(Breakfast);


// usage
var breakfast = Breakfast(); 
print breakfast;
```


 
 Lox, like other dynamically-typed languages, lets you freely add properties onto objects:
```js
breakfast.meat = "sausage";
breakfast.bread = "sourdough";
```

Part of encapsulating data within an object is ensuring the object is in a valid state when it’s created. To do that, you can define an initializer. If your class has a method named init(), it is called automatically when the object is constructed.

```js 
class Breakfast { 
	init(meat, bread) { 
		this.meat = meat; 
		this.bread = bread; 
	} // ...
}
```


**Inheritance**
When you declare a class, you can specify a class that it inherits from using a less-than (<) operator:

```js
class Brunch < Breakfast { 
	drink() { 
		print "How about a Bloody Mary?"; 
	} 
}

// to call the init() of the parent class 

class Brunch < Breakfast { 
	init(meat, bread, drink) { 
		super.init(meat, bread); 
		this.drink = drink; 
	} 
}

```


> [!NOTE]
> Because we don’t implement classes until well after we start working with the built-in types,  values of primitive types aren’t real objects in the sense of being instances of classes. They don’t have methods or properties. 



## The Standard Library
Lox's standard library is so tiny the only built-in functions in it are print and clock(), the former output value to the standard output while the later counts time since the program started. But you can extend it to include string formatting, mathematical functions, I/O (input/output) and many more built-in functions in other languages.



