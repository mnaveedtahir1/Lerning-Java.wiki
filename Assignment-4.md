
What is an interface

Interface looks like class but it is not a class. An interface can have methods and 

variables just like the class but the methods declared in interface are by default abstract 

. The variables declared in an interface are public, static & final by default.

What is the use of interfaces

As stated above they are used for abstraction. Since methods in interfaces does not have 

body, they have to be implemented by the class before you can access them. The class that 

implements interface must implement all the methods of that interface. Also, java 

programming language does not support multiple inheritance, using interfaces we can achieve 

this as a class can implement more than one interfaces, however it cannot extend more than 

one classes.

Declaration
Interfaces are declared by specifying a keyword “interface”. 

Interface Implementation

This is how a class implements an interface. It has to provide the body of all the methods 

that are declared in interface.
Note: Class implements interface but an interface extends another interface.

interface MyInterface
{
   public void method1();
   public void method2();
}
class ABC implements MyInterface
{
  public void method1()
  {
      System.out.println("implementation of method1");
  }
  public void method2()
  {
      System.out.println("implementation of method2");
  }
  public static void main(String arg[])
  {
      MyInterface obj = new XYZ();
      obj. method1();
  }
}
Output:

implementation of method1
Abstract Classes:
    Abstract classes are used in java to create a class with some default method 

implementation for subclasses. An abstract class can have abstract method without body and 

it can have methods with implementation also. abstract keyword is used to create a abstract 

class. Abstract classes can not instantiated and mostly used to provide base for 

sub-classes to extend and implement the abstract methods and override or use the 

implemented methods in abstract class.

Example of Abstract Class in Java:

Person.java
//abstract class

public abstract class Person {
     
    private String name;
    private String gender;
     
    public Person(String nm, String gen){
        this.name=n;
        this.gender=gend;
    }
     
    //abstract method
    public abstract void work();
     
    public String toString(){
        return "Name="+this.name+"::Gender="+this.gender;
    }
     
}
