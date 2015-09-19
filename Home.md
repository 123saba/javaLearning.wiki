Welcome to the javaLearning wiki!

What is an Object? 

An object represents an entity in the real world such as a person, thing, or concept. In computer science, an object is a location in memory having a value and possibly referenced by an identifier. An object can be a variable, a data structure, or a function. In the class-based object-oriented programming paradigm, "object" refers to a particular instance of a class where the object can be a combination of variables, functions, and data structure.
What is class? 

A collection of objects with same properties and functions is known as class. A class is used to define the characteristics of the object. It is used as model for creating different objects .  The syntax of class is like this:
		 

                                      **class Test1 {**
                                        **int i=10;**
                                        **void output(){**
                                          **System.out.println("ayesha:"+i);**
                                                                 **}**
                                                            **}**
Key word class will be used in java for creating a class. In java everything will be inside class. A class declaration specifies the variables and functions that are common to all object of that class.
What happens when we create an object? 
An object is created in the same why as other variables are created. In java its syntax is like this, class name object name = new class name(); 
For example if we want to create an object for the above class we can write it like this in java:


**public class Test1 {**
    **int i=10;**
    **void output(){**
        **System.out.println("ayesha:"+i);**
        
    **}**
                         **Public static void main{ **
                         **Test1 Obj = new Test();**
                                      **Obj.output();**
                         **}**
**}**

When an object is created, the space for all data members defined in the class is allocated in the memory according to their data types.

Difference between primitive and non-primitive data types: 

The term "data type" and "primitive data type" are often used interchangeably. Primitive data types are predefined types of data, which are supported by the programming language. For example, integer, character, and string are all primitive data types. Programmers can use these data types when creating variables in their programs. For example, int a=10;  in this example  int is a data type that stores only integer value. And a is variable name  that is initialized with 10.
**Java has 8 different primitive data types that are as follows:**

•	**byte:**

The byte data type is an 8-bit signed two's complement integer. It has a minimum value of -128 and a maximum value of 127 (inclusive). The byte data type can be useful for saving memory in large arrays, where the memory savings actually matters. 

•	**short: **

 The short data type is a 16-bit signed two's complement integer. It has a minimum value of -32,768 and a maximum value of 32,767 (inclusive). As with byte, the same guidelines apply: you can use a short to save memory in large arrays, in situations where the memory savings actually matters.it will be used as inn java short s=1234;

•	**int:**

 By default, the int data type is a 32-bit signed two's complement integer, which has a minimum value of -231 and a maximum value of 231-1. In Java SE 8 and later, you can use the int data type to represent an unsigned 32-bit integer, which has a minimum value of 0 and a maximum value of 232-1. Use the Integer class to use int data type as an unsigned integer. It will be used as: int i=15;

•	****long: ****

 The long data type is a 64-bit two's complement integer. The signed long has a minimum value of -263 and a maximum value of 263-1. In Java SE 8 and later, you can use the long data type to represent an unsigned 64-bit long, which has a minimum value of 0 and a maximum value of 264-1. Use this data type when you need a range of values wider than those provided by int.  It will be used as 
long  l= 1000000000;
•	**float:** 
 The float data type is a single-precision 32-bit IEEE 754 floating point. Its range of values is beyond the scope of this discussion, but is specified in the Floating-Point Types, Formats, and Values section of the Java Language Specification. As with the recommendations for byte and short, use a float (instead of double) if you need to save memory in large arrays of floating point numbers. It will be used as: float f=10.7f; 

•	**double:** 

The double data type is a double-precision 64-bit IEEE 754 floating point. Its range of values is beyond the scope of this discussion, but is specified in the Floating-Point Types, Formats, and Values section of the Java Language Specification. For decimal values, this data type is generally the default choice. As mentioned above, this data type should never be used for precise values, such as currency. It will be used as:
 double d=1001.234;	

•	**boolean:**

 The Boolean data type has only two possible values: true and false. Use this data type for simple flags that track true/false conditions. This data type represents one bit of information, but its "size" isn't something that's precisely defined.

•	**char: **

 The char data type is a single 16-bit Unicode character. It has a minimum value of '\u0000' (or 0) and a maximum value of '\uffff' (or 65,535 inclusive).
**This simple example shows some simple operations performed on primitive data types**.

**public class DataTypes{**

    **public static void main(String[] args) {**

        **int i=10;**

        **long l=1000000000;**

        **long res; **

        **res=l/i;  //res should be long because it has to store a double valued result**

        **float f=10.1f;**

        **float result ;**

        **result =f/i; //res should be float because the result after division will be a floating point value**

        **double d=10045;**

        **double ans=d/i; //ans should ba a double typed variable because it has to store a double valued result**

        **System.out.println("division of double and int is:"+ans);**

        **System.out.println("division of long and int is:"+res);**

        **System.out.println("division of float and int is:"+result)**

           **}**
**}**

**Output: **

run:


division of double and int is:1004.5

division of long and int is:100000000

division of float and int is:1.01

BUILD SUCCESSFUL (total time: 0 seconds)


**Non-primitive data types in java:** 

Non-primitive data types are not defined by the programming language, but are instead created by the programmer. They are sometimes called "reference variables," or "object references," since they reference a memory location, which stores the data. In the Java programming language, non-primitive data types are simply called "objects" because they are created, rather than predefined. While an object may contain any type of data, the information referenced by the object may still be stored as a primitive data type.
