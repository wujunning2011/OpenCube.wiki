# SCoPE

## What is the scope?

SCoPE is the acronym for System Co Simulation and Performance estimation. Basically, provides all the elements necessary to model and Simulate a robot, Embedded Platform, including the different hardware components (Processor, bus, Memory System (RTOS), software, drivers, and application software. The Components are described in SystemC and is implemented as a library that provides SCoPE for the elements. Modelling virtual Platforms are The following::
* bags for POSIX interfaces and software Implementation
* The abstract - model of the RTOS
* The Abstract model of the Processor
* Model of instruction cache
* TLM – bus
* Integration of Device Drivers based on Linux
* Models of Basic peripherals (timer, DMA, Memory,...)
* Ethernet
* Noc - Interface
SCoPE allows to simulate the embedded software application developed on a POSIX Interface or bags. Such software should be developed in C / C + +, since Scope only accepts source code as input. This is an interpreter, SCoPE is not Binary, or an emulator, or ISS (Instruction Set Simulator).

## Simulate a Project SCoPE

The Philosophy of SCoPE is to require a minimum effort on the part of the designer to simulate their projects. Basically, the Designer Writes a software implementation on a POSIX interface, compiled with the compiler creates SCoPE, virtual Platform and link it all in the same executable SystemC. In summary, these are the steps to follow:

* To create a Virtual Model of the SystemC Platform using elements provided by Scope (processors, Peripheral bus,...)
* Define the tasks and functions of SW Entrance on Platform Model
* To compile the sources with the scope compiler Implementation
* To compile the sources written in SystemC hardware with G + + standard.
* To link all the objects in the same executable
* The simulation Run.

The results of Simulation Scope are the statistics for each Processor execution time consumption, changes of Context, etc.

## Installation SCoPE

See the file install Distribution.


## Creation of a virtual Platform

A virtual platform is generated as any other design in SystemC. Below we give an example of a platform with a monoprocesadora arm920t that executes an algorithm of Bubble sort Management:

![](http://wx3.sinaimg.cn/mw690/5a75aaa5ly1fisgn2iks7j20gh0kdt9p.jpg)

A Node is basically a computer element of autonomous, with its own operating system and one or more Processors. There can be only one operating system for each Node. Each Processor has a list of processes that must Start statically at the beginning of the simulation. In this case we have a Single Node with a single processor that starts a task on "user_code". This function is described in the example and what it does is to call the entry point of the application software that we want to simulate (in this case, UC_main()).

## Compilation of the application software

The application software should be written on a POSIX Interface or bags. Each file must be compiled separately, using the compiler of scope, scope-g++. Compilation flags will be the same as those of the original software project as those set for the compilation with scope. These flags are:

* --scope-cpu=cpu_to_use
* --scope-method=asm-sentences,op-cost
* --scope-crosscompiler=cross_compiler_name
* --scope-api=posix,ucos,ucos/posix
* --scope-verbose
* --scope-preserve-files
* --scope-large-cache
* --scope-language=c,c++
* --scope-optimizations
* --scope-hw

Next We see a Makefile template that could serve as the basis for any Software Project:

![](http://wx2.sinaimg.cn/mw690/5a75aaa5ly1fisgo05dnpj20fd0d7aap.jpg)

Just fill in the file compiling and compiler flags necessary (Paths of inclusion, preprocessor definitions, etc). It is important to note that the hardware sources must be compiled with the native g++. Only the files compiled with scope of application software.

## The SCoPE compiler

The SCoPE compiler is actually a wrapper that is calling to different applications in this order:

* preprocessor
* parser
* Identification of Reconstruction with blocks
* cross - Compilation
* characterization of Basic blocks
* Touchdown pesos per Basic Block

The preprocessing and the parsing is done separately for the compilation to native and Cross compilation. This is because each toolchain does not have the same headers or accepts the same options. Is used to simulate the native version, while the version that is used to characterize Cross.

An important detail is that during Compilation, generate Temporary files, so you must have write permissions to the directory. On the other hand, can be done in parallel compilation with make (i.e., a "Make - j4"), as the Temporary files are "would be on" between them.

## Parsing and Reconstruction

It is perhaps the hardest part of the entire estimation. To characterize the source code, it is necessary to know in what part of the Code. An example is the case of the arrays. In the former version, when it detected brackets, plus the cost of an access to an array. However, when we are declaring the array, or when it appears as an argument in a function, has no Associated cost. For this (and for many other reasons) it is necessary to parse before Estimating.

The parser is the XMLParser Scope within the utils Directory, and is based on a Grammar to Bison. Accepts as input a file C / C + + already preprocessed. The parser works in two steps: First builds an in memory image of the AST (abstract syntax Tree) and second turns to XML file. You can't do both tasks at the same time, since the parser has an internally back Tracking algorithm which can go through several Paths to the right (the most typical is when there is a '<'. It is a less than Operator or a template)? However, changes in the XML of undo are very complicated, so it is best to let the parser completed the AST, and once built, brings it into XML.

The Reconstruction of the original Code preprocessing is done with another program, the xcbuilder, also within the utils Directory. The resulting parser reads the XML Code preprocessor and reconstructs the original together with the relevant entries. The nodes of the XML file must match between the parser and the rebuilder. The best thing to do is to go to the source code and see the tags of the nodes that are created, so that both programs coincide.

## Yield estimation

The Performance estimation process consists of several stages. We can see A summary in the figure below:

![](http://wx1.sinaimg.cn/mw690/5a75aaa5ly1fisgim0xdoj207u08sdgq.jpg)

 This is the figure that is in the paper of the instruction cache. There is One detail that is not entirely true, and the Instrumentation for the estimation and Modeling of Cache performance is not from the XML, but since the code marked with ASM ASM sentences, replacing the marks by annotations. As an improvement of the estimation Technique (especially the technique of parser), it would be useful to have a way to uniquely identify the basic blocks in the XML.

