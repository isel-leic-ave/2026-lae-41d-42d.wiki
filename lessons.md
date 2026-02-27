**Lessons:**
* _18-02-2025_ - [Lesson 01 - Chapter 1 - Introduction and Modern VMs; Class Loader](#lesson-01)
* _20-02-2025_ - [Lesson 02 - Lab Guide: JVM Ecosystem and Interoperability](https://github.com/isel-leic-ave/2026-lae-41d-42d/blob/main/lesson02/lesson02-lab-guide.md)
* _23-02-2025_ - [Lesson 03 - Class Loader and Just-in-time Compiler](#lesson-03)
* _25-02-2025_ - [Lesson 04 - Chapter 2.1 - Java Type System](#lesson-04)
* _27-02-2025_ - [Lesson 05 - Lab Guide: Lab Guide: Java Type System](https://github.com/isel-leic-ave/2026-lae-41d-42d/blob/main/lesson05-lab/lesson05-lab-guide.md)

***

## <a name="lesson-01">Lesson 01 - Introduction and Modern VMs</a>

* Bibliography and Lecturing methodology: github and slack.
* Tools: `javac`, `javap`, `kotlinc`, JDK 21 and `gradle`.
* Program outline in 3 parts:
  1. Java Type System and Reflection;
  2. Metaprogramming and Performance;
  3. Lazy processing.
* Project in 3 parts according to program outline.
* _Managed Runtime_ or _Execution Environment_ or informally _virtual machine_ (VM) or _runtime_.
* _Execution Environment_ includes:
  * Compiler,
  * Programming languages,
  * Standard libraries,
  * Dependency manager (e.g. gradle, maven)
  * Central Repository (e.g. Maven Central Repository, Nuget, NPM, etc)
* Examples of languages targeting JVM: Java, kotlin, Scala, Clojure.
* Examples of languages targeting Node: JavaScript, TypeScript, Kotlin.
* JVM runs `.class` files with **bytecode**
* JVM translates **bytecode** to machine code (e.g. IA-32, AMD64, etc depending of the CPU) 
* In Javascript ecosystem modules are deployed in source code i.e. Javascript.
* Distinguish between Programming Language `<versus>` VM

## <a name="lesson-03">Lesson 03 - Class Loader and Just-in-time Compiler</a>

* `.class` = Unit of SW distribution in JVM 
* One file `.class` for each _class_ definition
* Class Loader: read class files and load them into memory.
* Just-in-time Compiler: translates bytecode to machine code at runtime.
* Delayed Loading: classes are loaded when needed, not all at once.
* Interaction flow between Class Loader and Just-in-time Compiler:
  1. Class Loader loads a class when it is first referenced.
  2. [Bytecode Verification](https://www.oracle.com/java/technologies/security-in-java.html)
  2. Just-in-time Compiler compiles the bytecode of the loaded class to machine code when it is executed for the first time.
* Dynamic Linking:
  * Static linking: all code is linked at compile time.
  * Dynamic linking: code is linked at runtime, when needed.
* Example of `NoSuchMethodError` when a method is called that does not exist in the loaded class.


## <a name="lesson-04">Lesson 04 - Chapter 2.1 - Java Type System</a>

* _Type System_ - Set of **rules** and principles that specify how types are **defined** and **behave**.
* Two kinds of types: **Primitive** and **Reference** types.
* Classes have **Members**
* JVM type system **Members** may be: _Fields_ or _Methods_.
* Kotlin type system **Members** may be: _Properties_ or _Functions_.
* There are **NO properties** in Java Type System.
* Using `javap -p Rectangle.class` to inspect **metadata**
* The **fully qualified name** of a class includes its _package name_.
* **Constructor** is a method with the name `<init>` returning void.
* Translation of Kotlin properties to the JVM Type System:
  * For private properties there is no getter method
  * For public mutable properties there is a getter and a setter method
  * Not all properties may have a **backing** field, e.g. `area`
  
