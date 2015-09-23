
**Types of modifiers in java:** 

Modifiers are keywords that you add to those definitions to change their meanings.To use a modifier, you include its keyword in the definition of a class, method, or variable.  The Java language has a wide variety of modifiers, including the following:

* java access modifiers

* java non access modifiers

1.**java accessmodifiers:**

Java provides a number of access modifiers to set access levels for classes, variables, methods and constructors.
The access modifiers in java specifies accessibility (scope) of a data member, method, constructor or class.Access Modifiers are used at 2 access levels in Java. They are

Top-level for Classes & Interfaces

Member-level for Classes & Interfaces

1) Access Modifiers for Top-level Classes & Interfaces Only 

2 basic access modifiers are applicable for Top-level Classes & Interfaces. 

They are Public and Package/Default modifiers.

* **Public:**  If top level class or interface within a package is declared as Public, then it is accessible both inside and outside of the package.
* **Default:** If no access modifier is specified in the declaration of the top level class or interface, then it is accessible only within package level. It is not accessible in other packages or sub packages.

**Accessibility Modifiers for Members:**

**public Members:**If members are declared as public inside a class then such members are accessible to the classes which are inside and outside of the package where this class is visible. This is the least restrictive of all the accessibility modifiers.

**protected Members:**If members are declared as protected then these are accessible to all classes in the package and to all subclasses of its class in any package where this class is visible.

**Default Members:** When no accessibility modifier is specified for the member then implicitly it is declared as Default. These are accessible only to the other classes in the class’s package.

**private Members:**This is the most restrictive of all accessibility modifiers. These members are accessible only with in the same class. These are not accessible from any other class within a class’s package also.

2.**java non access modifiers:**
Java provides a number of non-access modifiers to achieve many other functionality.

* The **static modifier** for creating class methods and variables

* The **final modifier**for finalizing the implementations of classes, methods, and variables.

* The **abstract modifier** for creating abstract classes and methods.

* The **synchronized and volatile modifiers,** which are used for threads.etc

**Constructors in java:**
Constructor in java is a special type of method that is used to initialize the object.

Java constructor is invoked at the time of object creation. It constructs the values i.e. provides data for the object that is why it is known as constructor.

**Rules for creating java constructor**

There are basically two rules defined for the constructor.

Constructor name must be same as its class name

Constructor must have no explicit return type

**Types of java constructors**

There are two types of constructors:

* Default constructor (no-arg constructor)

Default constructor provides the default values to the object like 0, null etc. depending on the type.

* Parameterized constructor

 constructor that have parameters is known as parameterized constructor.

The example of default and parameterized constructor is as follows:




public class Constructor {
    int x,y;

    Constructor(){
        
    }
    Constructor(int a,int b){
        x=a;
        y=b;
        
    }
    void output(){
        
    System.out.println("value of x:"+x );
        System.out.println("value of y:"+y);
    }
     
    public static void main(String[] args) {
        
        Constructor  obj1 =new Constructor();
        Constructor obj2= new Constructor (10,20);
        obj2.output();
       
        
    }
    
}
value of x:10

value of y:20





                           
                        