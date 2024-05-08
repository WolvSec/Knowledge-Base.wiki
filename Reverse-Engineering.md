# Reverse Engineering (Rev)  
Reverse Engineering is the process of taking a piece of software or hardware and analyzing its functions so that its functionality and behavior can be understood. Critical when dealing with Malware, or when trying to understand a system to find vulnerabilities in it.  

## Prerequisite Knowledge  
To be able to do rev you need:
- Knowledge of [C programming](https://www.learn-c.org/)
- Knowledge of computer architecture / [assembly language](https://sensepost.com/blogstatic/2014/01/SensePost_crash_course_in_x86_assembly-.pdf)  
You don't need to be an expert in computer architecture to start doing rev. Just the basics and the rest you can learn as you go.  

## Static vs Dynamic Analysis  
There are many ways of approaching reverse engineering. The two main ones are Static and Dynamic Analysis.  

### Dynamic Analysis  
The art of analyzing and observing a program **as it gets executed**.  
The main way of doing this is with a debugger like [GDB](GDB)  

### Static Analysis  
Analyzing a program statically means analyzing the binary without running it. It is done by looking directly at the code and the instructions executed by the CPU.  
Great tools to do this are [Ghidra](Ghidra) and [IDA](IDA).  

### Other tools  
Other great tools for reverse engineering include:
- [Z3](https://microsoft.github.io/z3guide/): A tool for constraint satisfaction. You give it a set of variables and constraints and it will return a set of values the variables can take to satisfy the constraints.  
- [angr](https://angr.io/): a binary analysis framework. Primarily used for its Symbolic Execution Capabilities.  

## Learning Resources  
- [Video Based Course](https://hackaday.io/course/172292-introduction-to-reverse-engineering-with-ghidra) (Recommended)  
- [Text based Course](https://malwareunicorn.org/workshops/re101.html#0)  
- [A FREE Book on Rev](https://repository.root-me.org/Reverse%20Engineering/EN%20-%20Reverse%20Engineering%20for%20Beginners%20-%20Dennis%20Yurichev.pdf)  
- [Test yourself on some challenges](https://crackmes.one/)  