C# Coding Standard
1.	Name Conventions:
a.	General guidelines:
•	Camel Case and Pascal Case names are usually used
•	Avoid all caps or lowercase names. 
•	Do not create declarations of the same type	 (namespace, class, method, property, field, or parameter) and access modifier (public, private, internal, protected) 
•	A name with a numeric character should be avoid
•	Do add numeric suffixes to identifier names.
•	Variable and properties should describe an entity not the type of size
•	Do not use Hungarian Notation. Ex: strName, iCoint
•	Avoid using abbreviations unless the full name is excessive, no longer than 5 characters, and must be widely known or accepted. 
•	 Use uppercase for two-letter abbreviations, and Pascal Case for longer abbreviations.
•	Do not use C# reserved words as names
•	Avoid naming conflicts with existing .NET Framework namespaces, or types
•	Avoid adding redundant or meaningless prefixes and suffixes to identifiers
•	Do not include the parent class name within a property name.
Ex: Customer.Name 
NOT Customer.CustomerName
•	Try to prefix Boolean variables and properties with “Can”, “Is” or “Has”.
•	Append computational qualifiers to variable names like Average, Count, Sum, Min, and Max where appropriate.
•	When defining a root namespace, use a Product, Company, or Developer Name as the root. Example: LanceHunt.StringUtilities
b.	Name Usage and Syntax:
Identifier 	Naming Covertion
Project File 	Pascal Case
Always match Assemble Name and Root Namespace

Ex: 
LanceHunt.Web.csproj -> LanceHunt.Web.dll -> namespace LanceHunt.Web

Source File 	Pascal Case.
Always match Class name and file name. 
Avoid including more than one Class, Enum (global), or Delegate (global) per file. Use a descriptive file name when containing multiple Class, Enum, or Delegates. 

Ex: 
MyClass.cs => public class MyClass 
                                                       {…}
Resources 	Try to use Pascal Case. 
Use a name describing the file contents.

Namespace 	Pascal Case. 
Try to partially match Project/Assembly Name.

Ex: namespace LanceHunt.Web {…}
Class	Pascal Case. 
Use a noun or noun phrase for class name. 
Add an appropriate class-suffix when sub-classing another type when possible.

Ex: private class MyClass {…}

Interface 	Pascal Case. 
Always prefix interface name with capital “I”.

Ex: interface ICustomer {…}

Method 	Pascal Case. 
Try to use a Verb or Verb-Object pair.

Ex: public void Execute() {…}

Property 	Pascal Case. 
Property name should represent the entity it returns. Never prefix property names with “Get” or “Set”.

Ex: public string Name { 
                                          get{…} 
                                          set{…} 
                                          }
Field 	Pascal Case. 
Avoid using non-private Fields!
Use Properties instead.

Ex: public string Name;
      private string _name; (Camel Case and prefix with a single underscore (_) character.)
Constant or Static Field	Treat like a Field. 
Choose appropriate Field access-modifier above.
Enum	Pascal Case (both the Type and the Options). 
Add the FlagsAttribute to bit-mask multiple options.

Ex: public enum CustomerTypes { Consumer, Commercial }

Delegate or Event	Treat as a Field. 
Choose appropriate Field access-modifier above.

Ex: public event EventHandler LoadPlugin;

Variable (inline)	Camel Case. 
Avoid using single characters like “x” or “y” except in FOR loops. Avoid enumerating variable names like text1, text2, text3 etc.

Parameter	Camel Case.

Ex: public void Execute(string commandText, int iterations) {…}

2.	Coding style:
a.	Formatting:
•	Never declare more than 1 namespace per file
•	Avoid putting multiple classes in a single file.
•	Always place curly braces ({ and }) on a new line.
•	Always use curly braces ({ and }) in conditional statements
•	Always use a Tab & Indention size of 4.
•	Declare each variable independently – not in the same statement.
•	Place namespace “using” statements together at the top of file. Group .NET namespaces above custom namespaces.
•	Group internal class implementation by type in the following order:
	Member variables.
	Constructors & Finalizers
	Nested Enums, Structs, and Classes.
	Properties
	Methods
•	Segregate interface Implementation by using #region statements.
•	Append folder-name to namespace for source files within sub-folders.
•	Recursively indent all code blocks contained within braces.
•	Use white space (CR/LF, Tabs, etc) liberally to separate and organize code.
•	Only declare related attribute declarations on a single line, otherwise stack each attribute as a separate declaration.
3.	Language Usage:
a.	Variables & Types:
•	Try to initialize variables where you declare them
•	Always choose the simplest data type, list, or object required.  
•	Always use the built-in C# data type aliases, not the .NET common type system (CTS).
•	Only declare member variables as private.  Use properties to provide access to them with public, protected, or internal access modifiers
•	Try to use int for any non-fractional numeric values that will fit the int datatype - even variables for nonnegative numbers.
•	Only use long for variables potentially containing values too large for an int.
•	Try to use double for fractional numbers to ensure decimal precision in calculations.
•	Only use float for fractional numbers that will not fit double or decimal.
•	Avoid using float unless you fully understand the implications upon any calculations.
•	Try to use decimal when fractional numbers must be rounded to a fixed precision for calculations.  Typically this will involve money.
•	Avoid using sbyte, short, uint, and ulong unless it is for interop (P/Invoke) with native libraries.
•	Avoid specifying the type for an enum - use the default of int unless you have an explicit need for long (very uncommon).
•	Avoid using inline numeric literals (magic numbers). Instead, use a Constant or Enum.
•	Avoid declaring string literals inline.  Instead use Resources, Constants, Configuration Files, Registry or other data sources
•	Declare readonly or static readonly variables instead of constants for complex types.
•	Only declare constants for simple types.
b.	Flow control:
•	Avoid invoking methods within a conditional expression.
•	Avoid creating recursive methods.  Use loops or nested loops instead.
•	Avoid using foreach to iterate over immutable value-type collections.  E.g. String arrays
•	Do not modify enumerated items within a foreach statement.
•	Use the ternary conditional operator only for trivial conditions. Avoid complex or compound ternary operations
•	Avoid evaluating Boolean conditions against true or false.
•	Avoid assignment within conditional statements
•	Avoid compound conditional expressions – use Boolean variables to split parts into multiple manageable expressions.
•	Avoid explicit Boolean tests in conditionals.
•	Only use switch/case statements for simple operations with parallel conditional logic
c.	Exceptions:
•	Do not use try/catch blocks for flow-control.
•	Only catch exceptions that you can handle.
•	Never declare an empty catch block.
•	Avoid nesting a try/catch within a catch block.
•	Always catch the most derived exception via exception filters.
•	Order exception filters from most to least derived exception type.
•	Avoid re-throwing an exception.  Allow it to bubble-up instead.
•	If re-throwing an exception, preserve the original call stack by omitting the exception argument from the throw statement.
d.	Events, Delegates, & Threading:
•	Always check Event & Delegate instances for null before invoking. 
•	Use the default EventHandler and EventArgs for most simple events. 
•	Always derive a custom EventArgs class to provide additional data
•	Use the existing CancelEventArgs class to allow the event subscriber to control events
•	Always use the “lock” keyword instead of the Monitor type. 
•	Only lock on a private or private static object.   
•	Avoid locking on a Type.   
•	Avoid locking on the current object instance
e.	Object composition: 
•	Always declare types explicitly within a namespace.  Do not use the default “{global}” namespace.  
•	Avoid overuse of the public access modifier.  Typically fewer than 10% of your types and members will be part of a public API, unless you are writing a class library
•	Consider using internal or private access modifiers for types and members unless you intend to support them as part of a public API. 
•	Never use the protected access modifier within sealed classes unless overriding a protected member of an inherited type. 
•	Avoid declaring methods with more than 5 parameters.  Consider refactoring this code. 
•	Try to replace large parameter-sets (> than 5 parameters) with one or more class or struct parameters – especially when used in multiple method signatures. 
•	Do not use the “new” keyword on method and property declarations to hide members of a derived type. 
•	Only use the “base” keyword when invoking a base class constructor or base implementation within an override
•	Consider using method overloading instead of the params attribute (but be careful not to break CLS Compliance of your API’s). 
•	Always validate an enumeration variable or parameter value before consuming it. They may contain any value that the underlying Enum type (default int) supports
•	Consider overriding Equals() on a struct
•	Always override the Equality Operator (==) when overriding the Equals() method. 
•	Always override the String Implicit Operator when overriding the ToString() method
•	Always call Close() or Dispose() on classes that offer it.
•	Wrap instantiation of IDisposable objects with a “using” statement to ensure that Dispose() is automatically called
 
