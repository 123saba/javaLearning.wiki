**principle of oop are as follows:**

**1.inheritance:**

the process in which one object acquires all the properties of parent object is called inheritance.
benefits of inheritance  : 

1. we can get method overridding(so run time pollymorphysm can be achived)

2. Code reuse ability.

Extends key word will be used for inheritance that means you are making a new class that derives from an existing class.

**Types of inheritance :**

there can be three types of inheritance:

**1. single inheritance**

**Example**

class Ag1{


int a=10;

void output(){

System.out.println("Ayesha");

}

}

class Ag extends Ag1{

int a=5;

void output(){

System.out.println("Bushra");

}

public static void main(String arg[]){

Ag1 obj=new Ag();

Ag1 ob=new Ag1();

obj. output();

ob.output();

System.out.println(ob.a);

System.out.println(obj.a);

}

}

**2. multilevel inheritance:**

**Example:**


class Circle{

int r = 10;

void calco(){

double ans = 2*3.14*r*r;

System.out.println("radious = "+ans);

}

}

class saqure extends Circle{

void calc(){

double ans = 2*3.14*r*r*r;

System.out.println("saqure = "+ans);

}

}

class ExtendExample extends saqure{

public static void main(String arg[]){

ExtendExample e = new ExtendExample();

e.calc();

e.calco();

}

}


**3. hierarchical** 
**Example:**   

class Circle{

int r = 10;

void calco(){

double ans = 2*3.14*r*r;

System.out.println("radious = "+ans);

}

}

class saqure extends Circle{

void calc(){

double ans = 2*3.14*r*r*r;

System.out.println("saqure = "+ans);

}

}

class HextendExample extends Circle{

public static void main(String arg[]){

ExtendExample e = new ExtendExample();

e.calc();

e.calco();

}

}                                                                                      

**2. Encapsulation :**

the process of wrapping code and data togather into a single unit is called Ecapsulation. 

We can create a fully encapsulated class in java by making all the data members of class private. Now we can use getter and setter methods to get and set the data  in it.

**Benefits of Encapsulation:**

we can make the class read or write only by providing only setter and getter.

It provide control over data.

**Example code:**

public class Student1 {

private String name;

private int roll;

public String getName(){

return name;

}

public int getRoll(){

return roll;

}



class EnCaps{

public static void main(String arg[]){

Student1 s = new Student1();

s.setName("ayesha");

s.setRoll(02);

System.out.println("Name : "+s.getName());

System.out.println("Roll no : "+s.getRoll());

}

}


**3. Polymorphysm :**

The concept in which we can perform a single action by different ways is called polymorphysm.
there are two types of polymorphysm in java.

**1. compile time:**
**2. run time:**

There are two types of polymorphism in java: compile time polymorphism and runtime polymorphism. We can perform polymorphism in java by method overloading and method overriding.

If you overload static method in java, it is the example of compile time polymorphism. 

**Compile time:**

**Example code:**

here we have performed method over loading. 

import java.util.Scanner;

class Test{

int a,b;

int get()

{

int c;

Scanner ob=new Scanner(System.in);

System.out.println("enter value of a :");

c=ob.nextInt();

return c;

}

int get2()

{int d;

Scanner ob=new Scanner(System.in);

System.out.println("enter value of b :");

d=ob.nextInt();

return d;

}

void calc(int x)

{

x=a;

System.out.println("sequare:"+(a*a));

}

void calc(int x,int y)

{

a=x;

b=y;

System.out.println("addtition:"+(a+b));

}

}

class Mainb

{

public static void main(String arg[])

{

Test obj=new Test();

int c,d;



c=obj.get();

d=obj.get2();

obj.calc(c,d);

obj.calc(c);

}

}

**Run time**

**example code:**

class Ag1{


int a=10;

void output(){

System.out.println("Ayesha");

}

}

class Ag extends Ag1{

int a=5;

void output(){

System.out.println("Bushra");

}

public static void main(String arg[]){

Ag1 obj=new Ag();

Ag1 ob=new Ag1();

obj. output();

ob.output();

System.out.println(ob.a);

System.out.println(obj.a);

}

}


Abstract classes in java:

 An abstract class is a class that is declared abstract—it may or may not include abstract methods. Abstract classes cannot be instantiated, but they can be subclassed.

use of abstract through code:

abstract class methods{

public void add(int a, int b){

}

public void mult(int x, int y){

}

void sub(){

}

}

public class UseMethod extends methods{

public void add(int a, int b){

System.out.println("add:"+(a+b));

}

public void mult(int x, int y){

System.out.println("mult:"+(x*y));

}

public static void main(String arg[]){

UseMethod obj= new UseMethod();

obj.add(10,20);

obj.mult(2,5);

}

}