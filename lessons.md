**Lessons:**
* _18-02-2026_ - [Lesson 01 - Chapter 1 - Introduction and Modern VMs; Class Loader](#lesson-01)
* _20-02-2026_ - [Lesson 02 - Lab 1 Guide: JVM Ecosystem and Interoperability](https://github.com/isel-leic-ave/2026-lae-41d-42d/blob/main/lesson02/lesson02-lab-guide.md)
* _23-02-2026_ - [Lesson 03 - Class Loader and Just-in-time Compiler](#lesson-03)
* _25-02-2026_ - [Lesson 04 - Chapter 2.1, 2.4 - Java Type System](#lesson-04)
* _27-02-2026_ - [Lesson 05 - Lab 2 Guide: Java Type System](https://github.com/isel-leic-ave/2026-lae-41d-42d/blob/main/lesson05-lab/lesson05-lab-guide.md)
* _02-03-2026_ - [Lesson 06 - Boxing and Unboxing (Chap 2.1.4); Base Types (Chap 2.2)](#lesson-06)
* _04-03-2026_ - [Lesson 07 - Chapter 2.1, 2.2, 2.3, 2.4 - Java Type System](#lesson-07)
* _04-03-2026_ - [Lesson 08 - Lab 3 Guide: Kotlin Object Declarations and Function Types](#lesson-08)
* _09-03-2026_ - [Lesson 09 - Reflect Intro; Kotlin Reflect API](#lesson-09)
* _11-03-2026_ - [Lesson 10 - Java Reflect API](#lesson-10)
* _11-03-2026_ - [Lesson 11 - Lab 4 Guide: Intro to Reflection](#lesson-11)
* _16-03-2026_ - [Lesson 12 - Demo Utility e.g. Object Mapper](#lesson-12)
* _18-03-2026_ - [Lesson 13 - Annotations](#lesson-13)
* _18-03-2026_ - [Lesson 14 - Lab 5 Guide: Reflection and Annotations](#lesson-14)
* _23-03-2026_ - [Lesson 15 - Chapter 3.7 - Reflection of generic types](#lesson-15)
* _25-03-2026_ - Lesson 16 - Lab 6 - Support for Assignment 1
* _25-03-2026_ - Lesson 17 - Lab 7 - Support for Assignment 1
* _13-04-2026_ - [Lesson 18 - Chapter 3.8: Reflection Overhead and the Enhancement of NaiveMapper](#lesson-18)
* _15-04-2026_ - Lesson 19 - Lab 8 - Support for Assignment 2
* _15-04-2026_ - Lesson 20 - Lab 9 - Support for Assignment 2
* _20-04-2026_ - [Lesson 21 - bytecode (Chap 5)](#lesson-21)
* _22-04-2026_ - [Lesson 22 -  Metaprogramming; Class-File API; (Chap 6)](#lesson-22)
* _22-04-2026_ - Lesson 23 - Lab 10 Guide: bytecode and Class-File API
* _27-04-2026_ - [Lesson 24 -  NaiveMapper Dynamic](#lesson-24)
* _29-04-2026_ - Lesson 25 - Lab 11 - Support for Assignment 3
* _29-04-2026_ - Lesson 26 - Lab 12 - Support for Assignment 3
* _04-05-2026_ - [Lesson 27 -  NaiveMapper Dynamic for properties of complex types](#lesson-27)
* _06-05-2026_ - Lesson 28 - Lab 13 - Support for Assignment 3
* _06-05-2026_ - Lesson 29 - Lab 14 - Support for Assignment 3
* _11-05-2026_ - [Lesson 30 - Chapter 4 - Performance testing and Microbenchmarking; Chap 5 - Invoking Methods](#lesson-30)
* _13-05-2026_ - [Lesson 31 - Lab 15 - Sequences](#lesson-31)
* _13-05-2026_ - [Lesson 32 - Lab 16 - Sequences: Eager _versus_ Lazy Processing](#lesson-32)
* _18-05-2026_ - [Lesson 33 - Generators and `yield` operator](#lesson-33)
* _20-05-2026_ - Lesson 34 - Lab 17 - Homework about Generators; Support for Assignment 3 and 4;
* _20-05-2026_ - Lesson 35 - Lab 18 - Homework about Generators; Support for Assignment 3 and 4;
* _25-05-2025_ - [Lesson 36 - Garbage Collector](#lesson-36)
* _27-05-2025_ - [Lesson 37 - Closeable](#lesson-37)
* _27-05-2025_ - [Lesson 38 - Cleaner](#lesson-38)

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


## <a name="lesson-04">Lesson 04 - Chapter 2.1, 2.4 - Java Type System</a>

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
  
## <a name="lesson-06">Lesson 06 - Boxing and Unboxing (Chap 2.1.4); Base Types (Chap 2.2)</a>

***
* Categories of Types: 
  * **Value Types** (e.g. Primitive types, e.g. Java `int`, `long`, `double`,...)
  * **Reference Types** (e.g. `class`, `interface`,...)
* For each Java primitive type there is a corresponding Wrapper class.
***
|Types|Java|Kotlin|
|----|----|---|
|Primitive|`int`, `long`, `double`, ...| `Int`, `Long`, `Double`, ...|
|Reference|`Integer`, `Long`, `Double`, ...| `Int?`, `Long?`, `Double?`, ...|
***
* Primitive `<versus>` Reference types:
  * Values \<_versus_\> Objects (in Heap)
* [_Autoboxing_](https://docs.oracle.com/javase/tutorial/java/data/autoboxing.html) is the automatic conversion that the Java compiler makes between the primitive types and their corresponding object wrapper classes.
* _Unboxing_ - converting an object of a wrapper type (e.g. `Integer`) to its corresponding primitive (`int`) value is called .
* Primitive `<->` Reference: _boxing_ or _unboxing_:
  * There is **NO** specific JVM bytecode for these conversions.
  * Supported in JVM through auxiliary functions (i.e. `valueOf()` and `<type>Value()`)
    of _Wrapper_ classes.
* Primitive Type `->` Reference: _boxing_ through `valueOf` of the wrapper.
* Reference Type `->` Primitive: _unboxing_ through `<type>Value()` of the wrapper.
***
* **Type Erasure**
  * Replace type parameters in generic types with their bounds or `Object`.
  * Insert type casts (`checkcast`) if necessary to preserve type safety.
* **Downcasting** - process of determining if an object is of a particular subtype.


## <a name="lesson-07">Lesson 07 - Chapter 2.1, 2.2, 2.3, 2.4 - Java Type System</a>

* Member access syntax: `Receiver.Member`.
* The **Receiver** is the target of the member access and it is a **Type** (for
  `static` members) or an **Object** (for non-static/instance members).
* Constants (calculated at compile time) and Immutable Values (immutable yet
  dynamically initialized).
* Examples in Java and Kotlin programming language. 
* `static {}` - [Static Initialization Blocks](https://docs.oracle.com/javase/tutorial/java/javaOO/initial.html)
***
* Base Types
* Abstract classes versus Interfaces
* Naming conflicts - name is reused in a derived type.
* Compile time vs Runtime resolution
* Nested Types
* Anonymous classes
* Function Types

## <a name="lesson-08">Lesson 08 - Lab Guide: Kotlin Object Declarations and Function Types</a>

* Kotlin to Java type system mapping for object declarations, companion objects, and function types.
* Practice writing equivalent Java code for Kotlin constructs.
* [Lab Guide: Kotlin to Java Type System](https://github.com/isel-leic-ave/2026-lae-41d-42d/blob/main/lesson08-lab/lesson08-lab-guide.md)

## <a name="lesson-09">Lesson 09 - Reflect Intro; Kotlin Reflect API</a>

* **Reflection**  _object oriented_ API for _metadata_
* **Reflection** `--->` _metadata_ `--->` **Type System**
***
* Demo in JavaScript: `checkMembers(obj)` and `checkAndCallMethods(obj)`
***
* **Type System**: _types have members_
* **Kotlin Reflection API**: `KClass` `----->*` `KCallable`
  * An instance of `KClass` may represent a **type** in Kotlin.
  * An instance of `KCallable` may represent a **member** in Kotlin.
* `KCallable` base type of `KFunction` and `KProperty`
* `KProperty` and `KMutableProperty`
* `KCallable` `----->*` `KParameter`
* `KFunction` properties: `name`, `type`, `parameters` and `instanceParameter`.
* `KParameter` property `kind`: `INSTANCE` versus `EXTENSION_RECEIVER`
* `KParameter` property `isOptional`
* `KFunction`::`call()`

<a href="http://yuml.me/isel/preview/kotlin-reflect"><img src="https://yuml.me/isel/kotlin-reflect.svg"></a>

## <a name="lesson-10">Lesson 10 - Java Reflect API</a>

![Java Reflect-API](https://github.com/user-attachments/assets/f5084e6b-008e-4fbc-98cb-7db7302c42f1)

## <a name="lesson-11">Lesson 11 - Lab Guide: Intro to Reflection</a>

* Understand the basics of reflection in Kotlin and Java.
* Practice using reflection to inspect classes, methods, and properties.
* Explore the differences in reflection capabilities between Kotlin and Java.
* [Lab Guide: Intro to Reflection](https://github.com/isel-leic-ave/2026-lae-41d-42d/blob/main/lesson11-lab/lesson11-lab-guide.md)



## <a name="lesson-12">Lesson 12 - Demo Utility e.g. Object Mapper</a>

* `NaiveMapper`, takes inspiration from libraries like `AutoMapper` or `MapStruct`:
  * Simplify the process of mapping data between objects of different types by
    copying values from properties of one object to corresponding properties of
    another object.
  * Offers an extension function like `Any.mapTo(dest: KClass<*>): Any `
* 1st version - through mutable properties (i.e. `KMutableProperty`):
  * The destination type must have a parameterless constructor
  * The source and destination properties share the *same name and type*
  * The destination properties are *mutable*

## <a name="lesson-13">Lesson 13 - Annotations</a>

@ Examples of APIs with Annotations: JUnit (e.g. `@Test`), Jetpack Compose (e.g. `@Composable`), Spring (e.g. `@Bean`).
* **Annotations** in the JVM are a **form of metadata** that can be added to Java classes, methods, fields, and other program elements.
* **Annotations** are **strongly typed**
* Each annotation inherits from `java.lang.annotation.Annotation`
* E.g. JUnit annotation `@Test` corresponds to the following type:
```java
public interface org.junit.Test extends java.lang.annotation.Annotation{...}
```
* Kotlin Reflect API on annotations:
  * `annotations: List<Annotation>`
  * `findAnnotation<T>(): T`
  * `hasAnnotation<T>(): Bool`
* When a Kotlin member generates multiple Java members, there are multiple potential locations.
* Use **site target** to explicitly specify the destination location within the metadata:
  * e.g. `@property:MapProp("from") val country: String`
* Specify the allowed elements with the `@Target` annotation.
* 2nd version of `NaiveMapper`:
  * Enhance `NaiveMapper` to map properties to parameters with different name through the annotation `@Match`

## <a name="lesson-14">Lesson 14 - Lab Guide: Reflection and Annotations</a>

* Use annotations to customize JSON serialization behavior.
* Apply Kotlin Reflection to inspect annotations at runtime.
* Implement pluggable, type-agnostic custom formatters.
* [Lab Guide: Reflection and Annotations](https://github.com/isel-leic-ave/2026-lae-41d-42d/blob/main/lesson14-lab/lesson14-lab-guide.md)

## <a name="lesson-15">Lesson 15 - Chapter 3.7 - Reflection of generic types</a>

* Enhance `NaiveMapper` 3rd version:
  1. The destination properties **can be immutable** and the destination type
     **does not require** a  parameterless constructor
  1. The source and destination properties may have **different types** when
     they are of domain class types.
* `KCallable`:
  * `call(vargars)` - arguments should be passed in the same order as the formal parameters
  of the function.
  * `callBy(Map<KParameter, Any?>)` - the positional order of the arguments is determined by
  the information of each `KParameter`.
***
* To directly reference a `KType`, we use the `typeOf` function:
  * e.g. `func.returnType != typeOf<Unit>()`
* `KType` holds information about nullability and type arguments.
* `KType` properties: `isMarkedNullable`, `arguments`, and `classifier`.
  * `arguments` provide information about the type arguments (i.e. `List<KType>`)
  * `classifier` provides a reference to the associated class (i.e. `KClassifier`).
     * `KClassifier` is the base type of `KClass`

## <a name="lesson-18">Lesson 18 - Chapter 3.8: Reflection Overhead and the Enhancement of NaiveMapper</a>

* Comparing performance between a:
  1. Reflection-based `dto.mapTo(Person::class)` 
  1. Baseline ad-hoc `dto.toPerson()`
* Reflection-based approach experiences a **slowdown of around 400x**:
```
Bench Reflect mapTo(Person::class) takes  ~1200 nanos
Bench baseline toPerson() takes             ~3 nanos
```
* New `NaiveMapper` that stores information about matching **KProperty** instances.
* 1st optimisation: **Look once** for matching properties (1.) and **use many** times copying values (2.):
  1. `val props: Map<KProperty<*>, KParameter>`
  2. `ctor.callBy(props.entries.associate { (srcProp, destParam) -> ... })`
* 2nd optimisation: replace `Map<KProperty<*>, KParameter>` by `List<PropertyInfo>`
  * `PropInfo` class associating a source property with a destination parameter and a **parser function**.
  * `data class PropInfo(val srcProp: KProperty<*>, val destParam: KParameter, val mapPropValue: (Any?) -> Any?)`
* Comparing performance:
```
Bench Reflect mapTo(Person::class) takes   ~1200 nanos
Bench Reflect MapperOpt.mapFrom(dto) takes ~400 nanos
Bench baseline toPerson() takes            ~3 nanos
```

## <a name="lesson-21">Lesson 21 - bytecode (Chap 5)</a>

* Evaluations Stack
* Local variables and Arguments
* Constant Pool
* 16-bit index into the constant pool
* Load and store opcodes
* Shortcut opcode forms
* Arithmetic
***
**Homework**
1. Run `java Foo` in the `lesson21-TPC` folder and observe the output.  
2. Write the Java equivalent of the `bar` function defined in `Foo.class` from `lesson20-TPC`.  
3. Test your implementation with the arguments `12` and `19` to ensure it produces the same output as in step 1.

## <a name="lesson-22">Lesson 22 -  Metaprogramming; Class-File API;</a>

```mermaid
---
config:
  theme: mc
  look: classic
  layout: dagre
---
classDiagram
direction LR
    class ClassFile {
        of() ClassFile
        build(ClassDesc, Consumer~ClassBuilder~) byte[]
    }
    class ClassBuilder {
        withFlags(int)
        withField(String, ClassDesc, int, Consumer~FieldBuilder~)
        withMethod(String, MethodTypeDesc, int, Consumer~MethodBuilder~)

    }
    class MethodBuilder {
        withCode(Consumer~CodeBuilder~)
    }
    ClassFile ..> ClassBuilder
    ClassBuilder ..> FieldBuilder
    ClassBuilder ..> MethodBuilder  
```

## <a name="lesson-24">Lesson 24 -  NaiveMapper Dynamic</a>

* New Dynamic Mapper that suppresses Reflect on:
  1. Getting properties from source object
  2. Instantiating the target class
* Common base interface for `NaiveMapper` and Dynamic Mappers:
  * `interface Mapper<T> { fun mapFrom(source: Any): T }`
* **NOTE**:
  * There is a **single** `NaiveMapper` class using Reflect
  * There are **different** Mapper classes dynamically generated for each pair `srcKlass to destKlass`
* Each Dynamic Mapper has a different implementation of `mapFrom`.
***
Java Reflect `<interop>` Kotlin Reflect:
* Annotation `@JvmOverloads` -- Instructs the Kotlin compiler to generate overloads for a function that substitute default parameter values.
* `javac -parameters` - Generates metadata for reflection on method parameters.
  * Gradle : `tasks.compileKotlin { kotlinOptions { javaParameters = true } }`
***
* **Reference Types** are _instantiated_ in bytecode with:
  * `new` - _Allocates_ storage on Heap, initializes space and the object's header, and returns the reference to newbie object.
  * `invokespecial` - Call to class `<init>` method (corresponding to constructor).
* Instantiating a refence type, e.g. `Student(765134, "Ze Manel")` may produce in bytecode:
```
new           #8   // class Student
dup                // duplicates the value on top of the stack
...                // One load (push) for each parameter of <init> (constructor)
invokespecial #14  // Method Student."<init>"
```
* `invokestatic` - no `this` required
* `invokespecial` - static dispatch (i.e. non polymorphic)
* `invokevirtual` - dynamic dispatch (i.e. polymorphic) or static dispatch (i.e. non polymorphic)
* `invokeinterface` - dynamic dispatch (i.e. polymorphic) for interface methods

## <a name="lesson-27">Lesson 27 -  NaiveMapper Dynamic for properties of complex types</a>

* Baseline:
```java
class ArtistDto2ArtistBaseline implements Mapper<ArtistDto, Artist> {
  @Override
  public Artist mapFrom(ArtistDto src) {
    return new Artist(
           src.getKind(),
           src.getName(),
           loadDynamicMapper(StateDto.class, Country.class).mapFrom(src.getCountry()),
           loadDynamicMapper(SongDto.class, Track.class).mapFromList(src.getSongs())
    );
  }
}

```

## <a name="lesson-30">Lesson 30 - Chapter 4 - Performance testing and Microbenchmarking; Chap 5 - Invoking Methods</a>

* Benchmark - assess the relative performance
* Benchmark **!=** Unit Tests
* A naif approach - direct measurement, e.g.
  * `measureTimeMillis {  System.out.log(Rectangle(...)) }.also { dur -> println("Logging rectangle takes $dur ms"); }`
* Some Problems: 
  1. IDE (e.g. InteliJ) may induce other overheads.
  1. Mixing domain instantiation (i.e. `Rectangle`) with operation execution `log()`.
  1. First execution includes Jitter overhead and misses optimizations.
  1. IO may be orders of magnitude slower than `log` operation itself
  1. Milliseconds could not be accurate  enough.
  1. `System.currentTimeMillis()` includes a System call with implicit overhead.
  1. Garbage Collector may degrade performance  
  1. Absolute performance analysis Leads to bias
* Minimize side effects: 
  1. Avoid extra tools such as IDE (e.g. InteliJ), gradle, or other => run directly on VM (e.g. `java`)
  1. Remove domain instantiation from operation measurement 
  1. Include **warm-up** => Optimisations may improve performance 
  1. **Avoid IO** => Mocking IO 
  1. Measure the total execution of several iterations rather than several measurements of single executions.
  1. _same as 5._
  1. Run several iterations and discard most divergent results.
  1. **Baseline** => Use a reference comparison to estimate how much we can improve performance.
***
* JVM method invocation instructions classified by _dispatch type_ and use of the implicit `this` reference.

|       | Static dispatch | Dynamic dispatch |
| ----- | --------------- | ---------------- |
| **Without `this`** | `invokestatic`  | — |
| **With `this`**       | `invokespecial` <br> `invokevirtual` **(private or final)** | `invokeinterface` <br> `invokevirtual` |

## <a name="lesson-31">Lesson 31 - Sequences</a>

* [**Collection Pipeline**](https://martinfowler.com/articles/collection-pipeline/) -
  "_organize some computation as a sequence of operations which compose by taking
  a collection as output of one operation and feeding it into the next._"
* Advantages: 
  * Composability
  * Expressivity/Readability
  * Extensibility
* Alternative pipelines idioms:
  * e.g. **method chaining**: 
    * `students.filter(...).map(...).distinct(...).count()`
  * e.g. **nested function**:
    * `(count(remove-duplicates(mapcar #'map-function(remove-if-not ...))))`
* Collection pipeline: 
  * `Data Source` `-->` `Intermediate Operation*` `-->` `Terminal Operation`
  * May have many _intermediate operations_.
  * After the _terminal operation_ we cannot chain any  intermediate operation.
* May distinguish by:
  * **Idiom** of combining functions: _method chain_ versus _nested functions_
  * API methods **names**: e.g. `filter`, `drop`, `reduce`, etc versus `where`, `skip`, `fold`, etc (in Dart)
  * **Eager** versus **Lazy**, e.g. JavaScript **Array** methods versus Java `java.util.stream`
***
* **Query Example**: `Distinct weather descriptions in rainy days`.
```kotlin
weatherData
  .map { it.weatherDesc }
  .filter { it.lowercase().contains("rain") }
  .distinct()
```
```kotlin
weatherData
  .filter { it.weatherDesc.lowercase().contains("rain") }
  .map { it.weatherDesc }
  .distinct()
```
* The **order** of _intermediate operations_ in the pipeline `=>` may **impact the total number of iterations**.
* Custom implementation of an equivalent `eagerMap` and `eagerFilter`.

## <a name="lesson-32">Lesson 32 - Sequences: Eager _versus_ Lazy Processing</a>

* Kotlin 2 distinct APIs for _collections pipeline_: `Iterable` _versus_ `Sequence`
* `Iterable` and Collections are _eager_ with **horizontal** processing
* `Sequence` should be _lazy_ with **vertical** processing and **can be** infinite.
* [Sequence processing example﻿](https://kotlinlang.org/docs/sequences.html#sequence-processing-example)
* **Marble diagrams**:
  * **Time/Data is horizontally** from left to right.
  * **Operations flow vertically**, representing the sequence of operations applied to the data stream
* Explicit implementation of interface `Iterator` for `lazyMap`:
  * `lazyMap` equivalent to the **lazy** version of `map`

## <a name="lesson-33">Lesson 33 - Generators and `yield` operator</a>

* [Generator](https://en.wikipedia.org/wiki/Generator_(computer_programming)):
  * Like a function, but  **instead** of returning a _single value_,  it produces a _sequence of values_.
  * Uses the `yield` keyword to return the next item in the sequence to the caller.
  * Computation is **suspended** at `yield` and **resumed** when the caller requests the next item (`next()`).
* A generator **can remain suspended indefinitely** without being resumed from its caller.
* [`sequence`](https://kotlinlang.org/docs/sequences.html#from-chunks) - Builds a Sequence lazily _yielding_ values one by one.
* `suspend fun yield(value: T)` - Yields a value to the `Iterator` being built and **suspends** until the next value is requested.
***
Homework -- **Exercises with lazy sequences:**
  1. Implement alternative `suspendDistinct` in 4 lines using the yield.
  1. For each of the `lazyConcat`, `lazyCollapse` and `lazyZip` methods of Queries implement their **suspending counterpart** and corresponding **unit test**:
     * `fun <T> Sequence<T>.suspendConcat(other: Sequence<T>): Sequence<T>`
     * `fun <T : Any?> Sequence<T>.suspendCollapse(): Sequence<T>` - merges series of adjacent elements
     * `fun <T, R, V> Sequence<T>.suspendZip(other: Sequence<R>, transform: (a: T, b: R) -> V): Sequence<V>`

## <a name="lesson-36">Lesson 36 - Garbage Collector</a>

* Local values in Stack `<versus>` Objects in Heap.
* Local variables managed on stack \<_versus_\> Objects managed on Heap by _Garbage Collector_
  * _Stack frame_ on function's execution => cleaned on function completion, including local variables.
  * Unreachable objects are candidates for _Garbage Collector_
* [_Garbage Collection_](https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html#t2) - "_process of looking at **heap memory**, identifying which objects are **in use** and which are not, and deleting the **unused** objects._"
* Unused object, or _unreferenced_ object.
* In use object, or a _referenced_ object:
  * "_some part of your program still maintains a pointer to that object._"
  * Referenced by a _root_ or belongs to a graph with a _root_ reference.
  * _root reference_: 
    * _Local_ variables - stored in the stack of a thread.
    * _Static_ variables - belong to  the class type stored in _permanent_ generation.
* GC basic process: 1. _Marking_ and 2. _Deletion_.
* _Deletion_ approaches:
  * Normal Deletion => holds a list to free spaces. !! memory allocation slower !!
  *  Deletion with _Compacting_ => move referenced objects together ++ makes new memory allocation faster !!! longer garbage collection time !!!
* _Generational Garbage Collection_:
  * Most objects are short lived => GC is more effective in younger generations.
  * Enhance the performance
* [JVM Generations](https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html#t3):
  * _Young Generation_ is where all new objects are allocated and aged.
  * _Old Generation_ is used to store long surviving objects.
  * _Permanent generation_ contains metadata, classes and methods.
* "_Stop the World_" events:
  * _minor garbage collection_ - collects the _young generation_.
  * _major garbage collection_ - collects the _old generation_.
* _Young Generation_ process: Eden, Survivor Space 0 and Survivor Space 1.

## <a name="lesson-37">Lesson 37 - Closeable</a>

* [The try-with-resources Statement](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
* A _resource_ is an object that must be _closed_ after use.
* [Kotlin `use{}` extension](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/use.html)
***
* [Finalization](https://www.oracle.com/technical-resources/articles/javase/finalization.html) - used to reclaim **_native resources_** associated with an object.
* Lifetime of a _finalizable_ object: 
  1. created
  2. unreachable 
  3. added to _finalization queue_ 
  4. _finalized_ (_closed_)
  5. GC deleted
* Finalization can delay the GC
* [Avoid Memory-Retention Problems When Subclassing](https://www.oracle.com/technical-resources/articles/javase/finalization.html)

## <a name="lesson-38">Lesson 38 - Cleaner</a>

* [`Cleaner`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/ref/Cleaner.html) - manage cleaning actions.
   * `public Cleanable register(Object obj, Runnable action)` - Registers an object and a cleaning action, i.e. `Runnable`
   * `Cleanable` has a single method `clean()` that runs the cleaning action and unregisters the cleanable.
* Explicitly invoke the `clean()` method when the object is closed or no longer needed.
* If the close() method is not called, the cleaning action is called by the Cleaner.