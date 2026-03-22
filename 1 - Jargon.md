## Scanning 
Our journey of interpret begins with a bare text of source code. Once we have the source code that we are trying to understand and interpret, we start off with **Scanning**, AKA **Lexing** or **Lexical Analysis**.


A paragraph is composed of sentences. A sentence is composes of phrases,  and phrases of words. So in a normal English paragraph the smallest meaningful bit of sounds we can get is a word.  Thats exactly what we do in this step. We scan the entire source text and generate a serious of bits of text, called Tokens, that are  akin to words in paragraph. Except in this case, some tokens may not even have any meaning.


![](images/Pasted%20image%2020260318220156.png)


## Parsing 
This is where we build more meaningful grammar from the smaller parts. A parser takes the flat sequence of tokens and builds a tree structure that mirrors the nested nature of the grammar. These trees have a couple of different names—“parse tree” or “abstract syntax tree”.

![](images/Pasted%20image%2020260318220757.png)

## Static Analysis
In an expression like a + b, we know we are adding a and b, but we don’t know what those names refer to. Are they local variables? Global? Where are they defined. 

This stage is where we check if a variable is local or global variable, how far  its scope is stretched. If the language is statically types, we also check the type and throw an error if the operation we are trying to achieve is doable with that data type.

All the semantic analysis we did needs to be stored somewhere. There are couple of ways of doing that.

1. Storing the attributes  back into the generated syntax tree itself
2. We may also store it in a separate look-up table. The keys to this table are typically identifiers. This table is usually called symbol table.
3. The other and most powerful is to transform the tree into a new data structure that also has data of the semantic



> [!NOTE]
> Everything up to this point is considered the front end of the implementation. You might guess everything after this is the back end, but no. Back in the days of yore when “front end” and “back end” were coined, compilers were much simpler. Later researchers invented new phases to stuff between the two halves. Rather than discard the old terms, William Wulf and company lumped them into the charming but spatially paradoxical name middle end.



## Intermediate Representations
The front end of the pipeline is specific to the source language the program is written in. The back end is concerned with the final architecture where the program will run.

In between these steps is, the intermediate representation (IR) that acts as an interface between these two languages. This allows you to target multiple  source languages and target platforms with a less effort.

If you wanted to write a compiler for C, Pascal and Fortran to targeted at both x86 and ARM architectures, you wouldnt need to write 6 compilers for every combination. You write one front end for each source language that produces the IR. Then one back end for each target architecture. Now you can mix and match those to get every combination 

## Optimization 
Optimization means swapping out part of the program with another similar functioning, but better performing program. Lets say we have this code

```
pennyArea = 3.14159 * (0.75 / 2) * (0.75 / 2);
```

this code seems to be calculating a constant. The compiler will optimize this code by replacing that with the literal value of the computation.

```
pennyArea = 0.4417860938;
```


## Code Generation 
The last step is converting the code to a form the machine can actually run. This means generating the actual code  the computer understands. And this "code" usually  refers to the kind of primitive assembly-like instructions a CPU runs. Now this is considered backend part.


When generating the code in this stage, we  have two options to choose. Do we generate instructions for a real CPU or a virtual one

If we generate real machine code, we get an executable that the OS can load directly onto the chip, which is fast. But too much work is needed to generate it. Not to mention the fact that our compiler will only generate code for specific CPU architecture. 

To solve that problem, hackers came up with this technique of generating a code not for specific architectures. But for some idealized imaginary machine, which they called "p-code", short for portable code. We today call it bytecode.


## Virtual Machine
If you go with the second option in the last step, you then arent done with the work. Because computers can't still understand that bytecode you generated. So you write mini-compiler for each target architecture that converts the bytecode to machine code. You will be writing this compiler for each target architecture. But the beauty is that you get to reuse this same pipeline (frontend) on all architectures you want to support.

The other option is **virtual machine** (VM ), a program that emulates a hypothetical chip supporting your virtual architecture at runtime. Implement your VM in, say, C, and you can run your language on any platform that has a C compiler.

> [!NOTE]
> Running bytecode in a VM is slower than translating it to native code ahead of time because every instruction must be simulated at runtime each time it executes. In return, you get simplicity and portability.



## Runtime
Once we generated our machine code, we tell the OS to load the executable and we are good to go. If it was a bytecode that we generated, we load the code into our VM. 

But when the executable is loaded and running, we need couple more things to be done. The most typical thing being garbage collector. Unless our language is a low-low level one, we, more often than not, need to handle memory. Not just that, type-checking is also another thing we need to handle. All this happens at the execution time. 

> [!NOTE]
> 
> In a fully compiled language, the code implementing the runtime gets inserted directly into the resulting executable. If the language is run inside an interpreter or VM, then the runtime lives there.



## Shortcuts and Alternate Routes 
Some programming languages go through the entire route we just discusses. Some take shortcuts. Lets us see some of the shortcuts some languages take.

### Single-pass compilers 
These compilers leave out parsing, analysis and code generation  so that they produce output code directly in the parser, without ever allocating any syntax trees or other IRs.  There is no IR to store any global information. This makes, for example, calling a function above its definition not possible in languages like C.

### Tree-walk interpreters
Some languages begin executing code right after parsing it to an AST (with maybe a bit of static analysis applied). To run the program, the interpreter traverses the syntax tree one branch and leaf at a time, evaluating each node as it goes. This is how our first interpret is implemented.

### Transpilers
Some people write frontend for their language, so that it generated a target code, which is neither a machine code nor a bycode, instead a code for another existing programming language. Typescript is a good example of this. It is designed to transpile to javascript. 

### Just-in-time compilation 
If we wanted to make a compiled  language and arent aware of the end-user's CPU architecture, we use this method. The compilation isnt dont ahead of time, instead just when the program execute, hence Just-in-time (JIT) compilation. 


## Compilers and Interpreters 
Now, we can finally address a question that’s plagued coders since time immemorial: “What’s the difference between a compiler and an interpreter?”

**Compiling** is an implementation technique that involves translating a source language to some other—usually lower-level—form. When you generate bytecode or machine code, you are compiling. When you transpile to another high-level language you are compiling too. 

When we say a language implementation **“is a compiler”**, we mean it translates source code to some other form but doesn’t execute it. The user has to take the resulting output and run it themselves. Conversely, when we say an implementation **“is an interpreter”**, we mean it takes in source code and executes it immediately. It runs programs “from source”.