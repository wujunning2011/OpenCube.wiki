# SCoPE

## What is the scope?

SCoPE is the acronym for System Co Simulation and Performance estimation. Basically, provides all the elements necessary to model and Simulate a robot, Embedded Platform, including the different hardware components (Processor, bus, Memory System (RTOS), software, drivers, and application software. The Components are described in SystemC and is implemented as a library that provides scope for the elements. Modelling virtual Platforms are The following::
* bags for POSIX interfaces and software Implementation
* The abstract - model of the RTOS
* The Abstract model of the Processor
* model of instruction cache
* TLM – bus
* Integration of Device Drivers based on Linux
* Models of Basic peripherals (timer, DMA, Memory,...)
* Ethernet
* Noc - Interface
Scope allows to simulate the embedded software application developed on a POSIX Interface or bags. Such software should be developed in C / C + +, since Scope only accepts source code as input. This is an interpreter, scope is not Binary, or an emulator, or ISS (Instruction Set Simulator).

## Simulate a Project SCoPE

The Philosophy of SCoPE is to require a minimum effort on the part of the designer to simulate their projects. Basically, the Designer Writes a software implementation on a POSIX interface, compiled with the compiler creates Scope, virtual Platform and link it all in the same executable SystemC. In summary, these are the steps to follow:
1. To create a Virtual Model of the SystemC Platform using elements provided by Scope (processors, Peripheral bus,...)
2. Define the tasks and functions of SW Entrance on Platform Model
3. To compile the sources with the scope compiler Implementation
4. To compile the sources written in SystemC hardware with G + + standard.
5. To link all the objects in the same executable
6 the simulation Run.

The results of Simulation Scope are the statistics for each Processor execution time consumption, changes of Context, etc.

## Installation scope

See the file install Distribution.


## Creation of a virtual Platform

A virtual platform is generated as any other design in SystemC. Below we give an example of a platform with a monoprocesadora arm920t that executes an algorithm of Bubble sort Management:

`/*!
 * \file sc_main.cpp
 * \brief Start routines for H.264 video coder
 */

#include <iostream>
using namespace std;

#include "sc_scope.h"

int uc_main(void);
/*
 * User application
 */
void * user_code(void *) {
	uc_main();
}

/*
 * sc_main
 */
#define NUM_NODES 1
int sc_main(int argc, char **argv) {
	UC_rtos_class *rtos;
	vector<UC_rtos_class *> rtos_list;
	UC_TLM_bus_class *bus;
	UC_TLM_bus_class *hub;

	for (int node = 0; node < NUM_NODES; node++) {
		// Create OS & processors
		rtos = new UC_rtos_class(1, "arm926t");
		(*rtos)[0]->new_process(user_code, NULL, "bubble");
		rtos_list.push_back(rtos);

		// Generate bus & hub
		bus = new UC_TLM_bus_class(sc_gen_unique_name("HAL"), 100000000, RAM_START);
		hub = new UC_TLM_bus_class(sc_gen_unique_name("hub"), 100000000);

		// Processor to bus binding
		(*rtos)[0]->bind(bus);
		bus->bind(hub);
		
		// Memory instantiation
		UC_hw_memory *mem = new UC_hw_memory(sc_gen_unique_name("mem"), RAM_START, RAM_START + RAM_SIZE - 1, 100/*resp.time(ns)*/);
		hub->bind(mem);

		bus->generate_memory_map();
	}

	sc_start(100,SC_MS);
	cout << "Main finish" << endl;
	cout << "Simulated time: " << sc_time_stamp() << endl;

	for (int i = 0; i < NUM_NODES; i++) {
		delete rtos_list[i];
	}

	return 0;
}
`

A Node is basically a computer element of autonomous, with its own operating system and one or more Processors. There can be only one operating system for each Node. Each Processor has a list of processes that must Start statically at the beginning of the simulation. In this case we have a Single Node with a single processor that starts a task on "user _ Code". This function is described in the example and what it does is to call the entry point of the application software that we want to simulate (in this case, UC _ main()).

## Compilation of the application software

The application software should be written on a POSIX Interface or bags. Each file must be compiled separately, using the compiler of scope, scope - G + +. Compilation flags will be the same as those of the original software project as those set for the compilation with scope. These flags are:
--scope-cpu=cpu_to_use
--scope-method=asm-sentences,op-cost
--scope-crosscompiler=cross_compiler_name
--scope-api=posix,ucos,ucos/posix
--scope-verbose
--scope-preserve-files
--scope-large-cache
--scope-language=c,c++
--scope-optimizations
--scope-hw

Next We see a Makefile template that could serve as the basis for any Software Project:

# SCoPE options:
SCOPE_CXX = scope-g++
SCOPE_FLAGS = --scope-method=asm-sentences --scope-crosscompiler=arm-linux-gcc
SCOPE_INC_DIR =	-I$(SCOPE_HOME)/scope \
			-I$(SYSTEMC)/include \
			-I$(SCOPE_HOME)/TLM2/include/tlm

# Compiler options:
CXX = g++
DEBUG = -g
OPT = -O0
CFLAGS = $(DEBUG) $(OPT) -c
INC_DIR =
LIB_DIR = -L$(SYSTEMC)/lib-linux -L$(SCOPE_HOME)/scope -L$(SCOPE_HOME)/tinyxml
LIB = -lscope -ltinyxml -lsystemc -lpthread -lrt

OBJS =
OUT =

.PHONY: $(OUT)
# Link:
$(OUT): $(OBJS) sc_main.o
	$(CXX) $(LIB_DIR) $^ -o $@ $(LIB)

# Parse and compile software application files:
%.o: %.cpp
	$(SCOPE_CXX) $(SCOPE_FLAGS) $(CFLAGS) $(INC_DIR) $^ -o $@

# Compile sc_main.cpp with standar g++
sc_main.o : sc_main.cpp
	$(CXX) $(CFLAGS) $(SCOPE_INC_DIR) $^ -o $@

# Clean:
.PHONY: clean distclean
clean:
	rm -rf $(OBJS) sc_main.o

distclean: clean
	rm -rf $(OUT)

Just fill in the file compiling and compiler flags necessary (Paths of inclusion, preprocessor definitions, etc). It is important to note that the hardware sources must be compiled with the native G + +. Only the files compiled with scope of application software.

## The SCoPE compiler

The SCoPE compiler is actually a wrapper that is calling to different applications in this order:
•	preprocessor
•	parser
•	Identification of Reconstruction with blocks
•	cross - Compilation
•	characterization of Basic blocks
•	Touchdown pesos per Basic Block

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

