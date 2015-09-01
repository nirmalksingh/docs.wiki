JAXB stands for Java architecture for XML binding.It is used to convert XML to java object and java object to XML.JAXB defines an API for reading and writing Java objects to and from XML documents.Unlike SAX and DOM,we don't need to be aware of XML parsing techniques.

fonts used: PT Sans, Monaco
1. Java Primitive types 
Can't have null (null is for objects only). Primitive types can only have 0 or 0.0 etc.
(because primitive types are not reference types, only objects are reference types.)
(Primitive types have fixed memory size, 4 bytes for int, 2 bytes for char,  for objects memory size is not fixed.)

2. Testing
Unit Test: smallest unit of code - complex interactions are mocked/stubbed.

Integration Test: to test two sub-systems are working together.

Smoke Test: first test, very fundamental, e.g. if connection to db is working. is for sanity check.

Regression Test: to make sure the bug fix isn't reproducible.

Acceptance: correct implementation of use case.

In the Framework for Integrated Test, a fixture is code that coordinates between the FIT framework and the application under test.
A test fixture is a fixed state of a set of objects used as a baseline for running tests.


Continuous Integration (comparison of all): https://en.wikipedia.org/wiki/Comparison_of_continuous_integration_software)
Cruise Control, Hudson, Jenkins, Team Foundation Server (TFS Microsoft)

3. Abstract and Interfaces
Marker Interface (aka lagging interfaces): doesn't have any implementation (jvm has implementation) - kind of dead because we can use annotations.  e.g. Serializable, Clonable, SingleThreadModel, EventListener, RandomAccess, Remote are marker interfaces. @XmlRootElement is marker for Jax-B serializable (post java 5) vs Serializable (pre java 5).
- Clonable - must override clone method.
- SingleThreadModel - guarantees no two threads execute service method of servlet
- RandomAccess - used by list implementations to indicate fast random access.

Why an abstract class implementing an interface can miss the declaration/implementation of one of the interface's methods?
Ans: 

4. Generics:
Generics are a way to abstract the behavior of a class to work with different types of objects, but to still retain type safety.

- List<String> - an e.g. of Java Generics, are available java 1.5 and onwards.
- enables (interfaces, classes) types to be parameters when defining classes, interfaces and methods. 
- reuse same code with different inputs.
- Raw Type: generic class or interface without any "type argument".
	
- A wild card (?) is never used as a type argument (e.g. foo(5, 2) - don't use ? for argument) for:
- generic method invocation.
- generic class instance creation.
- a supertype.
Type Inference: Compiler will infer the type that is needed.
Interfaces with no super interfaces are indeed subtypes of Object even though they do not inherit from Object.
An interface has one implicit method declared for each public method in Object.
Bounded Types:
- In addition to limiting the types, bounded type parameters allow you to invoke methods defined in the bounds.
- Multiple bounds: class D <T extends A & B & C> {} - if one of the bounds is a class, it must be specified first.


public static <T extends Comparable<T>> int countGreaterThan(T[] arr, T elt){
	int count = 0;
	for(T e: arr){
		if(e.compareTo(elt) > 0)
			++count;
	}
	return count;
}
Wildcard can be used as: (upper bounded, lower bounded, wildcard capture)
- type of a parameter, field, or local variable.
- Sometime as a return type (not a good practice though, because best practice says to be specific)
public void boxTest(Box<Number> n){/*...*/}
Can't pass tpes like Box<Integer> and Box<Double> because these are not actually subtypes of Box<Number> even though they are subtypes of  Box<Object>

When you don't declare a class/interface generic, like interface X<T> you must declare the <T> before the return type of the method. It's specification. You could use like: objRef.<String>doIt("this is so cool");

5. Functional Programming 

Functional Interface: an interface with just one abstract method declared in it. e.g. Runnable is an FI with only run() method in it.
Lambda expressions works on FI to replace anonymous class.
Lambda Expression vs. Anonymous class: the difference lies in use of "this" keyword. In Lambda-expression "this" refers to enclosing class, in anonymous class, "this" refers to the anonymous class itself.
Lambda Expressions are compiled then converted into private method of the class. It uses invokedynamic instruction that was added in java 7.
Invokedynamic works with Method Handles to facilitate dynamic method invocation. 
“Method Handle” is similar to a C-style function pointer that points to executable code – a target – and which an be dereferenced to invoke this code. Method handles are described by the abstract ajva.lang.invoke.MethodHandle class.

A variable or parameter whose value is never changed after it is initialized is effectively final.
The variable value is same at both the compile time and run times - effectively final.





Functional Interface or Not?
Below code snippet provides some guidance for functional interfaces:
interface Foo { boolean equals(Object obj); }
// Not functional because equals is already an implicit member (Object class)
interface Comparator<T> {
 boolean equals(Object obj);
 int compare(T o1, T o2);
}
// Functional because Comparator has only one abstract non-Object method
interface Foo {
  int m();
  Object clone();
}
// Not functional because method Object.clone is not public
interface X { int m(Iterable<String> arg); }
interface Y { int m(Iterable<String> arg); }
interface Z extends X, Y {}
// Functional: two methods, but they have the same signature
interface X { Iterable m(Iterable<String> arg); }
interface Y { Iterable<String> m(Iterable arg); }
interface Z extends X, Y {}
// Functional: Y.m is a subsignature & return-type-substitutable
interface X { int m(Iterable<String> arg); }
interface Y { int m(Iterable<Integer> arg); }
interface Z extends X, Y {}
// Not functional: No method has a subsignature of all abstract methods
interface X { int m(Iterable<String> arg, Class c); }
interface Y { int m(Iterable arg, Class<?> c); }
interface Z extends X, Y {}
// Not functional: No method has a subsignature of all abstract methods
interface X { long m(); }
interface Y { int m(); }
interface Z extends X, Y {}
// Compiler error: no method is return type substitutable
interface Foo<T> { void m(T arg); }
interface Bar<T> { void m(T arg); }
interface FooBar<X, Y> extends Foo<X>, Bar<Y> {}
// Compiler error: different signatures, same erasure
--------------------------------------------------------------------------------------------------
Predicates & Lambdas: 
convert a list into a stream then use filter with predicate as parameter in the filter as in below:
return numList.stream().filter(predicate).mapToInt(i->i).sum() // sums all the numbers in numList based on predicate (such as x -> true or false, x -> x < 20 , x -> x%5 =0 (add only those numbers in numList which are multiples of 5)




6. Throable:
	
1.) Error
     Unchecked

2.) Exception
    Checked 
    Unchecked (e.g. RunTimeException)

7. Static Variables is aka Class Variables.
Java has no way of making top-level static class by declaration?
If a class is made final, its method effectively becomes final.
Only nested class can be static. (as per JLS)
Can simulate top-level-static by 1.) Final class 2.) All members/methods static.
Top-level-nested static class is a convenient way to group together related classes without creating a new package.
Static
Code in static block executes just once when the class is loaded.
-can not use this since there is no instance
-static blocks are first to execute when the class is loaded.
-can not throw checked exceptions.
-no super available
-can not return anything from the static block.
-testing becomes nightmare because of static block.


Volatile: (for primitive) is for fields so thread can access/change concurrently.
- Keeps the volatile variable out of CPU caches. 
- volatile does not acquire a lock, it uses the underlying CPU architecture to ensure visibility across all threads after the write (so that other threads can update 	themselves with the new value)
-Volatile is used to indicate that a variable's value will be modified by different threads.
- Declaring a volatile Java variable means:
- The value of this variable will never be cached thread-locally: all reads and writes will go straight to main memory.
-Access to the variable acts as though it is enclosed in a synchronized block, synchronized on itself.
-A primitive variable may be declared volatile whereas you can't synchronize on a primitive with synchronized.
	
- Attempting to synchronize on a null object will throw a NullPointerException.
- Unary operations (e.g. i++, j--) aren't atomic. We can fix it by using atomic wrapper classes such as AtomicInteger.
- Declaring an array volatile does not give volatile access to its fields. 
- Effectively keeping volatile variable out of the CPU caches. 
- Writing to a volatile field has the same memory effect as a monitor release, and reading from a volatile field has the same memory effect as a monitor acquire. 
- Anything that was visible to thread A when it writes to volatile field f becomes visible to thread B when it reads f.

Synchronized: (for methods and code blocks)
- Flushing of the CPU caches when a monitor is acquired and writes to main memory when it is released, both of which are expensive (relatively speaaking).

Volatile Vs. Synchronized: Two major differences:
- Synchronized obtains and releases locks on monitors which can force only one thread at a time to execute a code block. Fairly well known aspect of synchronized.


8. Multithreading: Concurrency (means parallel means asynchronous:
- Process runs independently and isolated of other processes. It can not directly access shared data in other processes. 
-  A Java application runs by default in one process. Within a java application you work with several threads to achieve parallel processing or asynchronous behavior.
- A thread is a lightweight process. 
- Threads have their own call stack, but can also access the shared data. (so this gives rise to visibility and access problems.)
- wait( used for inter thread communication) releases monitor (or lock), sleep( used for pause in execution) doesn't.
	-
Process Level vs. Thread Level Multitasking. (executing several tasks simultaneously)

Thread based - simultaneous executing of separate independent part of the same program.
Separate independent programs.
What is a thread? A flow of execution.
Main advantage of thread is to improve performance.
To make every method synchronized, it can not be done on class level. Every method has to be defined with the keyword synchronized. 
JMM describes how Threads in Java interact through memory.
- On modern platforms, code is frequently not executed in the order it is written by the developer. Code is re-ordered by the compiler, the processor and the memory sub-systems to achieve maximum performance. 
- The runtime (compiler or memory subsystems) is allowed to introduce any useful execution optimizations as long as the result of the thread in isolation is same. (within-thread as-if-serial-semantics)
- Everything that happens before the release of a lock will be seen to be ordered before and visible to everything that happens after a subsequent acquisition of that same lock.

Static Variables are initialized by Classloader (part of java run time environment JRE which is part of JDK), static variables are discarded when Classloaders of the class is unloaded.

final void wait(): causes the current thread to wait until another thread calls notify() or notifyAll();

final void notify(): wakes up a thread that is waiting for this object's lock.

final void notifyAll(): wakes up all threads that are waiting for this object's lock


& verifies both operands
&& stops if 1st operand is false
e.g. (x!=0) & (1/x >1) the right operand could throw divide by zero exception.

9. try-catch-finally
- if catch is not included, only the unchecked exception is thrown.
- for any checked exception the compiler instructs to add throws or catch 
- finally is run as long as there is no System.exit(1) or no infinite loop in try-catch
It is dangerous to catch an exception and do nothing with it.


10. Java Versions (major additions):
- 1.1 - inner classes, JDBC, Java Beans.
- 1.2 - Reflection, JVM/JIT, Collections framework.
- 1.3 - JPDA, JNDI, HotSpot JVM
- 1.4 - assert, regex, exception chaining, logging, integrated xml parser xslt
- 1.5 (aka Tiger circa 2004)- Generics, autoboxing, enum, swing, var args, for each, StringBuilder,  annotations., memory barrier (volatile)
- 1.6 - Scripting lang support, JAX-WS improved, java compiler api, 64 bit. try-closable
- 1.7 - Switch statement for strings.


11. Agile: 
i.) backlog, ii.) To Do, 
iii.) in progress, 
iv.) qa, v.) done)

- 1.) Split your Organization into small, cross-functional, self organizing teams. pair programming(constantly swapping partners)

- 2.) Split your Work: story cards (board) - list of small works, concrete deliverables, sort list by priority, estimate effort.

- 3.) Split Time : sprints- short fixed length iterations, shippable(deliverable) code at each iteration.


- 4.) Optimize release plan based on insight from release at each interval.

- 5.) Optimize Process - RETROSPECTIVE after each iteration.





12. Java is Pass By VALUE:
Dog myDog = new Dog("DogOne");
foo(myDog);
foo(Dog dogVar){
	dogVar.setName("DogTwo");
	dogVar = new Dog("DogThree"); // new address for new object
	dogVar.setName("DogFour");
}
Here - myDog is same pointer, pointing at same address, the name is DogTwo now.




13. Spring MVC:
-loadOnStartup
(>=0 servlet is loaded when webapp is deployed or when server starts, <0 servlet is loaded whenever the contain feels like)

14. I/O Latency
Time that it takes to complete a single I/O operation.
15. Throw Throws Thrown
MQ What is the difference between throw, throws, thrown?

16. new vs. newInstance()

instanceof vs. isInstance()
instanceof is for known types whereas 
isInstance(obj or anytype) is for unknown type.

to use newInstance() the class compulsorily must not have any  argument constructor.
1.) If you try to use newInstance() to instantiate a class which has explicit constructor with one or more arguments, the runtime will throw and error called "InstantiationException".

2.) Because of this limitation Every servlet class must not contain any argument constructor because servlets are created at runtime (why servlets are created at run time because...we don't know in advance which mapping for a servlet will be invoked by an incoming request.)

3.) At run time if the class file is not in path (or for some reason isn't found or not available) and we are trying to instantiate the class using  Class.forName(args[0]).newInstance() then the exception thrown will be NoClassDefFoundError:NameOfTheClass which is unchecked exception...we have no control, we can't catch. Error categories are unchecked; we are not required to handle those.

If you pass a class name to create new instance on command line and the class file doesn't exist then the exception (checked or error) will be : ClassNotFound exception which means we must catch it or use throws keyword on method signature. 



17. HotSpot:
The name HotSpot derives from the fact that, as the software runs Java bytecode, it continually analyzes the program's performance for "hot spots" which are frequently or repeatedly executed. These are then targeted for optimization, leading to high-performance execution with a minimum of overhead for less performance-critical code.



18 . JVM  

Three Types of Class Loaders:
	Bootstrap: - lang, util, runtime
	Extension: - ext package
	System: 



A. Classloader Subsystem:
.class is inputs

Step 1:  loading

i.Bootstrap
rt jar -all java api.	ii. Extension	iii. application
delegation hierarchy - basically one of the loader will be used to load a .class

	


Step 2:  linking
statically compiled programming languages e.g. C, C++ are compiled into native machine specific instruction and saved as executable file. Process of combining code into executable native code is called Linking.
Merging separately compiled code with shared library code into an executable native code.
In java the linking is done at run time by JVM. The first code to run is the one with main() method. 
i.) Verify
bytecode verifier can protect from virus, whether is valid code or not from a valid compiler or not, will generate VerifyError.	ii.) Prepare 
for static vars memory will be allocated assigned with default values, original values will be assigned in initialization step below,	iii.) Resolve 
symbolic references are replaced with original ref from method area.



Step 3: Initialization
at this point loading is complete.
--------------------------------------------------------------------------------------------------

B. Memory Areas:
.class is input

1.  Method Area 
(class level data, static variables)
	
2.) Heap Area 
object data, instance variables (part of object), arrays (they are also objects) 
Heap Area is important for OO 

3.) Stack Area 
For every thread a runtime stack is created, each is called stack frame-> local  variable, frame data, operand stack is like workspace, for every method call one stack) Data stored in stack is thread safe since each stack is for one and only one thread.

4.) PC Registers (for each thread) 

5.) Native Method Stacks (for every thread)
--------------------------------------------------------------------------------------------------
C. Execution Engine: (communicates with memory areas)
	1.) Interpreter (all code is interpreted once)
	2.) JIT Compiler	(improves performance, repeated methods don't have to be interpreted)
		1.) Intermediate Code Generator
		2.) Code Optimizer
		3.) Target Code Generator
		Profiler (responsible for Hotspot)
	3.) Components: GC, Security Manager - Several Components
	JNI responsible for Native 

Byte Code or Opcode or Instruction Set for the JVM. Each bytecode or opcode is composed by one or two bytes for instruction and zero or more for passing parameters.

Finalize() method:
-Uses synchronized...if one finalize() is taking too long...all other threads for other finalize() must wait.
-Exceptions are ignored. So if you throw an exception from the finalize method, JVM will be ignore it.

Symbol Table Manager, Lexical Analyzer, Syntax Analyzer, Semantic Analyzer, Intermediate Code Generator, Code Optimizer, Pre-Processor, Assembler, Loader Link-Editor.
Symbol Table Manager, Error Handler, Input Source program, Lexical Analyzer, Syntax Analyzer, Semantic Analyzer, Intermediate Code Generator, Code Optimizer, Out Target Program, Pre-Processor, Assembler, Loader Link-Editor
formal parameter: average(x, y);
actual parameter: average(4, 5);
19. Access Specifiers vs. Access Modifiers 
In java there is no "specifiers"... all are modifiers
public, private, protected, default, final, abstract, static, synchronized, native, strictfp, transient, volatile.
A nested class is a member of its enclosing class. Non-static nested classes (inner classes) have access to other members of the enclosing class, even if they are declared private. Static nested classes do not have access to other members of the enclosing class.

Modifiers	Outer Class	Inner Class	Methods	Variables	Blocks	Outer Interface	Inner Interfaces	Outer Enum	Inner Enum	Constructor
public	YES					Same as outer class.	Same as outer class.			YES
private		YES								YES
protected		YES								YES
<default>	YES									YES
final	YES					NO	NO	NO	NO	
abstract	YES			NO		Same as outer class. Since interface is always abstract, we can declare final	Same as outer class. Since interface is always abstract, we can declare final	NO	NO	
static		YES			YES					
synchronized				NO	YES					
native				NO						
strictfp	YES			NO						
transient			NO							
volatile			NO							
Copyright (2015) Nirmalksingh
-Since a top level class can not be static, if we want all methods in a class to be static, each of the methods must be declared explicitly as "abstract"

Illegal method modifiers' combination:
public method: -- illegal to specify as private and or protected and reverse is also illegal
abstract method: -- illegal to specify as final, p, p, p, strictfp, synchronized, static, native, 
Illegal variable modifiers' combination:
public variable: -- illegal to specify further with private or protected and reverse is true as well.
final variable: - illegal to specify further with volatile since volatile will change but final doesn't change so the combination is illegal.
Illegal class modifiers' combination:
final class: -- illegal to specify further with abstract.
public class: -- illegal to specify further with private or protected.


this() and super() method 

Enum:	
a special kind of class, compile time error if an enum declaration has modifier abstract or final
- enum declaration is implicitly final unless it contains at least one enum constant that has a class body. 
-nested enum is implicitly static, but static declaration is redundantly allowed.

20. Collection Framework: 

Comparable interface is for default sorting
Comparator interface is for customized sorting

Cursors: 
1.) Enumeration (I)
2.) Iterator (I)
3.) ListIterator (I)

Utility Classes:
1. Collections (several utility methods for collection frameworks eg. .sort(), )
2. Arrays (utility methods for array objects, eg.  .sort())

Hashtable is deprecated (since it is synchronized, we can replace its requirement with ConcurrentHashMap)
The difference with a List sorted using Collections.sort(...) is that PriorityQueue will maintain a partial order at all times, with O(log(n)) insertion performance, by using a heap data structure, whereas inserting in a sorted ArrayList will be O(n) (i.e., using binary search and move).

equals() and hashCode():
This is about two things:
1.) Requirement for Storage in a data structure API which uses "hashing".
2.) Retrieval of objects from the data structure.

Here is the requirement:

Condition:	Required:	Not Required
But Allowed
x.equals(y)==
true	x.hashCode()==
y.hashCode()	
x.hashCode()==
y.hashCode()		x.equals(y)==
true
x.equals(y)==
false	No hashCode() requirements, x and y will be stored in different buckets
x.hashCode() !=
y.hashCode()	x.equals(y) == false	

Transient can mess up with equals and hashCode, so do not mark any of the variables "transient" in the class or if they must be transient then do not use that transient variable to determine equals and hashCode of the object.
Transient variables get assigned a default value of the type when de-serialized hence the value of the hashcode before and after serialization(followed by deserialiation) will be different.

What it means if you don't override equals()?
--There is a potential limitation lurking here: if you don't override a class's equals() method, you won't be able to use those objects as a key in a hashtable and you probably won't get accurate Sets, such that there are no conceptual duplicates.
--The real reason for overriding is because the Object class uses == operator for comparisons, so unless equals() is overridden, two objects will be equal only if their two references point to the same object.
Retrieval of stored/hashed objects is a two-step process:
1.) Find the right bucket (using hashCode() ).
2.) Once in the bucket find the right item using the (equals()).

21. Inheritance vs Composition:
It's inheritance, which makes polymorphism possible. (Method overriding, overloading)

In the example for composition, class Apple is related to class Fruit by composition, if Apple has an instance variable that holds a reference to a Fruit object. In this example, Apple is is like front-end class and Fruit is like the back-end class. In a composition relationship, the front-end class holds a reference in one of its instance variables to a back-end class.

C c = new C(); vs. P p = new C();
Assume ArrayList aList - can hold any type of object.
If we do aList.get(0) we will have to assign into Object obj as in:
Object obj = aList.get(0);
	
	
	


Java Tools (usually found in bin directory: in case of this mac here: /System/Library/Frameworks/JavaVM.framework/Versions/Current/Commands)
jvisualjvm: make the main thread sleep by using Thread.sleep(10*60*1000 = ten minutes) then open the tool by double clicking...a visual tool by oracle will appear from which you can observe the details in jvm.
jdk find command - to search how many times certain methods appear in the installed jdk.
$ ~/jdk1.5+02/src/ 
$find . -name "*.java" | xargs grep "void finalize()" | wc -l
$ 41

Try with closable interface)-1.6
No need to use catch or finally!

StringBuilder vs StringBuffer(thread safe)
Buffer is thread safe builder is not.

Java Root word concept?
Does java have the concept of root words?

Annotations - versions
XML Based	Annotation Based
JDK 1.4	JDK 1.5 Onwards
JDBC 3.x	JDBC 4.0
Servlets 2.5	Servlets 3.x
Struts 1.x	Struts 2.x
JSF 1.x	JSF 2.x
Hbm 3.2.4	Hbm 3.2.5
Spring 2.x	Spring 3.x
EJB 2.x	EJB 3.x




J2SE Annotation Types:
APT (Annotation Processing Tool):

Two Types Syntax for annotations:
1.) Declaration Syntax (e.g. @Interface Annotation_Name
   -members 
		data_types
		memberName()
		default value [optional]

2.) Utilization Syntax (for variables, methods, classes)
	@Annotation_Name (Member1=value1, member2=value2, ...)
	Programming element.

Based on members available inside annotation there are three types of annotations:
Marker Annotation -
without any member, e.g. @Override(), @WebListener

Single Valued Annotation - 
contains only one member, e.g @SupressedWarnings("unchecked"))

Multi Valued Annotation - 
contains only one member, e.g  @WebServlet(name="",urlPatter={"/abc", "/def"})

Classification of Annotations: 
-All are interfaces.
-java.lang.annotation.Annotation 
 common super class for all annotation


Two Types:
Standard Annotations
Custom Annotations
Standard Annotations (in package)
java.lang.annotation.Annotation	Custom Annotations
General Purpose
in java.lang	Meta-Annotations
in java.lang.annotation	JDK 1.5 Onwards
@Override	@Documented (used to enable other annotation documentable via javadoc utility.	
@Deprecated	@Inherited	
@SupressedWarning	@Target - define target elements to which we want annotation applied.
syntax: @Target(ElementType.Type) for class level annotation.
@Target(ElementType.Type, ElementType.Field, ElementType.Method)
@Interface Pesistence	
@FunctionalInterface	@Rentention
@Rentention(RetentionPolicy.RunTime
@Interface Persistence (the persistence annotation will be available all the way to the run time life cycle of the program.)	

By default annotations are not inherited by sub/child class.
If we add @Inherited annotation in super class, the sub/child class can inherit. 


Application performance tuning.

Oracle Java Certification Exams:

OCPJP7
Java 7 Professional Certification (OCPJP7 1Z0-804)
1.) You need to acquire the Java 7 Associate Certification (OCAJP7 1Z0-803) first.
2.) Take and pass OCPJP7 exam (OCPJP7 1Z0-804)

OCPJP8
To acquire the latest Java 8 Professional Certification (OCPJP8), 
you need to acquire the Java 8 Associate Certification (OCAJP8) first! 
In other words you have to take two exams - 1Z0-808 and 1Z0-809. 
OCAJP 8 is now available but OCJPJP 8 (1Z0-809) is not yet released. 
So even you pass OCAJP 8 now, you have to probably wait a couple of months for OCPJP8 to be released.








 


 



 



SonarQube: 
-Code quality for (java, c/++, php, flex, ruby, pl/sql, cobol, android, groovy)
-Reports duplicate code, potential bug, std, unit tests, coverage, complex code, 
-differential view
-integrates with gradle and maven, ci tools, eclipse, external tools, jira
-supports tomcat (end of support for tomcat soon), standalone will be available.


