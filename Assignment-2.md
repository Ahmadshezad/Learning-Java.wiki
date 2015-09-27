What is modifier?
Definition:

A modifier is a keyword placed in a class, method or variable declaration that changes how it operates. In the Java programming language the following keywords are modifiers: abstract, final, native, private, protected, public, static, strictfp, synchronized, transient, and volatile.

Types of modifier:

Access control modifier
Non Access Modifier
1) Access control modifier

Java language has four access modifiers to control access levels for classes, variable methods and constructor.

Default: Default has scope only inside the same package
Public: Public scope is visible everywhere
Protected: Protected has scope within the package and all sub classes
Private: Private has scope only within the classes
Access modifier in java





2) Non-access Modifier

Non-access modifiers do not change the accessibility of variables and methods, but they do provide them special properties. Non-access modifiers are of 5 types,

Final
Static
Transient
Synchronized
Volatile

1- Final

Final modifier is used to declare a field as final i.e. it prevents its content from being modified. Final field must be initialized when it is declared.

Example:

Class Cloth
{
 Final int MAX_PRICE = 999;    //final variable
 Final int MIN_PRICE = 699;
 Final void display ()      //final method
 {
  System.out.println("Maxprice is" + MAX_PRICE );
  System.out.println("Minprice is" + MIN_PRICE);
 }
}
A class can also be declared as final. A class declared as final cannot be inherited. String class in java.lang package is a example of final class. Method declared as final can be inherited but you cannot override (redefine) it.

2- Static Modifier

Static Modifiers are used to create class variable and class methods which can be accessed without instance of a class. Lets study how it works with variables and member functions.

Example

Class Employee
{
int e,id;
String name;
Static String company_ name = "Study Tonight";
}

3- Transient modifier

When an instance variable is declared as transient, then its value doesn't persist when an object is serialized



4- Synchronized modifier

When a method is synchronized it can be accessed by only one thread at a time. We will discuss it in detail in Thread.

5-Volatile modifier

Volatile modifier tells the compiler that the volatile variable can be changed unexpectedly by other parts of your program. Volatile variables are used in case of multithreading program.


Constructors in Java
  BASIC CONCEPT
Constructor is a block of code, which runs when you use new keyword in order to instantiate an object. It looks like a method; however it is not a method. Methods have return type but constructors dont have any return type.

How to call a constructor? 
The constructor gets called when we create an object of a class (new keyword followed by class name). For Demo obj = new Demo (); (here Demo () is a default constructor of Demo class).

How does it look?

Default constructor: It is also known as no-arg constructor. Constructor with no arguments is known as default constructor.

Class Demo
{
     Public Demo ()
     {
         System.out.println("This is a default constructor");
     }
}
Parameterized constructor: Constructor with argument list is known as parameterized constructor.

Class Demo
{
      Public Demo (int num, String str)
      {
           System.out.println("This is a parameterized constructor");
      }
}
Object creation using constructor 

Lets say class name is Demo

1) Im declaring a reference variable of class Demo-

Class Demo;
2) Object creation  Calling default constructor for creating the object of class Demo (new keyword followed by Demo () constructor)

New Demo ();
3) Now, Im assigning the object to the reference 

Class Demo = new Demo ();
What if we dont initialize a constructor?

Before I explain this lets have a look at the below example 

Class Example
{
      Public void demo Method ()
      {
              System.Out.println("hello");
      }
      Public static void main (String args[])
      {
              Example obj = new Example ();
              obj.demoMethod();
      }
}
If you notice the code in public static void main then you may find that I am creating an object of class Example and in order to do that I have invoked the default constructor of class Example. But where did I defined the constructor? If you dont declare the constructor, compiler creates one for you.

 


Types of constructor

The various types of Constructor are as follows:-

1-Default Constructor:
  Default Constructor is also called as Empty Constructor which has no arguments and It  is Automatically called when we creates the object of class  but Remember name of Constructor is same as name of class and Constructor never declared with the help of Return Type. Means we cant declare a Constructor with the help of void Return Type. , if we never Pass or declare any Arguments then this called as the Copy Constructors.

 2- Parameterized Constructor:
 This is another type Constructor which has some Arguments and same name as class name but it uses some Arguments so for this we have to create object of Class by passing some Arguments at the time of creating object with the name of class. When we pass some Arguments to the Constructor then this will automatically pass the Arguments to the Constructor and the values will retrieve by the Respective Data Members of the Class.

    3- Copy Constructor:
 This is also another type of Constructor. In this Constructor we pass the object of class into the Another Object of Same Class. As name Suggests you Copy, means Copy the values of one Object into the another Object of Class .This is used for Copying the values of class object into an another object of class So we call them as Copy Constructor and For Copying the values We have to pass the name of object whose values we wants to Copying and When we are using or passing an Object to a Constructor then we must have to use the & Ampersand or Address Operator.