**interfaces in java:**

An interface is an reference type in java similar to a class ,  can contain only constants, method signatures, default methods, static methods, and nested types. only static methods,default methods contain method bodies. Interfaces cannot be instantiated—they can only be implemented by classes or extended by other interfaces.

**Use of Interface through code:**

interface methods{


public void add(int a, int b);

public void mult(int x, int y);

}

public class UseMethod implements methods{

public void add(int a, int b){

System.out.println("add:"+(a+b));

}

public void mult(int x, int y){

System.out.println("mult:"+(x*y));

}

 void sub(int l,int m){

System.out.println("sub:"+(l-m));

}

public static void main(String arg[]){

UseMethod obj= new UseMethod();

obj.add(10,20);

obj.mult(2,5);

obj.sub(10,5);

}

}

**Abstract classes in java:**
An abstract class is a class that is declared abstract—it may or may not include abstract methods. Abstract classes cannot be instantiated, but they can be subclassed.

**use of abstract through code:**

abstract class  methods{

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