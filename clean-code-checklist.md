
* Code is clean if it can be understood easily by everyone on the team. With Understandability comes readability, changeability, extensibility and maintainability. All the things needed to keep a project going over a long time without accumulating up a large amount of technical debt.
![](https://github.com/bhochhi/design-pattern-guide/blob/master/why-clean-code.png)

* Writing clean code from the start in a project is an investment in keeping the Cost of Change (CoC) as constant as possible throughout the lifecycle of a software product. Building the house analogy applies here. If you spend little more initially during the foundation, your maintenance cost will be less compare to house that were built quick and dirty.
* _In Clean Code, Bugs Cannot Hide_  
Most software defects are introduced when changing existing code. The reason behind this is that the developer changing the code cannot fully grasp the effects of the changes made. Clean code minimizes the risk of introducing defects by making the code as easy to understand as possible.

__Principles__

*  _Loose Coupling_  
Two Classes, components or modules are coupled when at least one of them uses the other. The less these items know about each other, the looser they are coupled. A component that is only loosely coupled to its environment can be easily changed or replaced than a strongly coupled component.
*  _High Cohesion_  
is the degree to which elements of a whole belong together. Methods and fields in a single class and classes of a component should have high cohesion. High cohesion in classes and components results in simpler, more easily understandable code structure and design.
*  _Change is Local_  
When a software system has to be maintained, extended and changed for a long time, keeping changes local reduces involved costs and risks. Keeping change local means that there are boundaries in the design which changes do not cross.
*  _It is Easy to Remove_  
We normally build software by adding, extending or changing features. However removing elements is important so that the overall design can be kept as simple as possible. When a block gets too complicated, it has to be removed and replaced with one or more simpler blocks. 

__Code Smells when__
* _Rigidity_  
The software is difficult to change. A small change causes cascade of subsequent changes.
* _Fragility_  
The software breaks in many places due to a single change.
* _Immobility_  
You can't use part of the code in other project because of involved risk and high effort.
* _Viscosity of Environment_  
Building, testing and other tasks take a long time. Therefore, these activities are not executed properly by everyone and technical debt is introduced.
* _Needless Repetition_  
Code contains lots of code duplication: exact code duplications or design duplicates(doing the same thing in a different way). Making a change to a duplicated of code is more expensive and more error-prone because the change has to be made in several places with the risk that one place is not changed accordingly.
* _Opacity_  
The code is hard to understand. Therefore, any change takes additional time to first reengineer the code and is more likely to result in defects due to not understanding the side effects.

__Class Design__
* _Single Responsibility Principles (SRP)_  
A class should have one, and only one, reason to change.
* _Open Closed Principle (OCP)_  
You should be able to extend a classes behaviour without modifying it.
* _Liskov Substitution Principle (LSP)_  
Derived classes must be substitutable for their base classes.
* _Dependency Inversion Principle (DIP)_  
Depends on abstraction, not on concretions.
* _Interface Segregation Principle (ISP)_  
Make fine grained interfaces that are client-specific.
* _Classes should be small_  
Smaller classes are easier to grasp. Classes should be smaller than about 100 lines of code, Otherwise, it is hard to spot how the class does its job and it probably does more than a single job.

__Package Cohesion__
* _Release Reuse Equivalency Principle (RREP)_  
The granule of reuse is the granule of release.
* _Common Closure Principle_  
Classes that changes together are packaged together.
* _Common Reuse Principle_  
Classes that are used together are packaged together.

__Package Coupling__
* _Acyclic Dependencies Principle (ADP)_  
The dependency graph of packages must have no cycles. 
* _Stable Dependencies Principle (SDP)_  
Depend in the direction of stability.
* _Stable Abstractions Principle (SAP)_  
Abstractness increses with stability.

__General__
* _Follow Standard Convention_  
Coding-, architecture-, design guidelines (check them with tools).
* _Keep it Simple, Stupid (KISS)_  
Simpler is always better. Reduce complexity as much as possible.
* _Boy Scout Rule_  
Leave the campground cleaner then you found it.
* _Root Cause Analysis_  
Always look for the root cause of problem. Otherwise, it will get you again and again.
* _Overridden Safeties_  
Do not override warnings, errors, exception handling - they will catch you.

__Dependency Injection__
* _Decouple Construction from Runtime_  
Decoupling the construction phase completely from runtime helps to simplify the runtime behaviour.

__Design__
* _Keep Configurable Data at High Levels_  
If you have a constant such as default or configuration value that is known and expected at high level of abstraction, do not bury it in a low-level function. Expose it as an argument to the low-level function called from the high-level function
* _Don't be Arbitrary_  
Have a reason for the way you structure your code, and make sure that reason is communicated by the structure of the code. If a structure appears arbitrary, other will feel empowered to change it.
* _Structure over Convention_  
Enforce design decisions with structure over convention. Naming conventions are good, but they are inferior to structures that force compliance.
* _Be Precise_  
When you make a decision in your code, make sure you make it precisely. Know why you have made it and how you will deal with any exception.
* _Prefer Polymorphism To If/Else or Switch/Case_  
"ONE SWITCH": There may be no more than one switch statement for a given type of selection. There cases in that switch statement must create polymorphic objects that take the place of other such switch statements in the rest of the system.
* _Symmetry/Analogy_  
Favour symmetric designs (e.g. Load-Save) and design that follow analogies.
* _Separate Multi-Threading Code_  
Do not mix code that handles multi-threading aspects with the rest of the code. Separate them into different classes.
* _Misplaced Responsibility_  
Something put in the wrong place.
* _Code at Wrong Level of Abstraction_  
Functionalities are at wrong level of abstraction.
* _Fields not defining State_  
Fields holding data that does not belong to the state of the instance but are used to hold temporary data. Use local variables or extract to a class abstracting the performed action. 
* _Over Configurability_  
Prevent configuration just for the sake of it - or because nobody can decide how it should be. Otherwise, this will result in overly complex, unstable systems.
* _Micro Layers_  
Do not add functionality on top, but simplify overall.

__Dependencies__
* _Make Logical Dependencies Physical_  
If one module depends upon another, that dependency should be physical, no just logical. Don't make assumptions. 
* _Singletons / Service Locator_  
Use dependency injection, Singletons hide dependencies.
* _Base classes Depending On their derivatives_  
Base classes should work with any derived class.
* _Too Much Information_  
Minimize interface to minimize coupling
* _Feature Envy_  
The methods of a class should be interested in the variables and functions of the class they belong to, and not the variables and functions of other classes. When a method uses accessors and mutators of some other object to manipulate the data within that object, then it envies the scope of the class of that other object. It wishes that it were inside that other class so that it could have direct access to the variables it is manipulating.
* _Artificial Coupling_  
Things that don't depend upon each other should not be artificially coupled.
* _Hidden Temporal Coupling_  
If, for example, the order of some method calls is important, then make sure that they cannot be called in the wrong order.
* _Transitive Navigation_  
Aka Law of Demeter, writing shy code. A module should know only its direct dependencies.


__Naming__
* _Choose Descriptive / Unambiguous Names_  
Names have to reflect what a variable, field, property stands for. Names have to be precise.
* _Choose Names at Appropriate Level of Abstraction_  
Choose names that reflect the level of abstraction of the class or method you are working in.
* _Name Interfaces After Functionality They Abstract_  
The name of an interface should be derived from its usage by the client.
* _Name Classes After How They Implement Their Interfaces_  
The name of a class should reflect how it fulfills the functionality provided by its interface(s).
* _Name Method After What They Do_  
The name of the method should describe what is done, not how it is done.
* _Use Long Names for Long Scopes_
* _Names Describe Side Effects_  
Names have to reflect the entire functionality
* _Standard Nomenclature Where Possible_  
Don't invent your own language when there is a standard.
* _Encodings in Names_  
No prefixes, no type/scope information

__Understandability__
* _Consistency_  
If you do something a certain way, do all similar things in the same way: same variable name for same concepts, same naming pattern for corresponding concepts.
* _Use Explanatory Variables_  
Use locals to give steps in algorithms names.
* _Encapsulate Boundary Conditions_  
Boundary conditions are hard to keep track of. Put the processing of them in one place.
* _Prefer Dedicated Value Objects to Primitives Types_  
Instead of passing primitives types, use dedicated primitive types.
* _Poorly Written Comment_  
Comment does not add any value (redundant to code), is not well formed not correct grammar/spelling.
* _Obvious Behaviour is Unimplemented_  
Violations of "the Principle of Least Astonishment". What you expect is what you get.
* _Hidden Logical Dependency_  
A method can only work when invoked correctly depending on something else in the same class.


__Methods__
* _Methods Should Do One Thing_  
Loops, exception handling, ...encapsulate in sub-methods.
* _Methods Should Descend 1 Level of Abstraction_  
The statements within a method should all be written at the same level of abstraction, which should be one level below the operation described by the name of the function.
* _Method with Too Many Arguments_  
Prefer fewer arguments. Maybe functionality can be outsourced to a dedicated class that holds the information in fields.
* _Method with Out/Ref Arguments_  
Avoid usage. Return complex object holding all values, split into several method. If your method must change the state of something, have it change the state of the object it is called on.
* _Selector / Flag Arguments_  
public int Foo(bool flag). Split method into several independent methods that can be called from client without the flag.
* _Inappropriate Static_  
Static method that should be an instance method.

__Source Code Structure__
* _Vertical Separation_  
Variables and methods should be defined close to where they are used. Local variables should be declared just above their usage and should have small vertical scope.
* _Nesting_  
Nested code should be more specific or handle less probable scenarios than top-level code.
* _Structure Code into Namespaces by Future_  
Keep everything belonging to the same feature together. Don't use namespaces communicating layers. A feature may use another feature; a business feature may use a core feature like logging.

__Conditionals__
* _Encapsulate Conditionals_  
If(this.ShouldBeDeleted(timer)) is preferable to if(timer.HasExpired && !timer.IsRecurrent).
* _Positive Conditionals_  
Positive Conditionals are easier to read than negative conditionals

__Useless Stuff__
* _Dead Comment, Code_  
Delete unused things, you can find them in your version control systems.
* _Clutter_  
Code that is not dead but does not add any functionality.
* _Inappropriate Information_  
Comment holding information better held in a different kind of system: product backlog, Source control. Use code comments for technical notes only.

__Maintainability Killers__
* _Duplication_  
Eliminate Duplication. Violation of the Don't repeat yourself (DRY) principle.
* _Magic Numbers / Strings_  
Replace Magic Numbers and Strings with named constants to give them a meaningful name when meaning cannot be derived from the value itself. 
* _Enums (Persistent or Defining Behaviour)_  
Use reference codes instead of enums if they have to be persisted. Use polymorphism instead of enums if they define behaviour. 

__Exception Handling__
* _Catch Specific Exceptions_  
Catch exceptions as specific as possible. Catch only the exceptions for which you can react in a meaningful manner.
* _Catch Where You can React in Meaningful Way_  
Only catch exceptions when you can react in a meaningful way. Otherwise, let someone up in the call stack react to it.
* _Use Exceptions instead of Return Codes of null_  
In an exceptional case, throw an exception when your method cannot do its job. Don't accept or return null. Don't return error codes.
* _Fail Fast_  
Exceptions should be thrown as early as possible after detecting an exceptional case. This helps to pinpoint the exact location of the problem by looking at the stack trace of the exception.
* _Using Exceptions for Control Flow_  
Using Exceptions for control flow: has bad performance. is hard to understand and results in very hard handling of real exceptional cases.
* _Swallowing Exceptions_  
Exceptions can be swallowed only if the exceptional case is completely resolved after leaving the catch block. Otherwise, the system is left in an inconsistent state.

**From Legacy Code to Clean Code**  
_Always have a Running System_  
Change your system in small steps, from a running state to a running state.
 1. _Identify Features_  
Identify the existing features in your code and prioritize them according to how relevant they are for future development (likelihood and risk of change). 
 2. _Introduce Boundary Interfaces for Testability_  
Refactor the boundaries of your system to interfaces so that you can  simulate the environment with test doubles (fakes, mocks, stubs, simulators).
 3. _Write Feature Acceptance Tests_  
Cover the feature with Acceptance Tests to establish a safety net for refactoring. 
