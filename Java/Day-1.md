
### Why was java invented?

CPU understands only machine language not java, c, python 
C/C++ Executables were platform dependent

instead of Java-windows program-windows 
Java-nac program-mac 
**Java - Bytecode -> Jvm-machine code - CPU** (only The Jvm changes)

Each operating system has its own JVM
Bytecode - The language that every JVM understands 
**Write one, Run Anywhere**


JVM is an abstraction layer that hides platform differences 

### JDK VS JRE vs JVM

JDK - Java Development kit (for people who build Java applications)
contains 
1. Compiler
2. JRE 
3. Development tools 

JRE-Java Runtime Environment (Runtime-to run java applications).
contains 
1. JVM 
2. Libraries

JVM-Java Virtual Machine 
1. Runs Bytecode 
2. Converts Bytecode + to Machine code 
3. Executes java program

When actually happens when you run a java program 
1. You write code 
2. Main.java 
3. javac compiler 
4. Main-class (Bylecode) 
5. JVM starts 
6. Class Loader 
7. Bytecode verification 
8. Memory Allocation 
9. Main() method 
10. Program executes 
11. Output
